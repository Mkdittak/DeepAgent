# SQL cheat sheet for the DeepAgent Postgres migration

Written for someone who has never typed SQL. Every statement here is one that
`backend/store_pg.py`, `backend/schema.sql` or `backend/migrate_json_to_pg.py`
will contain, or one you will type into `psql` to look at the result.

Sources: the schema in the `backend/store.py` docstring, the approved plan
(`recap-what-changes-are-functional-stallman.md`, "Schema" and "Seam
interface"), and the current function bodies in `backend/store.py`,
`backend/main.py` and `agent/skills.py`. psycopg is **not installed yet** in
`.venv`, so the psycopg details in section 5 come from its documentation and
must be re-checked against the installed source when step 3 of the plan runs
(repo rule: verify library from source).

---

## 1. What a relational database is

A relational database stores data in **tables**. A table is a grid, like one
sheet of a spreadsheet, with a fixed set of named columns and any number of
rows.

| Word | Plain meaning | What this project has today instead |
|---|---|---|
| **Table** | One grid of data about one kind of thing (`threads`, `runs`, `events`, `skills`). | One JSON file per kind: `.thread_registry.json`, `.run_registry.json`, `.skill_registry.json`, `.events/<run>.jsonl`. |
| **Row** | One record in the table: one thread, one run, one event. | One key/value pair in the dict, e.g. `_threads["abc"] = {...}`. |
| **Column** | One named field every row has (`title`, `status`, `created_at`). The set of columns is fixed when the table is made. | A dict key that *usually* exists; nothing stops a row from missing it or having an extra one. |
| **Type** | Every column declares what kind of value it holds (`text`, `boolean`, `timestamptz`). Postgres refuses a value of the wrong kind. | Whatever `json.dump` accepts; `created_at` is sometimes an ISO string, sometimes `""`, sometimes missing. |
| **Primary key (PK)** | The column (or columns) whose value identifies a row uniquely. Postgres guarantees no two rows share it, and finds a row by it instantly. | The dict key (`thread_id`, `run_id`, `skill_id`); uniqueness is guaranteed only because dict keys are unique in one process. |
| **Foreign key (FK)** | A column whose value must be the primary key of a row in another table. `runs.thread_id` must name a real thread. Postgres refuses a run that points at a thread that does not exist. | `info["thread_id"]` is a string that is *hoped* to be a key in `_threads`. |
| **Index** | A separate, sorted lookup structure Postgres keeps for a column so that `WHERE thread_id = ...` or `ORDER BY updated_at` does not have to read every row. Costs a little on every write, saves a lot on reads. | The `counts` dict `list_threads` rebuilds by walking all runs on every call. |
| **NULL** | "No value here." Not zero, not empty string, not `False`. A column that is `NULL` has nothing in it. | Python `None` (and sometimes a missing key, which `.get()` turns into `None`). |
| **Transaction** | A group of statements that either all happen or none happen. If the process dies halfway, the database looks as if the group never started. | The tmp-file-then-`os.replace` trick in `_save()`: atomic for one file, but a thread save and a registry save are two separate files that can disagree. |

Why this matters here: two backend processes writing one JSON file lose each
other's writes. Two processes writing one Postgres table do not, because the
database is the single owner of the data and serialises the writes.

---

## 2. PostgreSQL types used in the schema

| SQL type | Holds | Python type via psycopg (in and out) | Notes |
|---|---|---|---|
| `text` | A string of any length. | `str` | Postgres also has `varchar(n)`; there is no speed benefit, so the plan uses `text` everywhere. |
| `boolean` | `TRUE` or `FALSE` (or `NULL`). | `bool` | Written in SQL as `true`/`false`, no quotes. |
| `int` / `integer` | A whole number, about -2.1 billion to +2.1 billion. | `int` | `int` is just an alias for `integer`. The event offset will never reach 2 billion; otherwise use `bigint`. |
| `timestamptz` | A moment in time, stored as UTC, *with* the knowledge that it is an absolute moment. | `datetime.datetime` with `tzinfo` set | Short for `timestamp with time zone`. See the box below. |
| `jsonb` | A JSON document (object, array, string, number...). | `dict` / `list` / etc. on the way out; wrap in `psycopg.types.json.Jsonb(obj)` on the way in | Binary, parsed, indexable. See the box below. |

**Why `timestamptz` and not `timestamp`.** Plain `timestamp` stores the digits
you give it ("2026-10-03 09:00:00") with no idea which time zone they meant. If
the server's clock zone differs from the Python process's, or a laptop travels,
the same row means a different moment. `timestamptz` converts every value to
UTC on the way in and back to the session's zone on the way out, so `>=` and
`<` comparisons are always about real moments. The quota count
(`count_runs_for_org`) compares `created_at` against the local day's midnight
bounds; that is only correct with `timestamptz`. psycopg returns these as
tz-aware `datetime` objects, which is what `_quota_status` already builds for
itself with `.astimezone()`.

**`json` vs `jsonb`.** `json` stores the exact text you sent (whitespace, key
order, duplicate keys and all) and re-parses it every time you look inside it.
`jsonb` parses once on write, stores a binary form, drops duplicate keys,
and supports the `->`/`->>` operators and indexes efficiently. Use `jsonb`
unless you need to preserve the exact original text, which this project never
does. The event `payload` and the skill `files` map are both `jsonb`.

---

## 3. DDL: defining tables

DDL = Data Definition Language: statements that change the *shape* of the
database (tables, columns, indexes), not the rows.

```sql
-- Make a table; do nothing (no error) if it already exists. Safe to re-run at every startup.
CREATE TABLE IF NOT EXISTS threads (thread_id text PRIMARY KEY, title text);
```

```sql
-- PRIMARY KEY on one column: unique, never NULL, and automatically indexed.
run_id text PRIMARY KEY
```

```sql
-- Composite primary key: the PAIR must be unique. Two events may share a run_id, or an offset, but not both.
PRIMARY KEY (run_id, event_offset)
```

```sql
-- NOT NULL: the column must have a value in every row; an INSERT that leaves it out is refused.
name text NOT NULL
```

```sql
-- REFERENCES: a foreign key. Every runs.thread_id must equal some threads.thread_id (or be NULL).
thread_id text REFERENCES threads(thread_id)
```

A consequence of `REFERENCES`: the migration must insert `threads` rows before
`runs` rows, and a thread row cannot be `DELETE`d while runs still point at it.
This project never hard-deletes threads (soft delete only), so that is fine.

```sql
-- UNIQUE: like a primary key's uniqueness but on a non-key column; NULLs are allowed and never collide with each other.
UNIQUE (tier, name, user_id, org_id)
```

```sql
-- DEFAULT: the value used when an INSERT does not mention the column. now() is the current transaction's start time.
created_at timestamptz DEFAULT now()
```

```sql
-- A plain index: speeds up WHERE thread_id = ... and JOINs on thread_id. Name it so you can drop it later.
CREATE INDEX IF NOT EXISTS runs_thread_id_idx ON runs (thread_id);
```

```sql
-- A multi-column index: good for WHERE org_id = ... AND created_at >= ... (left-most column first).
CREATE INDEX IF NOT EXISTS runs_org_created_idx ON runs (org_id, created_at);
```

```sql
-- A PARTIAL UNIQUE index: uniqueness is enforced only among rows that satisfy the WHERE.
CREATE UNIQUE INDEX IF NOT EXISTS skills_org_name_uq
  ON skills (name, org_id) WHERE tier = 'org' AND deleted_at IS NULL;
```

**Why two partial unique indexes for skills instead of the docstring's single
`UNIQUE (tier, name, user_id, org_id)`.** The Python rule in `install_skill` is:
an *org* skill name is unique within an org (any member sees it), and a *user*
skill name is unique per member within an org. But `_stamp` records the
installer's `user_id` on org rows too. With the four-column `UNIQUE`, two
members of the same org could each install an org skill called `research`,
because their `user_id` differs. The constraint would be looser than the Python
check it is supposed to replace. So the plan uses:

```sql
-- Org tier: one live row per (name, org) regardless of who installed it.
CREATE UNIQUE INDEX IF NOT EXISTS skills_org_name_uq
  ON skills (name, org_id) WHERE tier = 'org' AND deleted_at IS NULL;

-- User tier: one live row per (name, member, org).
CREATE UNIQUE INDEX IF NOT EXISTS skills_user_name_uq
  ON skills (name, user_id, org_id) WHERE tier = 'user' AND deleted_at IS NULL;
```

**Why `deleted_at IS NULL` is in the WHERE.** Deleting a skill is a *soft*
delete: the row stays with `deleted_at` set. Without the filter, a deleted
`research` skill would still occupy the unique slot and block re-installing
`research` forever. Restricting uniqueness to live rows means: at most one
*live* row per name, any number of dead ones. This matches the Python check,
which skips rows with `deleted_at` set.

**The NULL caveat.** In a unique index, `NULL` never equals `NULL`. With
`AUTH_ENABLED=false` every row has `org_id = NULL`, so the indexes enforce
nothing for flag-off rows. That is why the plan keeps the Python duplicate
check in `install_skill` as the guard for that case. (Postgres 15+ has
`UNIQUE NULLS NOT DISTINCT` to change this; the plan does not use it.)

```sql
-- Add a column to an existing table (how later schema changes will arrive).
ALTER TABLE runs ADD COLUMN IF NOT EXISTS recursion_limit integer;
```

```sql
-- Remove a column.
ALTER TABLE runs DROP COLUMN recursion_limit;
```

```sql
-- Rename a column.
ALTER TABLE events RENAME COLUMN payload TO envelope;
```

```sql
-- Add a constraint after the fact.
ALTER TABLE runs ADD CONSTRAINT runs_thread_fk FOREIGN KEY (thread_id) REFERENCES threads(thread_id);
```

```sql
-- Delete the table AND all its rows AND its indexes. No undo. IF EXISTS avoids an error when it is already gone.
DROP TABLE IF EXISTS events;
```

```sql
-- Delete every row but keep the table. CASCADE also empties tables whose foreign keys point here (runs -> threads).
TRUNCATE threads, runs, events, skills CASCADE;
```

`TRUNCATE ... CASCADE` is what the contract test's fixture will run between
cases against the test database. Never run it against a database you care
about.

### The complete planned schema (`backend/schema.sql`)

Written as the plan describes it: the docstring schema, `event_offset` instead
of `offset`, the four-column `UNIQUE` replaced by two partial unique indexes,
and the four plain indexes.

```sql
-- Conversations shown in the sidebar.
CREATE TABLE IF NOT EXISTS threads (
  thread_id   text PRIMARY KEY,       -- uuid4.hex (or 'legacy-<run_id>' for pre-thread runs); the dict key today
  title       text,                   -- writable by the user (A1); first message or de-slugged run id
  created_at  timestamptz,            -- first message time
  updated_at  timestamptz,            -- bumped by touch_thread on every new run; sidebar sort key
  deleted_at  timestamptz,            -- NULL = live; set = archived/soft-deleted (A1/A3)
  user_id     text,                   -- owner member; NULL for rows created with AUTH_ENABLED=false
  org_id      text                    -- owner org; NULL likewise
);

-- One row per agent run (what main.py's run_registry dict holds today).
CREATE TABLE IF NOT EXISTS runs (
  run_id       text PRIMARY KEY,                       -- <slug>_<YYYY-MM-DD_HH-MM-SS>_<6 hex>; the PK is the collision guard now
  thread_id    text REFERENCES threads(thread_id),     -- which conversation; NULL only for pre-thread legacy runs until claimed
  workflow_id  text,                                   -- Temporal workflow id, 'agent-<run_id>'
  user_message text,                                   -- the prompt
  status       text,                                   -- 'running' | 'done' | 'error' | 'unknown' | ... (terminal event type)
  created_at   timestamptz,                            -- tz-aware; NULL if the migration could not derive it from the id tail
  user_id      text,                                   -- owner member
  org_id       text                                    -- owner org
);

-- The durable v1 event log (what .events/<run_id>.jsonl holds today).
CREATE TABLE IF NOT EXISTS events (
  run_id       text,                  -- which run
  event_offset int,                   -- position in the stream; called event_offset because OFFSET is a reserved word in SQL
  ts           timestamptz,           -- when the event happened (envelope 'ts')
  type         text,                  -- 'run.started' | 'text.delta' | 'tool.started' | ... (envelope 'type')
  payload      jsonb,                 -- the full v1 envelope, so replay returns it unchanged (wire field stays 'offset')
  user_id      text,                  -- copied from the run row at persist time
  org_id       text,                  -- copied from the run row at persist time
  PRIMARY KEY (run_id, event_offset)  -- one row per (run, offset): the dedup that _save_event does by hand today
);

-- Agent Skills: org/user rows plus enable-override rows for repo-shipped built-ins.
CREATE TABLE IF NOT EXISTS skills (
  skill_id     text PRIMARY KEY,      -- uuid4.hex (opaque, C3); 'builtin-<name>' for override rows
  name         text,                  -- spec-validated at install
  tier         text,                  -- 'built-in' | 'org' | 'user'
  description  text,                  -- shown on the card
  source       text,                  -- 'repo' | 'upload'
  trust_state  text,                  -- 'trusted' | 'untrusted'; untrusted rows are never seeded into agent state
  enabled      boolean,               -- toggled by set_skill_enabled
  body         text,                  -- full SKILL.md
  files        jsonb,                 -- {relative_path: content}
  created_at   timestamptz,           -- install time
  updated_at   timestamptz,           -- last toggle / trust change
  deleted_at   timestamptz,           -- NULL = live; set = soft-deleted
  user_id      text,                  -- installer (user rows: owner); NULL on built-in override rows
  org_id       text                   -- org (org and user rows); NULL on built-in override rows
);

-- Sidebar: newest-updated threads first.
CREATE INDEX IF NOT EXISTS threads_updated_at_idx ON threads (updated_at);

-- get_thread / list_threads run counts: all runs in one thread.
CREATE INDEX IF NOT EXISTS runs_thread_id_idx ON runs (thread_id);

-- count_runs_for_org: this org's runs inside a time window.
CREATE INDEX IF NOT EXISTS runs_org_created_idx ON runs (org_id, created_at);

-- list_skills / skill_rows_for_seed: this org's rows of one tier.
CREATE INDEX IF NOT EXISTS skills_tier_org_idx ON skills (tier, org_id);

-- One LIVE org skill per (name, org), whoever installed it.
CREATE UNIQUE INDEX IF NOT EXISTS skills_org_name_uq
  ON skills (name, org_id) WHERE tier = 'org' AND deleted_at IS NULL;

-- One LIVE user skill per (name, member, org).
CREATE UNIQUE INDEX IF NOT EXISTS skills_user_name_uq
  ON skills (name, user_id, org_id) WHERE tier = 'user' AND deleted_at IS NULL;
```

Two things the schema deliberately does *not* say:

- `events.run_id` has no `REFERENCES runs`. Startup recovery in two processes,
  and the migration reading `.events/*.jsonl` for runs whose registry row was
  lost, can both produce events before or without a run row. The plan tolerates
  that rather than refusing it.
- No `NOT NULL` on `created_at` columns. Pre-August rows had none; the
  migration derives one from the run-id tail and leaves `NULL` when it cannot.

---

## 4. DML: reading and writing rows

DML = Data Manipulation Language: statements about rows. Every `%s` below is
a placeholder psycopg fills from Python (section 5).

```sql
-- Add one row. Column list on the left, values in the same order on the right.
INSERT INTO threads (thread_id, title, created_at, updated_at, deleted_at, user_id, org_id)
VALUES (%s, %s, now(), now(), NULL, %s, %s);
```

```sql
-- Add a row, but if a row with the same (run_id, event_offset) already exists, silently do nothing.
INSERT INTO events (run_id, event_offset, ts, type, payload, user_id, org_id)
VALUES (%s, %s, %s, %s, %s, %s, %s)
ON CONFLICT (run_id, event_offset) DO NOTHING;
```

**`ON CONFLICT DO NOTHING` explained with events.** Today `_save_event` reads
the whole JSONL file once to find the highest offset, keeps it in
`_persisted_max`, and skips any envelope whose offset is not above it. If two
backend processes both recover the same run, both append, and the file gets
duplicates that `_load_events` has to dedupe on read. With the composite primary
key, the *database* refuses a second `(run_id, event_offset)`; `ON CONFLICT ...
DO NOTHING` turns that refusal into a quiet no-op instead of an error. The
columns in parentheses after `ON CONFLICT` must match a unique or primary-key
constraint, so Postgres knows which collision you mean.

```sql
-- Upsert: insert, or if the key exists, update the named columns instead. EXCLUDED is "the row I tried to insert".
INSERT INTO skills (skill_id, name, tier, enabled, trust_state, source, description, created_at, updated_at)
VALUES (%s, %s, 'built-in', %s, 'trusted', 'repo', %s, now(), now())
ON CONFLICT (skill_id) DO UPDATE
  SET enabled = EXCLUDED.enabled, updated_at = now();
```

This is how `set_skill_enabled` handles a built-in: the override row is created
the first time and updated every time after, in one statement.

```sql
-- Read columns from rows that match, sorted, and only the first N.
SELECT thread_id, title, updated_at
FROM threads
WHERE deleted_at IS NULL
ORDER BY updated_at DESC
LIMIT 50;
```

Read it as: `FROM` which table, `WHERE` which rows, `SELECT` which columns,
`ORDER BY` in what order (`DESC` = descending, biggest/newest first; `ASC` or
nothing = ascending), `LIMIT` how many. `SELECT *` means every column.

```sql
-- Count matching rows. Returns exactly one row with one number.
SELECT COUNT(*) FROM events WHERE run_id = %s;
```

```sql
-- Largest value in a column; COALESCE(a, b) returns a unless a is NULL, then b. So "max offset, or -1 if no rows".
SELECT COALESCE(MAX(event_offset), -1) FROM events WHERE run_id = %s;
```

```sql
-- Change columns on matching rows. WITHOUT a WHERE this changes EVERY row.
UPDATE threads SET title = %s, updated_at = now() WHERE thread_id = %s;
```

```sql
-- Remove matching rows for real. WITHOUT a WHERE this empties the table.
DELETE FROM runs WHERE run_id = %s;
```

```sql
-- Soft delete: the row stays, a timestamp marks it dead.
UPDATE threads SET deleted_at = now() WHERE thread_id = %s;
```

```sql
-- Every read of live data filters the dead rows out.
SELECT thread_id FROM threads WHERE deleted_at IS NULL;
```

**`IS NULL` / `IS NOT NULL`, and why `= NULL` never works.** `NULL` means
"unknown". Postgres treats `unknown = anything` as unknown, not as true, so
`WHERE deleted_at = NULL` matches *nothing*, ever, and `WHERE deleted_at <>
NULL` also matches nothing. `IS NULL` is the only way to ask "is this empty?".
The same rule makes `created_at >= %s` false for `NULL` rows, which is exactly
why runs with no `created_at` do not count toward the quota.

```sql
-- IN: matches any value in the list.
SELECT * FROM skills WHERE tier IN ('org', 'user');
```

```sql
-- psycopg cannot expand a Python list into IN (...); pass the list as one parameter and use = ANY.
UPDATE threads SET user_id = %s, org_id = %s WHERE thread_id = ANY(%s);
```

```sql
-- AND / OR, with parentheses to say what groups with what.
SELECT * FROM skills
WHERE deleted_at IS NULL
  AND ( (tier = 'org'  AND org_id = %s)
     OR (tier = 'user' AND user_id = %s AND org_id = %s)
     OR  tier = 'built-in' );
```

```sql
-- Range filter on a timestamptz: from midnight (inclusive) up to, not including, the next midnight.
SELECT COUNT(*) FROM runs
WHERE org_id = %s AND created_at >= %s AND created_at < %s;
```

Use `>=` and `<` (half-open range) rather than `BETWEEN`, which is inclusive on
both ends and would count a run created at exactly midnight twice.

```sql
-- RETURNING: give back columns from the rows the statement touched, so you do not need a second SELECT.
UPDATE threads SET deleted_at = now()
WHERE thread_id = %s AND user_id = %s AND org_id = %s
RETURNING thread_id;
```

If `RETURNING` gives back zero rows, nothing matched: the row is unknown, or
unowned, or already filtered out. That is how the seam's "return False for
unknown/unowned alike" rule maps onto SQL. Without `RETURNING`, psycopg's
`cursor.rowcount` gives the same information as a number.

```sql
-- jsonb access: -> keeps the result as jsonb, ->> turns it into text.
SELECT payload->>'type' AS type, payload->'args' AS args FROM events WHERE run_id = %s;
```

```sql
-- Filter on something inside the JSON.
SELECT COUNT(*) FROM events WHERE run_id = %s AND payload->>'type' = 'tool.started';
```

```sql
-- Newest first.
SELECT run_id, created_at FROM runs ORDER BY created_at DESC;
```

```sql
-- NULLS LAST: when sorting DESC, NULLs come FIRST by default; push them to the end.
SELECT run_id, created_at FROM runs ORDER BY created_at DESC NULLS LAST;
```

```sql
-- JOIN: combine rows from two tables where a condition matches. LEFT JOIN keeps threads that have zero runs.
SELECT t.thread_id, t.title, COUNT(r.run_id) AS run_count
FROM threads t
LEFT JOIN runs r ON r.thread_id = t.thread_id
WHERE t.deleted_at IS NULL
GROUP BY t.thread_id
ORDER BY t.updated_at DESC;
```

`t` and `r` are short aliases for the tables. `GROUP BY t.thread_id` collapses
the joined rows back to one per thread so `COUNT` counts runs per thread.
`COUNT(r.run_id)` counts non-NULL values, so a thread with no runs gets 0, not
1. This single statement replaces the `counts` dict loop in `list_threads`.

```sql
-- A subquery: a SELECT used as a value. Here: 'legacy-<run_id>' only if such a thread exists, else NULL.
UPDATE runs
SET thread_id = COALESCE(thread_id, (SELECT thread_id FROM threads WHERE thread_id = 'legacy-' || runs.run_id))
WHERE user_id = %s AND org_id = %s;
```

`||` joins two strings. The subquery matters because `runs.thread_id` has a
foreign key: setting it to a thread that does not exist would be refused.

---

## 5. Parameters and safety

**Never build SQL with f-strings.** This is wrong:

```python
# WRONG: if title is  '; DROP TABLE threads; --  the database executes it. This is SQL injection.
await conn.execute(f"UPDATE threads SET title = '{title}' WHERE thread_id = '{thread_id}'")
```

```python
# RIGHT: %s are placeholders; the values travel separately and can never be read as SQL.
await conn.execute(
    "UPDATE threads SET title = %s WHERE thread_id = %s",
    (title, thread_id),
)
```

The second argument is a **tuple** (note the trailing comma for a one-element
tuple: `(run_id,)`). psycopg 3 sends the statement and the values to the
server separately (server-side binding), so a value is always a value.
Named placeholders also work: `%(title)s` with a dict `{"title": ...}`.

The `%s` is psycopg's syntax, not Python's `%` formatting, and the type does
not matter: `%s` is used for strings, ints, datetimes and `Jsonb` alike. A
literal `%` inside the SQL text (e.g. in `LIKE 'a%'`) must be doubled: `%%`.

```python
# jsonb in: wrap the Python object so psycopg sends it as JSON, not as a text string.
from psycopg.types.json import Jsonb
await conn.execute("INSERT INTO events (..., payload) VALUES (..., %s)", (..., Jsonb(envelope)))
```

```python
# jsonb out: the column comes back already parsed as a dict/list.
row = await (await conn.execute("SELECT payload FROM events WHERE run_id = %s", (run_id,))).fetchone()
envelope = row[0]  # dict
```

**Dynamic table or column names.** Placeholders only work for *values*. A table
name is not a value, so `%s` cannot stand in for one. For the few places that
need it (the contract test truncating four tables, a migration script looping
over tables), use `psycopg.sql`:

```python
# Identifier quotes and escapes a name safely; SQL holds the trusted statement text.
from psycopg import sql
stmt = sql.SQL("TRUNCATE {} CASCADE").format(sql.Identifier("events"))
await conn.execute(stmt)
```

```python
# Several names at once.
tables = ["threads", "runs", "events", "skills"]
stmt = sql.SQL("TRUNCATE {} CASCADE").format(sql.SQL(", ").join(map(sql.Identifier, tables)))
```

**Transactions in psycopg 3.** A connection is *not* in autocommit mode by
default. The first statement you run silently opens a transaction; nothing is
visible to other connections until you `commit()`. Three ways to deal with it:

```python
# 1. Connection as a context manager: commits when the block ends cleanly, rolls back if an exception escapes.
async with pool.connection() as conn:
    await conn.execute("INSERT INTO threads ...", (...))
    await conn.execute("INSERT INTO runs ...", (...))
# both rows are committed here, together, or neither is
```

```python
# 2. An explicit transaction block inside a connection (nestable; same commit/rollback rule).
async with pool.connection() as conn:
    async with conn.transaction():
        await conn.execute(...)
```

```python
# 3. Autocommit: every statement is its own transaction. Simplest for single-statement seam functions.
async with pool.connection() as conn:
    await conn.set_autocommit(True)
    await conn.execute("UPDATE runs SET status = %s WHERE run_id = %s", (status, run_id))
```

The SQL keywords underneath, which you will see in `psql` and in logs:

```sql
-- Start a group of statements.
BEGIN;
```

```sql
-- Make everything since BEGIN permanent and visible to everyone.
COMMIT;
```

```sql
-- Throw away everything since BEGIN as if it never happened.
ROLLBACK;
```

Where a transaction matters in this slice: `_start_agent_run` writes a run row
and then ensures the thread row. Both in one transaction means a crash between
them cannot leave a run pointing at a thread that does not exist (which the
foreign key would refuse anyway, so insert the thread first, then the run).

---

## 6. Mapping: every seam function, Python today, SQL tomorrow

Tenancy column: the JSON code applies `_owned` (both `user_id` and `org_id`
must equal the identity's). In SQL that becomes `AND user_id = %s AND org_id =
%s` appended to the `WHERE`. When `identity is None` (`AUTH_ENABLED=false`),
the JSON code skips the check; the SQL either omits the clause or uses
`(%s::text IS NULL OR user_id = %s)` so one statement serves both modes. Skills
use `_skill_visible` instead: org rows match on `org_id` only, user rows on
both, built-in rows always. "Owned" below means the per-member rule.

### Threads

| Function | Python today (store.py) | SQL that replaces it | Tenancy |
|---|---|---|---|
| `ensure_thread(thread_id, first_msg, run_id, identity)` | `if thread_id in _threads: return`, else build dict with `_readable()` title, stamp, `_save()`. | `INSERT INTO threads (thread_id, title, created_at, updated_at, deleted_at, user_id, org_id) VALUES (%s, %s, now(), now(), NULL, %s, %s) ON CONFLICT (thread_id) DO NOTHING` | Stamps `user_id`, `org_id` from identity (NULL when None). No filter: it creates. |
| `owns_thread(thread_id, identity)` | `bool(t) and not t.get("deleted_at") and _owned(t, identity)` | `SELECT 1 FROM threads WHERE thread_id = %s AND deleted_at IS NULL AND user_id = %s AND org_id = %s` ; True iff one row comes back | Filter. The point of the function. |
| `touch_thread(thread_id)` | `t["updated_at"] = _now(); _save()` | `UPDATE threads SET updated_at = now() WHERE thread_id = %s` | None (called right after `ensure_thread`/`owns_thread`). |
| `set_title(thread_id, title, identity)` | False if unknown/deleted/unowned; else set title + updated_at, save. | `UPDATE threads SET title = %s, updated_at = now() WHERE thread_id = %s AND deleted_at IS NULL AND user_id = %s AND org_id = %s RETURNING thread_id` ; False iff zero rows | Filter in the `WHERE`; zero rows = 404 whatever the reason. |
| `soft_delete(thread_id, identity)` | False if unknown/unowned; else `deleted_at = _now()`. Idempotent. | `UPDATE threads SET deleted_at = now() WHERE thread_id = %s AND user_id = %s AND org_id = %s RETURNING thread_id` | Filter. Note: no `deleted_at IS NULL` here, so re-deleting still returns True, as today. |
| `list_threads(identity)` | Walk all runs to build `counts`, then list non-deleted owned threads with `run_count`, sort by `updated_at` desc. | `SELECT t.thread_id, t.title, t.created_at, t.updated_at, COUNT(r.run_id) AS run_count FROM threads t LEFT JOIN runs r ON r.thread_id = t.thread_id WHERE t.deleted_at IS NULL AND t.user_id = %s AND t.org_id = %s GROUP BY t.thread_id ORDER BY t.updated_at DESC` | Filter on `t.user_id`/`t.org_id`. The `runs` param is gone; the JOIN reads runs. |
| `get_thread(thread_id, identity)` | None if unknown/deleted/unowned; else thread dict + its runs sorted by `created_at`. | Two statements: `SELECT thread_id, title, created_at, updated_at FROM threads WHERE thread_id = %s AND deleted_at IS NULL AND user_id = %s AND org_id = %s` then `SELECT run_id, status, created_at FROM runs WHERE thread_id = %s ORDER BY created_at NULLS FIRST` | Filter on the thread; the runs query trusts the thread check (runs in an owned thread are owned). |
| `known_thread_ids()` | `{info.get("thread_id") for info in run_registry.values() if info.get("thread_id")}` | `SELECT DISTINCT thread_id FROM runs WHERE thread_id IS NOT NULL` | None: it is a pre-check before `owns_thread`, which does the filtering. |

### Runs

| Function | Python today (main.py) | SQL that replaces it | Tenancy |
|---|---|---|---|
| `create_run(run_id, row) -> bool` | `run_registry[run_id] = {...}; _save_registry()` after `_make_run_id` checked `run_id not in run_registry`. | `INSERT INTO runs (run_id, thread_id, workflow_id, user_message, status, created_at, user_id, org_id) VALUES (%s, %s, %s, %s, 'running', now(), %s, %s) ON CONFLICT (run_id) DO NOTHING RETURNING run_id` ; False iff zero rows (duplicate id, caller re-rolls the suffix) | Stamps `user_id`, `org_id`. |
| `delete_run(run_id)` | `run_registry.pop(run_id, None); _save_registry()` on `WorkflowAlreadyStartedError`. | `DELETE FROM runs WHERE run_id = %s` | None (the row was created milliseconds earlier by the same caller). |
| `get_run(run_id)` | `run_registry.get(run_id)` | `SELECT run_id, thread_id, workflow_id, user_message, status, created_at, user_id, org_id FROM runs WHERE run_id = %s` | None; callers that need ownership use `run_owned`. |
| `run_owned(run_id, identity) -> bool` | `_run_owned`: row exists and both ids match (True for any existing row when identity is None). | `SELECT 1 FROM runs WHERE run_id = %s AND user_id = %s AND org_id = %s` | Filter. The point of the function. |
| `list_runs(identity)` | Loop `run_registry`, skip unowned, list artifact files from disk, sort by directory mtime. | `SELECT run_id, thread_id, workflow_id, user_message, status, created_at FROM runs WHERE user_id = %s AND org_id = %s ORDER BY created_at DESC NULLS LAST` ; the artifact-file listing stays in Python until object storage | Filter. Sort key changes from mtime to `created_at`. |
| `set_run_status(run_id, status)` | `run_registry[run_id]["status"] = evt.type; _save_registry()` (three sites). | `UPDATE runs SET status = %s WHERE run_id = %s` | None: called by the persister/finalizer, which already hold the run. |
| `runs_with_status(status)` | `for run_id, info in run_registry.items(): if info.get("status") != "running": continue` in `_recover_running_runs`. | `SELECT run_id, workflow_id FROM runs WHERE status = %s` | None: startup recovery is process-wide, not per tenant. |
| `count_runs_for_org(org_id, since, until) -> int` | `_quota_status`: loop all runs, parse `created_at`, convert to local zone, count those whose `.date()` is today. | `SELECT COUNT(*) FROM runs WHERE org_id = %s AND created_at >= %s AND created_at < %s` with tz-aware local midnight and next midnight | Filter on `org_id` only (quota is per org). `NULL created_at` rows drop out automatically. |

### Skills

| Function | Python today (store.py / skills.py) | SQL that replaces it | Tenancy |
|---|---|---|---|
| `list_skills(builtins, identity)` | Built-ins from disk with override applied, plus non-deleted org/user rows passing `_skill_visible`; sort by tier order then name. | `SELECT skill_id, name, tier, description, source, trust_state, enabled, files FROM skills WHERE deleted_at IS NULL AND (tier = 'built-in' OR (tier = 'org' AND org_id = %s) OR (tier = 'user' AND user_id = %s AND org_id = %s))` ; merge with disk built-ins and sort in Python as today | `_skill_visible` as a `WHERE`. |
| `get_skill(skill_id, builtins, identity)` | Disk built-in (with override) or visible registry row; None otherwise. | `SELECT skill_id, name, tier, description, source, trust_state, enabled, body, files FROM skills WHERE skill_id = %s AND deleted_at IS NULL AND (tier = 'built-in' OR (tier = 'org' AND org_id = %s) OR (tier = 'user' AND user_id = %s AND org_id = %s))` | Same `WHERE`; None for unknown and invisible alike. |
| `install_skill(name, tier, desc, source, body, files, identity)` | Loop rows for a live, visible `(tier, name)` duplicate, return None; else insert `uuid4().hex` row, untrusted + disabled. | `INSERT INTO skills (skill_id, name, tier, description, source, trust_state, enabled, body, files, created_at, updated_at, deleted_at, user_id, org_id) VALUES (%s, %s, %s, %s, %s, 'untrusted', false, %s, %s, now(), now(), NULL, %s, %s) ON CONFLICT DO NOTHING RETURNING skill_id` ; None iff zero rows | Stamps installer ids. The partial unique indexes enforce the duplicate rule when `org_id` is set; the Python pre-check stays for flag-off rows (`org_id IS NULL`, where unique indexes do not fire). `ON CONFLICT` with no column list means "any unique violation". |
| `set_skill_enabled(skill_id, enabled, builtins, identity)` | Live visible row: set `enabled`, `updated_at`. Else if a disk built-in: create an override row keyed by the builtin id. | Org/user: `UPDATE skills SET enabled = %s, updated_at = now() WHERE skill_id = %s AND deleted_at IS NULL AND (visibility clause) RETURNING skill_id`. Built-in (zero rows and id is a known builtin): the `ON CONFLICT (skill_id) DO UPDATE SET enabled = EXCLUDED.enabled, updated_at = now()` upsert from section 4 | Visibility clause on the UPDATE; the override row is stamped NULL/NULL (project-wide). |
| `set_skill_trust(skill_id, trust_state, identity)` | False for unknown/deleted/built-in/invisible; else set `trust_state`, `updated_at`. | `UPDATE skills SET trust_state = %s, updated_at = now() WHERE skill_id = %s AND deleted_at IS NULL AND tier <> 'built-in' AND (visibility clause) RETURNING skill_id` | Visibility clause. |
| `soft_delete_skill(skill_id, identity)` | False for unknown/built-in/invisible; else `deleted_at = _now()`. | `UPDATE skills SET deleted_at = now() WHERE skill_id = %s AND tier <> 'built-in' AND (visibility clause) RETURNING skill_id` | Visibility clause. Setting `deleted_at` also frees the name in the partial unique index. |
| `skill_rows_for_seed(user_id, org_id)` | `agent/skills.py._registry_rows`: read the whole JSON file, filter with `_row_in_scope`. | `SELECT skill_id, name, tier, enabled, trust_state, deleted_at, body, files FROM skills WHERE deleted_at IS NULL AND (tier = 'built-in' OR (tier = 'org' AND org_id = %s) OR (tier = 'user' AND user_id = %s AND org_id = %s))` | `_row_in_scope` as a `WHERE`. Both None = no identity clause (pre-auth run). The enabled/trusted filtering stays in `seed_files`. |

### Events

| Function | Python today (main.py) | SQL that replaces it | Tenancy |
|---|---|---|---|
| `append_event(run_id, envelope)` | `_save_event`: seed `_persisted_max` by scanning the JSONL, skip offsets at or below it, append one line. | `INSERT INTO events (run_id, event_offset, ts, type, payload, user_id, org_id) VALUES (%s, %s, %s, %s, %s, %s, %s) ON CONFLICT (run_id, event_offset) DO NOTHING` with `envelope["offset"]` going into `event_offset` and `Jsonb(envelope)` into `payload` | Stamps from the envelope (which carries the run's ids). The `_persisted_max` cache stays in front to avoid pointless INSERTs on reconnect. |
| `load_events(run_id, from_offset)` | `_load_events`: read the file, parse each line, dedupe by offset in a dict, return sorted. | `SELECT payload FROM events WHERE run_id = %s AND event_offset >= %s ORDER BY event_offset` ; return the `payload` column of each row | None: the route has already checked `run_owned`. |
| `max_offset(run_id)` | `_current_max_offset`: read the whole file, keep the biggest `offset`, -1 if none. | `SELECT COALESCE(MAX(event_offset), -1) FROM events WHERE run_id = %s` | None. |

### Identity migration helpers

| Function | Python today (store.py) | SQL that replaces it | Tenancy |
|---|---|---|---|
| `backfill_identity(user_id, org_id)` | Loop threads, runs, org/user skills; stamp any with `user_id is None`; return per-table counts. | Three statements: `UPDATE threads SET user_id = %s, org_id = %s WHERE user_id IS NULL` ; `UPDATE runs SET user_id = %s, org_id = %s WHERE user_id IS NULL` ; `UPDATE skills SET user_id = %s, org_id = %s WHERE user_id IS NULL AND tier IN ('org', 'user')` ; counts from `rowcount` | Writes the LEGACY identity onto unstamped rows; built-in override rows are excluded by `tier IN (...)`. Idempotent because `IS NULL` stops matching once stamped. |
| `claim_identity(source, target, unarchive)` | Re-stamp every row owned by `source` to `target`; attach thread-less runs to `legacy-<run_id>` when that thread exists; optionally clear `deleted_at`. | `UPDATE threads SET user_id = %s, org_id = %s, deleted_at = CASE WHEN %s THEN NULL ELSE deleted_at END WHERE user_id = %s AND org_id = %s` ; `UPDATE runs SET user_id = %s, org_id = %s, thread_id = COALESCE(thread_id, (SELECT thread_id FROM threads WHERE thread_id = 'legacy-' \|\| runs.run_id)) WHERE user_id = %s AND org_id = %s` ; `UPDATE skills SET user_id = %s, org_id = %s WHERE tier IN ('org','user') AND user_id = %s AND org_id = %s` | `WHERE user_id = %s AND org_id = %s` selects `source`; `SET` writes `target`. `CASE WHEN ... THEN ... ELSE ... END` is SQL's if/else. Run all three in one transaction. |
| `reassign_threads(thread_ids, target)` | For each id in the set, stamp the thread; stamp every run whose `thread_id` is in the set. | `UPDATE threads SET user_id = %s, org_id = %s WHERE thread_id = ANY(%s)` ; `UPDATE runs SET user_id = %s, org_id = %s WHERE thread_id = ANY(%s)` | Admin operation: no source filter, writes `target`. Unknown ids simply match nothing. |

---

## 7. SQLite

SQLite is a relational database that lives in one file and runs inside your
process with no server; Postgres is a separate server process that many
clients talk to over a network socket. SQLite speaks almost the same SQL but
has looser types, no `timestamptz`/`jsonb`, and one writer at a time, which is
exactly the limit this migration exists to remove. This project already uses
it: `artifacts/.checkpoints.sqlite` is the LangGraph `AsyncSqliteSaver`
checkpointer opened in `temporal/activities.py`, the agent's conversation
memory. That file is untouched by this slice; moving it to
`langgraph-checkpoint-postgres` is a later step.

---

## 8. psql and Docker commands you will type

```powershell
# Start Postgres (and the rest of the compose file) in the background.
docker compose up -d
```

```powershell
# Show the containers, their state and health (wait for postgres to say "healthy").
docker compose ps
```

```powershell
# Show Postgres's own log output (add -f to follow live).
docker compose logs postgres
```

```powershell
# Open an interactive SQL prompt inside the container as user deepagent on database deepagent.
docker compose exec postgres psql -U deepagent -d deepagent
```

Inside `psql` (commands starting with a backslash are psql's own, not SQL, and
need no semicolon; SQL statements must end with `;`):

```
-- List all tables in the database.
\dt
```

```
-- Describe one table: its columns, types, indexes and foreign keys.
\d runs
```

```
-- Toggle expanded output: one column per line instead of a wide grid (useful for rows with long text).
\x
```

```sql
-- A real query: how many events are stored.
SELECT count(*) FROM events;
```

```
-- Quit psql.
\q
```

From outside the container, with the host port the plan maps:

```powershell
# Connect with a local psql client (if installed) over the mapped host port 5433.
psql postgresql://deepagent:deepagent@127.0.0.1:5433/deepagent
```

---

## 9. Glossary

- **Schema**: the definition of the tables, columns, types, constraints and indexes; in this repo, the contents of `backend/schema.sql`. (Postgres also uses "schema" for a namespace inside a database; everything here lives in the default one, `public`.)
- **Migration**: a scripted, repeatable change to data or schema. Here: `migrate_json_to_pg.py` moves the JSON rows into tables once; later, schema changes will arrive as `ALTER TABLE` scripts (Alembic is named in the plan for when that happens).
- **Upsert**: insert-or-update in one statement: `INSERT ... ON CONFLICT ... DO UPDATE`. The built-in skill enable override uses it.
- **Index**: a sorted side structure on one or more columns that lets Postgres find matching rows without scanning the table. Unique indexes also enforce that no two rows share the indexed value(s).
- **Cardinality**: how many distinct values a column has. `status` has about five (low cardinality, an index helps little); `run_id` has one per row (high cardinality, an index is decisive). Also used for relationships: threads to runs is one-to-many.
- **Idempotent**: running it twice has the same effect as running it once. `CREATE TABLE IF NOT EXISTS`, `ON CONFLICT DO NOTHING`, `UPDATE ... WHERE user_id IS NULL` and soft delete are all idempotent; a plain `INSERT` is not.
- **Row scoping**: the application adds `WHERE user_id = %s AND org_id = %s` to every query so a tenant only ever sees its own rows. It is enforced by the code, so a forgotten clause is a leak.
- **Row-level security (RLS)**: Postgres policies attached to a table that filter rows for every query automatically based on session settings (`SET LOCAL app.user_id ...`), so the database enforces tenancy even if the code forgets; a later, separately tracked step.
