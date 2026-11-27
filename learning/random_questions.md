# Random questions, answered plainly

*Your questions about the PostgreSQL plan, in your order and your words. Every
term is explained the first time it shows up. Nothing here assumes you know
databases, async, Docker or git internals. A glossary is at the bottom.*

One correction up front that affects many answers: **"API" in the plan and in
the code always means our FastAPI backend** (`backend/main.py`, the Python web
server on port 8000). It never means the Gemini API. When Gemini is meant, the
docs say "the model" or "Gemini".

---

## 1. What is gitignore btw? How does it work?

Git tracks files. Some files you never want tracked: secrets (`.env`), junk
the computer generates (`__pycache__/`), huge downloads (`node_modules/`), and
now your personal notes (`learning/`).

`.gitignore` is a plain text file at the repo root. Each line is a pattern.
When you run `git status` or `git add .`, git reads the patterns and pretends
matching files do not exist. They stay on your disk; git just never offers to
commit them.

Ours (`.gitignore`) has lines like:

```
.env
artifacts/
node_modules/
learning/
```

The trailing `/` means "a directory with this name". `learning/` therefore
ignores everything inside the folder. Two things to know:

- It only affects **untracked** files. If a file was committed before you
  added the pattern, git keeps tracking it until you run `git rm --cached`.
- You can override it with `git add -f`, which is how people accidentally
  commit secrets. Do not do that to `learning/`.

Analogy: a bouncer's list of names that are not allowed in. The people still
exist outside; they just never get through the door.

---

## 2. Flushed atomically, one backend process, silently loses writes, P0 vs P1, skill seeding on a shared disk, which API

### "Flushed atomically"

The run registry is a Python dictionary in memory:

```python
# backend/main.py
run_registry: dict[str, dict] = {}
```

A dict in memory disappears when the process stops. So every time it changes,
the code writes the whole dict to a file (`artifacts/.run_registry.json`).
That write is the "flush": push what is in memory out to disk.

"Atomically" means the write happens as one indivisible step from the point
of view of anyone reading the file. Here is how:

```python
# backend/main.py, _save_registry()
tmp = REGISTRY_FILE + ".tmp"
with open(tmp, "w", encoding="utf-8") as f:
    json.dump(run_registry, f, indent=2)
    f.flush()
    os.fsync(f.fileno())
os.replace(tmp, REGISTRY_FILE)
```

Line by line:
- Write to a **temporary** file next to the real one. If the process crashes
  halfway, the real file is untouched.
- `f.flush()` pushes Python's buffer to the operating system.
- `os.fsync()` makes the operating system actually put the bytes on the disk
  (not just promise to).
- `os.replace()` renames temp over real. On every modern filesystem a rename
  is all-or-nothing. A reader sees either the old complete file or the new
  complete file, never a half-written one.

Analogy: you write the new page on a fresh sheet, then swap the sheets in one
motion. Nobody ever sees a half-written page.

### "Correct for exactly one backend process"

Picture one process (one running copy of `python -m backend.main`). It owns
the dict. It writes, it reads, the file is just a backup for restarts. No
conflict is possible because there is only one writer.

Now picture **two** processes, A and B, both loaded the file at startup, so
both have their own copy of the dict in their own memory:

1. A creates run X, writes the whole dict (containing X) to the file.
2. B creates run Y, writes **its** whole dict (which never had X) to the file.
3. The file now has Y but not X. Run X exists in Temporal and on A's memory,
   but if A restarts, X is gone.

Nothing crashed. No error was printed. That is what **"silently loses writes"**
means: data vanished and nobody was told. Loud failures are fixable; silent
ones corrupt you for weeks.

The atomic write protects against a *crash mid-write*. It does nothing for
*two writers overwriting each other*. Different problem.

### "Audit P0 vs P1"

The audit (see `docs/HISTORY.md` section 6) ranked findings by priority:
- **P0**: fix before anything else; exploitable or data-destroying right now.
- **P1**: serious, fix soon; not actively breaking today's usage.
- **P2**: should fix; quality or future-proofing.

The registry was rated P1 "today" (one process, so no overwrite happens) and
P0 "the moment there are two processes" (then the overwrite is guaranteed
eventually).

### "Worker's skill seeding shares the same disk with the API"

Two words first.

- **Worker**: the process `python -m temporal.worker`. It is where the agent
  actually runs. It is not the API.
- **Skill seeding**: before each run, the worker copies the skill files
  (`SKILL.md` and friends) into the agent's virtual filesystem so the agent
  can read them. The function is `seed_files` in `agent/skills.py`.

Where does the worker get the org and user skills from? It reads the API's
JSON file directly:

```python
# agent/skills.py
SKILL_REGISTRY_FILE = os.path.join(
    os.environ.get("ARTIFACT_BASE", "./artifacts"), ".skill_registry.json"
)
```

That only works if the worker and the API can both see the same
`artifacts/` folder. On your laptop they can. If you ever deploy the API on
one machine and the worker on another (the normal way to scale), the worker
reads an empty folder and every org skill silently disappears from the agent.
That hidden assumption is what the plan removes: both will read the same
database over the network instead.

### "Is the API Gemini or FastAPI?"

FastAPI. Always, in this plan. See the note at the top.

---

## 3. Optional identity, and are we swapping Python bodies for SQL?

### Optional identity

Every function in `backend/store.py` takes a last argument `identity=None`:

```python
def list_threads(runs: dict, identity: Identity | None = None) -> list[dict]:
```

`Identity` is a tiny two-field record:

```python
class Identity(NamedTuple):
    user_id: str
    org_id: str
```

"Optional" means the caller may pass one or pass nothing. The type
`Identity | None` says exactly that: either an `Identity` or `None`.

- **Pass `None`** (auth off): the function returns every row, no filtering.
  This is how the app behaved before auth existed.
- **Pass an `Identity`** (auth on): the function returns only rows whose
  `user_id` and `org_id` match.

The route decides which to pass:

```python
# backend/main.py
def _ident(p: Principal) -> store.Identity | None:
    return store.Identity(p.user_id, p.org_id) if auth.auth_enabled() else None
```

So one function body serves both modes. That was the point.

(Small correction: the functions live in `backend/store.py`, not
`backend.py`. There is no `backend.py`.)

### Are we swapping bodies for SQL?

Yes, exactly. Today:

```python
def set_title(thread_id, title, identity=None) -> bool:
    t = _threads.get(thread_id)                 # look in a Python dict
    if not t or t.get("deleted_at") or not _owned(t, identity):
        return False
    t["title"] = title
    t["updated_at"] = _now()
    _save()                                     # write the whole JSON file
    return True
```

After, in the Postgres version:

```python
async def set_title(thread_id, title, identity=None) -> bool:
    async with pool.connection() as conn:
        cur = await conn.execute(
            """UPDATE threads SET title = %s, updated_at = now()
               WHERE thread_id = %s AND deleted_at IS NULL
                 AND (%s::text IS NULL OR (user_id = %s AND org_id = %s))""",
            (title, thread_id, uid, uid, oid),
        )
        return cur.rowcount == 1
```

Same name, same arguments, same `True`/`False` answer. The route that calls
it does not know or care which one it got. That is what "swap behind the
seam" means. The **seam** is just the agreed set of function names and
signatures; it is the line where two pieces of code meet.

---

## 4. SQLite checkpointer, how memory works now, why RLS is later

### How DeepAgent remembers a conversation today

Two pieces.

**Piece 1, the thread.** Every run belongs to a thread. The thread id is a
random string the API invents (`uuid4().hex`). When you send a follow-up in
the same conversation, the browser sends the same `thread_id` back:

```python
# backend/main.py, StartRunBody
class StartRunBody(BaseModel):
    message: str
    thread_id: str | None = None
```

**Piece 2, the checkpointer.** The agent framework (LangGraph) can save its
entire state after each step: the messages so far, tool results, the virtual
filesystem. The object that does the saving is called a **checkpointer**.
Ours saves into a SQLite file:

```python
# temporal/activities.py
from langgraph.checkpoint.sqlite.aio import AsyncSqliteSaver
checkpoint_path = os.path.join(ARTIFACT_BASE, ".checkpoints.sqlite")
_checkpointer_cm = AsyncSqliteSaver.from_conn_string(checkpoint_path)
checkpointer = await _checkpointer_cm.__aenter__()
agent = create_agent(checkpointer=checkpointer)
```

and the run is invoked with the thread id as the key:

```python
_config["configurable"] = {"thread_id": input.thread_id}
```

So on turn 2, LangGraph looks up "what did thread 7f3a... look like at the
end of turn 1", loads all those messages back, and appends your new message.
That is the whole memory mechanism. No summaries, no vector search, just the
full transcript reloaded.

**SQLite** is a database that lives in a single file with no server. It is
perfect for one machine. It is wrong the moment two machines need it, because
you cannot share a file across a network safely.

### Does the plan make memory better?

No. This slice does not touch the checkpointer at all. Memory stays in
`.checkpoints.sqlite`, written by the worker. The plan only lists
`langgraph-checkpoint-postgres` as a *later* step: same checkpointer idea,
stored in Postgres, needed only when workers run on more than one machine.

### Why is RLS a later step?

**RLS** is row-level security: a rule you give the database so it hides rows
that do not belong to the current user, no matter what query someone writes.

Today our tenancy works because every query passes `identity` and every
function remembers to filter on it. That is correct but fragile: one
forgotten filter leaks data.

RLS is later for two plain reasons:
1. It can only exist once the data is in Postgres. The JSON files have no
   concept of it. So "move to Postgres" must come first.
2. It changes how connections work: the API must tell the database "this
   request is for user X in org Y" at the start of every request, and the
   database must be set up to read that. That is its own careful piece of
   work, and doing it in the same change as the storage swap doubles the
   things that can go wrong.

---

## 5. Docker, Docker Compose, and how `DATABASE_URL` unset replicates today

### What is Docker and how does it help me?

A **container** is a lightweight, sealed box that contains a program and
everything it needs (its own files, libraries, config). It runs on your
machine but cannot see or mess with the rest of your machine unless you
explicitly allow it.

**Docker** is the tool that builds and runs containers. An **image** is the
frozen recipe (think: the installer); a container is a running instance of
an image (think: the installed, running program).

Why it helps you here: installing PostgreSQL on Windows means a wizard, a
Windows service, a `postgres` user, a data folder under `Program Files`, and
a different experience on every machine. With Docker you type one command
and get a Postgres that is identical on your laptop, on a teammate's Mac,
and on a cloud server. When you are done, delete the container and your
machine is exactly as before.

### What is Docker Compose?

Docker runs one container per command. **Compose** reads a file
(`docker-compose.yml`) that describes one or more containers and their
settings, and starts them together with one command: `docker compose up -d`
(`-d` = detached, run in the background). We only need one container, but
Compose still wins because the settings live in a file in the repo instead
of in a long command you have to remember.

### How does `DATABASE_URL` unset replicate today's behaviour?

`DATABASE_URL` is an environment variable: a named value the operating
system hands to a program when it starts. Ours live in `.env`.

The trick is in the new `backend/store.py`, which becomes a tiny switch:

```python
# backend/store.py (planned)
import os

if os.environ.get("DATABASE_URL"):
    from backend.store_pg import *      # Postgres versions of every function
else:
    from backend.store_json import *    # today's code, renamed
```

`os.environ.get("DATABASE_URL")` returns the value if set, or `None` if not.
`None` is "falsy" in Python, so with the variable unset the `else` branch
runs and `backend.store` is filled with the JSON functions. The rest of the
app does `from backend import store` and calls `store.list_threads(...)`. It
cannot tell which set it got.

So "unset = today's behaviour" is not a claim about clever code. It is that
today's code is still there, unchanged except for the word `async`, and the
switch simply picks it when no database is configured.

This is the same pattern `AUTH_ENABLED` already uses:

```python
# backend/auth.py
def auth_enabled() -> bool:
    return os.environ.get("AUTH_ENABLED", "false").strip().lower() in ("1", "true", "yes")
```

---

## 6. `backend/store_types.py`: same optional identity? "Shared by both backends"?

Yes, the same `Identity` class from question 3, moved into its own tiny file.

"Both backends" here means the two storage implementations: `store_json.py`
and `store_pg.py`. (Confusing word, sorry. In this plan "backend" sometimes
means the FastAPI server and sometimes means "the thing that stores data".
Context tells you which. `store_json` and `store_pg` are **storage
backends**.)

Why move it? Both storage files need `Identity`. If it stayed inside
`store_json.py`, then `store_pg.py` would have to import from `store_json.py`
just to get the type, dragging in all the JSON code it does not want. A
third tiny file that both import from avoids that. It is the same reason a
shared hallway exists between two rooms instead of walking through one room
to reach the other.

---

## 7. `backend/store_json.py`: what is `git mv`, what is async and asyncio

### `git mv`

`git mv old new` renames a file and tells git it was a rename, in one step.
Without it, git sees "old deleted, new created", and `git log` on the new
file starts from nothing. With it, history follows the file, so `git log
backend/store_json.py` still shows every commit that touched `store.py`.
(Git actually detects renames by content similarity, so it usually works
either way, but `git mv` makes it explicit.)

### async and asyncio, from zero

Normal Python runs one line, waits for it to finish, runs the next. If a line
is "ask the database and wait for the answer", the whole program sits there
doing nothing for the 2 milliseconds it takes. For a web server handling 50
browsers at once, that is 50 browsers waiting on one slow line.

**asyncio** is Python's built-in way to do other work while waiting. Three
keywords:

- `async def f():` marks a function as pausable. Calling it does not run it;
  it gives you a **coroutine** object (a paused function).
- `await something` means "pause me here until `something` is done; while I
  am paused, go run somebody else".
- The **event loop** is the scheduler that keeps a list of paused functions
  and resumes whichever one is ready. One loop per thread; FastAPI starts it
  for you.

Concrete:

```python
async def get_thread(thread_id, identity=None):
    row = await db.fetch_one(...)   # pause here; loop serves other requests
    return row                      # resumes when the DB answers
```

Rules that bite:
- You can only `await` inside an `async def`.
- Calling an async function without `await` does nothing (you get a coroutine
  object and a warning).
- A **blocking** call inside async code (a normal function that waits, like
  the old `TavilyClient.search`) freezes the whole loop. That was audit P1
  "sync Tavily". Making the storage functions async avoids repeating it.

### Why does `store_json.py` go async if it only touches files?

Because the two storage backends must have identical signatures so the
switch in question 5 works. If `store_pg.list_threads` is `async def` then
`store_json.list_threads` must be too, or every route would need two code
paths. Inside, the JSON version still does plain file I/O (microseconds,
fine). The `async` on the outside is for shape, not speed.

---

## 8. `backend/store_pg.py`: what is "psycopg3 async pool"

Three words.

- **psycopg**: the Python library that speaks PostgreSQL's network protocol.
  Version 3 is the current one, usually called psycopg3 or just `psycopg`.
- **async**: psycopg3 has `AsyncConnection` and friends that work with
  `await`, so a query pauses the coroutine instead of freezing the loop.
- **pool**: opening a connection to Postgres costs tens of milliseconds
  (TCP handshake, authentication). You do not want that per request. A
  **connection pool** opens a handful once and lends them out:

```python
from psycopg_pool import AsyncConnectionPool

pool = AsyncConnectionPool(DATABASE_URL, min_size=1, max_size=10, open=False)
await pool.open()

async with pool.connection() as conn:       # borrow one
    cur = await conn.execute("SELECT 1")    # use it
    row = await cur.fetchone()
# connection automatically returned to the pool here
```

`min_size`/`max_size`: keep at least 1 warm, never more than 10 open.
`open=False`: build the object now, connect later when we say so (see
question 13 on lazy opening).

---

## 9. `backend/store.py`: why is a single `if` a "30-line facade"?

Fair catch. The `if` is five lines. The thirty come from:

- a docstring explaining the switch (so the next reader does not hunt for
  where `store_pg` gets chosen),
- re-exporting `Identity` so existing code that writes `store.Identity`
  keeps working,
- an `__all__` list naming the public functions, so `from backend.store
  import *` in tests pulls exactly the seam and nothing private,
- a `backend_name()` helper that returns `"json"` or `"pg"` for logs and the
  `/health` route.

**Facade** is the general name for a thin file whose only job is to present
one face over several implementations. It is a pattern, not a size.

---

## 10. `backend/schema.sql`: can I see the SQL?

Yes. This is the file as planned, every line commented. **SQL** is the
language databases understand; `CREATE TABLE` makes a table (a spreadsheet
with fixed columns); each line inside is one column with its type.

```sql
-- backend/schema.sql
-- Applied at startup with CREATE ... IF NOT EXISTS, so running it twice is safe.

-- One row per conversation.
CREATE TABLE IF NOT EXISTS threads (
    thread_id   text PRIMARY KEY,          -- the uuid4 hex the API minted; PRIMARY KEY = unique + indexed
    title       text NOT NULL,             -- first 80 chars of the first message, or renamed
    created_at  timestamptz NOT NULL,      -- timestamp WITH time zone (see question 21)
    updated_at  timestamptz NOT NULL,      -- bumped on every new run; the sidebar sorts on it
    deleted_at  timestamptz,               -- NULL = visible; a time = soft-deleted (hidden, kept)
    user_id     text,                      -- Stytch member_id; NULL for auth-off rows
    org_id      text                       -- Stytch organization_id; NULL for auth-off rows
);
CREATE INDEX IF NOT EXISTS threads_updated_at ON threads (updated_at DESC);  -- sidebar query

-- One row per agent run. Replaces the run_registry dict.
CREATE TABLE IF NOT EXISTS runs (
    run_id       text PRIMARY KEY,         -- <slug>_<timestamp>_<6 hex>
    workflow_id  text NOT NULL,            -- "agent-<run_id>", the Temporal id
    thread_id    text REFERENCES threads,  -- REFERENCES = must match an existing thread_id
    user_message text NOT NULL DEFAULT '', -- the prompt
    status       text NOT NULL,            -- running | done | cancelled | error | unknown
    created_at   timestamptz,              -- NULL only for very old rows the migration could not date
    user_id      text,
    org_id       text
);
CREATE INDEX IF NOT EXISTS runs_thread_id ON runs (thread_id);              -- "runs in this thread"
CREATE INDEX IF NOT EXISTS runs_org_created ON runs (org_id, created_at);   -- daily quota count

-- One row per streamed event. Replaces .events/<run_id>.jsonl.
CREATE TABLE IF NOT EXISTS events (
    run_id       text NOT NULL REFERENCES runs,
    event_offset integer NOT NULL,         -- the durable stream position; "offset" is a reserved word
    ts           timestamptz NOT NULL,
    type         text NOT NULL,            -- text.delta, tool.started, ...
    payload      jsonb NOT NULL,           -- the whole v1 envelope as JSON; jsonb = binary JSON, indexable
    user_id      text,
    org_id       text,
    PRIMARY KEY (run_id, event_offset)     -- the same (run, offset) can only exist once -> dedup for free
);

-- Org and user skills, plus enable/disable override rows for built-ins.
CREATE TABLE IF NOT EXISTS skills (
    skill_id     text PRIMARY KEY,         -- uuid4 hex, or "builtin-<name>" for override rows
    name         text NOT NULL,            -- spec-validated at install
    tier         text NOT NULL,            -- 'built-in' | 'org' | 'user'
    description  text NOT NULL DEFAULT '',
    source       text NOT NULL,            -- 'repo' | 'upload'
    trust_state  text NOT NULL,            -- 'trusted' | 'untrusted'; untrusted is never seeded
    enabled      boolean NOT NULL,
    body         text NOT NULL DEFAULT '', -- the full SKILL.md
    files        jsonb NOT NULL DEFAULT '{}'::jsonb,  -- {relative_path: content}
    created_at   timestamptz NOT NULL,
    updated_at   timestamptz NOT NULL,
    deleted_at   timestamptz,
    user_id      text,
    org_id       text
);
-- Uniqueness rules that match the Python 409 checks (see question 21):
-- one live org skill of a given name per org ...
CREATE UNIQUE INDEX IF NOT EXISTS skills_org_name
    ON skills (name, org_id) WHERE tier = 'org' AND deleted_at IS NULL;
-- ... and one live user skill of a given name per member.
CREATE UNIQUE INDEX IF NOT EXISTS skills_user_name
    ON skills (name, user_id, org_id) WHERE tier = 'user' AND deleted_at IS NULL;
CREATE INDEX IF NOT EXISTS skills_tier_org ON skills (tier, org_id);       -- "skills visible to this org"
```

Types you have not seen: `text` = string of any length; `timestamptz` =
timestamp with time zone; `boolean` = true/false; `integer` = whole number;
`jsonb` = a JSON document stored in a searchable binary form. An **index** is
a lookup structure that makes "find rows where X = ..." fast; without it the
database scans every row.

---

## 11. `backend/migrate_json_to_pg.py`: how would you write that?

A **migration script** here means a one-time program that copies the old
data (JSON files) into the new place (tables). Sketch:

```python
"""Copy artifacts/*.json and .events/*.jsonl into Postgres. Run once."""
import asyncio, json, os, glob, argparse
from backend import store_pg, store_json       # pg = destination; json = source helpers

async def main(dry_run: bool):
    base = os.environ.get("ARTIFACT_BASE", "./artifacts")

    # 1. Read every source file into plain Python dicts. Nothing written yet.
    runs    = json.load(open(f"{base}/.run_registry.json"))
    threads = json.load(open(f"{base}/.thread_registry.json"))
    skills  = json.load(open(f"{base}/.skill_registry.json"))

    # 2. Repair what the DB needs and the files lack:
    #    - runs with no created_at get one derived from the run_id tail
    #      (store_json._run_created_at already does this)
    #    - runs with no thread_id point at "legacy-<run_id>", which load() created
    for run_id, row in runs.items():
        row.setdefault("created_at", store_json._run_created_at(run_id, row) or None)
        row.setdefault("thread_id", f"legacy-{run_id}")

    # 3. Insert in dependency order: threads first (runs REFERENCE them),
    #    then runs, then events (REFERENCE runs), then skills.
    #    Every INSERT uses ON CONFLICT DO NOTHING, so re-running is harmless.
    counts = {"threads": 0, "runs": 0, "events": 0, "skills": 0}
    if not dry_run:
        counts["threads"] = await store_pg.bulk_insert_threads(threads)   # keeps deleted_at as-is
        counts["runs"]    = await store_pg.bulk_insert_runs(runs)
        for path in glob.glob(f"{base}/.events/*.jsonl"):
            run_id = os.path.basename(path)[:-6]
            envelopes = [json.loads(l) for l in open(path, encoding="utf-8") if l.strip()]
            counts["events"] += await store_pg.bulk_insert_events(run_id, envelopes)
        counts["skills"]  = await store_pg.bulk_insert_skills(skills)

    # 4. Report. With --dry-run the counts are what WOULD be written.
    print(counts)

if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("--dry-run", action="store_true")
    asyncio.run(main(ap.parse_args().dry_run))
```

Key ideas: read everything first, fix shapes in Python, insert in the order
the foreign keys demand, make every insert idempotent (safe to repeat), and
offer a `--dry-run` so you can see counts before anything changes.

---

## 12. `docker-compose.yml`: what do 16, named volume, healthcheck, port 5432 mean?

The planned file:

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: deepagent
      POSTGRES_USER: deepagent
      POSTGRES_PASSWORD: deepagent
    ports:
      - "127.0.0.1:5433:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U deepagent -d deepagent"]
      interval: 5s
      timeout: 3s
      retries: 10

volumes:
  pgdata:
```

- **`postgres:16`**: the image name and its version tag. 16 is PostgreSQL
  major version 16 (released 2023). We need 15 or newer for some syntax; 16
  is the current stable choice.
- **`environment`**: variables handed to the container at start. The
  official Postgres image reads these three to create the first database,
  user and password. They only apply on the very first start.
- **`ports: "127.0.0.1:5433:5432"`**: inside the container Postgres listens
  on port 5432 (its default; a **port** is a numbered door on a network
  address). This line says "on your Windows machine, door 5433 forwards to
  the container's door 5432, and only from `127.0.0.1`" (your own machine,
  not the network). We use 5433 on the outside so that if you ever install
  a native Postgres (which grabs 5432) nothing collides. The connection
  string therefore says `:5433`.
- **`volumes: pgdata:/var/lib/postgresql/data`**: containers forget
  everything when deleted. A **volume** is a Docker-managed folder on your
  disk that is mounted into the container. **Named** means Docker tracks it
  by the name `pgdata`, so `docker compose down` and `up` again finds the
  same data. Without this, every restart would be an empty database.
- **`healthcheck`**: a command Docker runs every 5 seconds inside the
  container. `pg_isready` answers "yes" only when Postgres is accepting
  connections. Compose and `start.bat` can wait for "healthy" instead of
  guessing with a `sleep`.

---

## 13. Driver questions: `psycopg[binary,pool]`, "psycopg-based", one driver, `langgraph-checkpoint-postgres`, `AsyncConnectionPool`, one per process, lazy, "worker gets a pool by importing"

### `psycopg[binary,pool]` (psycopg 3)

This is a `pip install` spec. `psycopg` is the package. The square brackets
are **extras**, optional add-ons:
- `binary`: ship a precompiled C helper so you do not need a compiler on
  Windows and queries run faster.
- `pool`: also install `psycopg_pool`, the connection-pool package (question 8).

"(psycopg 3)" just says which major version; `psycopg2` is the old one with
a different API.

### "psycopg-based", "one driver should serve both"

A **driver** is the library that talks to a database. Two popular async
Postgres drivers for Python: `psycopg` (3) and `asyncpg`. They are not
interchangeable; code written for one does not run on the other.

`langgraph-checkpoint-postgres` (next bullet) is written on psycopg. If we
chose asyncpg for our store, a future project would have two drivers, two
pools, two sets of connection settings, two things to debug. Picking psycopg
now means one.

### `langgraph-checkpoint-postgres`

The Postgres version of the checkpointer from question 4. Same job as
`AsyncSqliteSaver` (save the agent's state after each step), stored in
Postgres tables instead of a SQLite file. Not in this slice; mentioned only
so the driver choice makes sense.

### `AsyncConnectionPool`, one per process

The class from question 8. "One per process" because a pool's whole purpose
is to be shared: if every request made its own pool you would be back to
opening connections per request, plus you would exhaust Postgres's
connection limit (default 100). So one module-level pool object per running
Python program: one in the API process, one in the worker process.

### Why opened lazily

**Eager** = open at startup. **Lazy** = open the first time somebody asks.

Two concrete reasons for lazy here:
1. Opening a pool needs a running event loop (question 7). At import time
   (when Python first reads the file) there is no loop yet, so the pool
   cannot open there.
2. Our tests create the app without running its startup hooks (question 18),
   so an eagerly-opened pool would never open in tests and every query would
   fail. Lazy means "first query opens it", which works everywhere.

```python
# store_pg.py (planned)
_pool: AsyncConnectionPool | None = None

async def _ensure_pool() -> AsyncConnectionPool:
    global _pool
    if _pool is None:
        _pool = AsyncConnectionPool(DATABASE_URL, min_size=1, max_size=10, open=False)
        await _pool.open()
        await _apply_schema(_pool)
    return _pool
```

The real server still calls `await store.init()` at startup so the first
user does not pay the connection cost; that is the eager path on top of the
lazy one.

### "Worker gets a pool by importing `backend.store`"

The worker needs to read skills from the database. It should not import
`backend.main`, because that would start the whole FastAPI app inside the
worker. It only needs the storage functions. Since `backend/store_pg.py`
holds its own pool and never imports `main`, the worker can do
`from backend import store` and call `await store.skill_rows_for_seed(...)`;
the first call opens the worker's own pool lazily. "Gets a pool by
importing" is shorthand for that.

---

## 14. Windows event loop: async connections, `add_reader`, proactor, the policy line, the smoke run, asyncpg

This one is genuinely fiddly. Slowly.

### psycopg's async connections

An `AsyncConnection` is a Postgres connection that cooperates with asyncio:
when it is waiting for the server to answer, it tells the event loop "wake me
when there are bytes to read on this socket" and yields.

### `loop.add_reader`

How does it say "wake me when there are bytes"? Through the event loop's
`add_reader(socket, callback)` method: "watch this socket; when it becomes
readable, call this function". psycopg uses it under the hood.

### Proactor vs selector loops

asyncio has two event loop implementations on Windows:
- **SelectorEventLoop**: watches sockets with a `select()`-style poll. It
  supports `add_reader`. Cannot do some things like subprocess pipes well.
- **ProactorEventLoop**: uses Windows's native I/O completion ports. Better
  for pipes and subprocesses. **Does not support `add_reader`** for sockets
  in the way psycopg needs.

Since Python 3.8, the **default on Windows is Proactor**. So out of the box,
psycopg async on Windows raises `NotImplementedError` from `add_reader`.
(The plan says "verify this against installed source" because library
versions change and we do not code from memory.)

### The policy line

```python
import asyncio, sys
if sys.platform == "win32":
    asyncio.set_event_loop_policy(asyncio.WindowsSelectorEventLoopPolicy())
```

A **policy** is asyncio's factory for loops. This line says "on Windows,
whenever a loop is created, make a Selector one". It must run **before any
loop exists**, so it goes at the very top of `backend/main.py` and
`temporal/worker.py`, before uvicorn or `asyncio.run` starts one. If a loop
already exists, the policy change does nothing to it.

### "A smoke run confirms Temporal's SDK is fine on the selector loop"

A **smoke run** is the simplest possible end-to-end test: start everything,
do one real run, see if smoke comes out. Temporal's Python SDK talks to the
server over gRPC; it is believed to work on either loop, but the only way to
be sure is to switch the policy and run one agent task through. If it
breaks, we know before we have written 400 lines on top of the assumption.

### asyncpg

The other async Postgres driver. Faster in benchmarks, and it does not use
`add_reader`, so it works on the Proactor loop. It is the fallback if the
policy switch causes trouble with Temporal. Downside: `langgraph-checkpoint-
postgres` cannot use it, so we would end up with two drivers later.

---

## 15. The seam becomes async: routes as `async def`, exposing async functions, and the table

### Routes being `async def`

A **route** is one URL handler. In FastAPI:

```python
@app.get("/threads")
async def list_threads(p: Principal = Depends(get_principal)):
    return store.list_threads(run_registry, _ident(p))
```

It is already `async def`, which means FastAPI runs it on the event loop
and it *could* await things. Today it does not await the store, because the
store functions are plain `def`. After the change:

```python
    return await store.list_threads(_ident(p))
```

Two edits: `await` added, and the `run_registry` argument removed because
the store now reads its own runs.

### "Expose `async def` functions"

Expose = make available for others to call. The seam exposes functions; the
plan says every one of them becomes `async def` so the route can `await` it
(question 7 explains why the JSON version follows suit).

### The table: is everything under "Function" SQL?

No. The left column is the **Python function name** the seam will offer;
the right column is the **existing code it replaces** in `main.py`. Taking
three rows apart:

**`create_run(run_id, row) -> bool` replaces `run_registry[run_id] = {...}; _save_registry()`**

Today, in `_start_agent_run`:
```python
run_registry[run_id] = {"workflow_id": ..., "status": "running", ...}
_save_registry()
```
Two statements: put a dict in the in-memory dict, then write the whole file.
After: `ok = await store.create_run(run_id, row)`. JSON version does exactly
those two statements and returns `True`. Postgres version does `INSERT INTO
runs ...` and returns `False` if the primary key already exists. Rationale:
the route should not know *how* a run is stored, only that it was.

**`run_owned(run_id, identity) -> bool` replaces `_run_owned`**

Today `_run_owned` in `main.py` reads `run_registry.get(run_id)` and compares
`user_id`/`org_id`. It is already a pure function of "the row and the
identity", so it moves wholesale into the seam. Rationale: ownership logic
belongs next to the data, and the Postgres version is one `SELECT ... WHERE
run_id = %s AND user_id = %s AND org_id = %s`.

**`count_runs_for_org(org_id, since, until) -> int` replaces `_quota_status`**

Today `_quota_status` loops over every row in the dict, parses each
`created_at`, and counts those from today. After: `SELECT count(*) FROM runs
WHERE org_id = %s AND created_at >= %s AND created_at < %s`. Rationale: a
loop over all runs is fine at 100 runs and terrible at 100,000; the
database does this with an index in microseconds.

Every row in the table follows that shape: a `main.py` snippet that reaches
into the dict becomes one named function that both storage backends
implement.

---

## 16. Events: `_persisted_max`, `append_event`, reconnect re-inserting hundreds of rows, startup recovery

### `append_event`

The new name for today's `_save_event(run_id, env)`: "store this one event
envelope for this run". JSON version appends a line to the `.jsonl` file.
Postgres version inserts a row.

### `_persisted_max` in-memory cache

```python
# backend/main.py
_persisted_max: dict[str, int] = {}
```

A dict mapping `run_id` to "the highest offset I have already saved". Why?
Events are saved by two readers at once: the background persister and any
live browser stream. Both see the same events. Without this dict, each event
would be written twice. With it, `_save_event` checks `if offset <=
_persisted_max[run_id]: return` and skips.

### How a reconnect re-inserts hundreds of rows

When a browser reconnects to a running run, the backend subscribes to
Temporal **from offset 0** and replays the whole history to catch up. That
is hundreds of events the persister already saved. With the file backend
the cache catches them. With Postgres, if we dropped the cache, each would
become an `INSERT` that the database rejects on the primary key (harmless,
because of `ON CONFLICT DO NOTHING`) but still a network round trip per
event. Keeping the cache means those inserts are never sent. In Postgres
mode the cache is seeded once from `SELECT max(event_offset)` instead of
scanning a file.

### Startup recovery

`_recover_running_runs()` in `main.py`. When the backend starts, some rows
may still say `status: running` from before it was last stopped. For each:
ask Temporal "is this workflow still running?". If yes, re-attach the
persister so events keep being saved. If no (it finished while we were
down), append a visible "stream was interrupted" note and a terminal event
so the UI never shows a run frozen forever. The plan changes only where the
"which runs are running" list comes from: `runs_with_status("running")`
instead of looping the dict.

---

## 17. `_make_run_id`: dropping the pre-check, and "2000 times prevents duplicates of what"

### What the pre-check is

```python
# backend/main.py
while True:
    run_id = f"{slug}_{timestamp}_{secrets.token_hex(3)}"
    if run_id not in run_registry:
        return run_id
```

After building an id, it checks the in-memory dict: "do I already have this
exact id?" If yes, roll new random hex. The odds of a repeat are 1 in 16
million, so the loop almost never spins; it is belt and braces.

### Why drop it

`run_registry` is going away. The only replacement is a database query, and
that would make `_make_run_id` an `async` function that hits the database
once per call. We do not need it: the `runs` table has `run_id text PRIMARY
KEY`, and a primary key **cannot** have duplicates. If by freak chance two
ids collide, the `INSERT` fails, `create_run` returns `False`, and the
caller rolls a new suffix and tries once more. Same protection, zero extra
queries, function stays synchronous.

### The 2000 calls

`tests/test_run_id.py` calls `_make_run_id("same prompt")` 2000 times within
one second and asserts all 2000 ids are different. The duplicates it guards
against are **duplicate run ids** for near-simultaneous runs with the same
prompt (the original bug, issue #1: double-clicking Send produced two runs
with the same id, and the second one's events vanished). That test still
works after the change because the hex suffix still makes ids distinct; it
just stops asserting anything about the registry.

---

## 18. `init()` / `close()`: what is init, import-time load, lazy vs eager, `TestClient(app)`, why the worker needs lazy

### `init()` and `close()`

Two new seam functions. `init()` = "get ready": for Postgres, open the pool
and create tables if missing. `close()` = "shut down cleanly": close the
pool so Postgres is not left with dangling connections. The JSON backend's
versions do nothing much (the files need no setup).

### Import-time load

**Import time** is the moment Python first reads a module file. Any code at
the top level (not inside a function) runs right then. `main.py` has such
code:

```python
# backend/main.py, top level, runs on import
_load_registry()
store.load(run_registry)
_backfill_legacy_identity()
```

So just importing `backend.main` reads the JSON files into memory. That is
"import-time load". It works for files because reading a file needs nothing
else. It cannot work for Postgres because opening a connection needs a
running event loop and a reachable server, neither of which exists at import.

### Lazy vs eager path

Covered in question 13: eager = open at startup; lazy = open on first use.
We keep both: `init()` at server startup (eager, so the first request is
fast) and `_ensure_pool()` inside every function (lazy, so anything that
skipped startup still works).

### `TestClient(app)` and why it matters

`TestClient` is FastAPI's way to call the app in a test without a real
server. There are two ways to use it:

```python
client = TestClient(app)          # startup hooks DO NOT run
with TestClient(app) as client:   # startup hooks DO run
```

Our test harness (`tests/auth_harness.py`) uses the first form. So if the
Postgres pool only opened in a startup hook, every Postgres-backed test
would fail with "pool not open". The lazy path means the first query opens
it anyway. Changing all tests to the `with` form was the alternative; lazy
is less churn and also needed for the worker, next.

### Why the worker needs the lazy path

The worker is not a FastAPI app. It has no startup hooks. It just imports
`backend.store` and calls a function from inside an activity. Lazy opening
on first call is the only mechanism that works there without inventing a
separate worker-side init step.

---

## 19. Import-time work in `main.py` that would need the DB

The three top-level lines from question 18, each explained:

- `_load_registry()`: reads `.run_registry.json` into the dict; also scans
  `artifacts/` for run folders missing from the file (old runs). Postgres
  version: nothing to load; the rows are already in the table. The folder
  scan disappears (runs created under Postgres always have a row).
- `store.load(run_registry)`: on the very first start after threads were
  introduced, it archived every pre-existing run's thread so the sidebar
  began clean ("A3" in the history doc). It detects "first start" by "the
  threads file does not exist". On a fresh Postgres database that test would
  be true and it would archive everything you just migrated. So the
  Postgres backend never runs this; the migration carries each thread's
  real `deleted_at` instead.
- `_backfill_legacy_identity()`: with auth on, stamps every row that has no
  owner with `legacy`/`legacy` so it lands in one claimable bucket. Still
  needed under Postgres (`UPDATE ... SET user_id='legacy' ... WHERE user_id
  IS NULL`), but it must run after the pool opens, so it moves into the
  first-open path.

Summary: anything that used to happen "because the module was imported"
has to happen "the first time the pool opens" instead, because that is the
first moment a database can be reached.

---

## 20. Hot path: per-event lookup, one query per token batch, resolve the pair, stream vs persister, improving JSON

### What `_v1_envelope` does today

```python
# backend/main.py
def _v1_envelope(offset, evt, run_id):
    info = run_registry.get(run_id) or {}
    base = {..., "user_id": info.get("user_id"), "org_id": info.get("org_id"), ...}
```

For **every single event** (and a run emits hundreds: one per 50 ms of model
text), it looks up the run's row to copy two fields. With a dict that is a
nanosecond. With Postgres it is a `SELECT` over the network: a millisecond
or two, hundreds of times per run, for information that never changes
during the run. That is "one query per token batch" (a token batch is one
`text.delta` event). Wasteful and it adds latency to the live stream.

### "Resolve the pair once"

The pair is `(user_id, org_id)`. Resolve = look it up. Do it once when the
stream or persister opens, keep the two strings in local variables, pass
them to `_v1_envelope` as arguments. Zero lookups per event.

### Stream vs persister

Both read the same Temporal event stream for a run, for different reasons:
- **Stream** (`GET /runs/{id}/stream`): a browser is watching; forward
  events as SSE to it. Exists only while a tab is open.
- **Persister** (`_persist_run` background task): nobody may be watching;
  save every event so the run can be replayed later. Starts with the run
  and runs to completion regardless of browsers.

Each opens its own subscription, so each resolves the pair once at open.

### How this strictly improves the JSON backend

The dict lookup was cheap, but it was still a lookup repeated hundreds of
times for a constant. Doing it once is fewer operations with identical
output. Also, `_v1_envelope` stops depending on a module-level global
(`run_registry`), which makes it a pure function of its inputs and easier to
test. "Strictly" means: no case where the old way was better.

---

## 21. Schema: event offset, wire envelope, `deleted_at IS NULL` on skills, tz-aware bounds

### Event offset

Every event Temporal delivers carries its position in that run's durable
log: 0, 1, 2, ... never repeating, never going backwards, even across
retries. That position is the **offset**. The frontend uses it to drop
duplicates and to resume (`Last-Event-ID: 57` means "send me 58 onward").
In SQL we name the column `event_offset` because `OFFSET` is a reserved word
in SQL (`SELECT ... LIMIT 10 OFFSET 20`) and a column called `offset` would
need quoting in every query.

### Wire envelope

**Wire** = what travels over the network. **Envelope** = the common outer
shape every event has (`v`, `run_id`, `offset`, `ts`, `user_id`, `org_id`,
`type`) wrapped around the type-specific fields. "The wire envelope keeps
the field name `offset`" means the JSON the browser receives is unchanged;
only the database column is renamed. The browser never sees column names.

### Why `deleted_at IS NULL` in the skill uniqueness rule

Skills are **soft-deleted**: deleting sets `deleted_at` to a time instead of
removing the row. That is deliberate (reversible, auditable). But then a
plain "name must be unique" rule would stop you from reinstalling a skill
you deleted, because the dead row still has the name.

A **partial unique index** is a uniqueness rule that applies only to rows
matching a condition. `WHERE tier = 'org' AND deleted_at IS NULL` means
"among live org skills, names are unique". Dead rows are excluded, so
reinstall works, and this is exactly what the Python 409 check already does:

```python
# backend/store.py, install_skill
if row.get("tier") == tier and row.get("name") == name and not row.get("deleted_at") ...
    return None   # -> 409 in the route
```

The database rule and the Python rule now agree.

### Coding tz-aware bounds

A **naive** datetime has no timezone attached; a **tz-aware** one does.
Postgres `timestamptz` compares instants in time, so you must hand it aware
values or you get an error or, worse, a silent hour shift. Today's quota code
already works with the server's local day; the aware version is:

```python
from datetime import datetime, timedelta

now = datetime.now().astimezone()                 # local time, WITH tz attached
start_of_today = now.replace(hour=0, minute=0, second=0, microsecond=0)
start_of_tomorrow = start_of_today + timedelta(days=1)

used = await store.count_runs_for_org(org_id, since=start_of_today, until=start_of_tomorrow)
# SQL: WHERE org_id = %s AND created_at >= %s AND created_at < %s
```

`.astimezone()` with no argument attaches the machine's local zone.
`replace(hour=0, ...)` keeps that zone and zeroes the clock. Half-open range
(`>=` start, `<` next day) avoids off-by-one at midnight. `reset_at` for the
429 response is `start_of_tomorrow`.

---

## 22. Worker

No questions. For review: the only worker change is `seed_files` in
`agent/skills.py` becoming `async` and reading skill rows through the seam
instead of opening the API's JSON file. `temporal/activities.py` adds one
`await`.

---

## Terms used above

- **.gitignore**: a list of file patterns git refuses to track.
- **async / await / coroutine**: Python keywords for pausable functions that let one program wait on many things at once.
- **asyncpg**: an alternative async Postgres driver; fast, Proactor-safe, not usable by LangGraph's checkpointer.
- **atomic write**: a file update that is seen as all-or-nothing (temp file + rename).
- **checkpointer**: LangGraph's component that saves the agent's full state after each step, keyed by thread id.
- **connection pool**: a set of pre-opened database connections lent out per query.
- **container / image / Docker / Compose**: a sealed runnable box / its frozen recipe / the tool that runs them / the tool that runs several from one YAML file.
- **driver**: the library that speaks a database's protocol (psycopg, asyncpg).
- **eager / lazy**: do it at startup / do it on first use.
- **envelope**: the common outer fields every streamed event carries.
- **event loop**: asyncio's scheduler; Selector and Proactor are its two Windows flavours.
- **extras** (`pkg[a,b]`): optional add-on dependencies in a pip install spec.
- **facade**: a thin module presenting one interface over several implementations.
- **flush**: push buffered data out to its destination (memory to file).
- **healthcheck**: a command Docker runs repeatedly to decide if a container is ready.
- **identity**: the `(user_id, org_id)` pair identifying a tenant; `None` means "no filtering".
- **import time**: when Python first reads a module; top-level code runs then.
- **index**: a database lookup structure that makes filtering fast; a **partial** index covers only rows matching a condition; a **unique** index forbids duplicates.
- **jsonb**: Postgres's binary JSON column type.
- **migration script**: a one-off program that copies or reshapes data into a new store.
- **named volume**: Docker-managed persistent storage mounted into a container.
- **offset**: an event's position in a run's durable log.
- **P0 / P1 / P2**: audit priority tiers, most to least urgent.
- **persister**: the background task that saves every event of a run regardless of viewers.
- **port**: a numbered network endpoint; `host:container` mapping forwards one to the other.
- **primary key**: a column (or columns) that must be unique and identify a row.
- **psycopg (3)**: the Postgres driver we use; `psycopg_pool` is its pool package.
- **RLS**: row-level security; the database itself hides rows that do not belong to the current tenant.
- **route**: one URL handler in FastAPI.
- **seam**: the agreed set of function signatures where two layers meet; here, the storage interface.
- **skill seeding**: copying skill files into the agent's virtual filesystem before a run.
- **smoke run**: the simplest full end-to-end check that nothing is obviously broken.
- **soft delete**: marking a row deleted (`deleted_at`) instead of removing it.
- **SQL**: the query language for relational databases.
- **SQLite**: a file-based database with no server.
- **SSE**: Server-Sent Events, the one-way streaming protocol the browser uses to receive events.
- **stream** (route): the live SSE connection a browser opens for a run.
- **TestClient**: FastAPI's in-process test caller; startup hooks run only in the `with` form.
- **timestamptz / tz-aware**: a timestamp that carries its timezone.
- **wire**: whatever travels over the network between browser and server.
- **worker**: the Temporal worker process where the agent actually runs.
