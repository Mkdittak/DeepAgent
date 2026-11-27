# DeepAgent — Python Learning Cheat Sheet (beginner level, repo-specific)

Everything below is a Python feature or library that is *actually used* in
`agent/`, `backend/`, `temporal/`, `tests/` of this repo, plus the pieces the
planned PostgreSQL migration will add (psycopg 3). Every entry has a
**used here:** line pointing at a real `path:line` so you can open it and see
the thing in context. Python version in the venv: **3.13.5**. Library versions
are the ones installed in `.venv` (fastapi 0.141.1, starlette 1.6.0, pydantic
2.13.4, temporalio 1.32.0, deepagents 0.7.8, langchain 1.3.16, langchain-core
1.6.0, langgraph 1.2.11, langgraph-checkpoint-sqlite 3.1.1, pytest 9.1.1,
pytest-asyncio 1.4.0, httpx 0.28.1, stytch 15.3.0, tavily-python 0.8.0,
python-pptx 1.0.2, openpyxl 3.1.5, pyyaml 6.0.3, python-dotenv 1.2.3, uvicorn
0.52.4). psycopg is NOT installed; §7 is from the official docs.

How to read this: one concept per short section. Read the one-line "what it
is", look at the tiny example, then open the "used here" line.

---

## 1. Python basics as used here

### 1.1 Modules and packages

A **module** is one `.py` file. A **package** is a folder containing
`__init__.py` (the file can be empty; it just marks the folder as importable).

```
backend/            <- package (has __init__.py, 0 lines)
  __init__.py
  main.py           <- module  -> importable as backend.main
  store.py          <- module  -> importable as backend.store
```

`python -m backend.main` means "run module `backend.main` as a script". The
`-m` form sets up `sys.path` so `import agent`, `import backend` work from the
repo root. Running `python backend/main.py` directly would *not*.

- used here: `backend/__init__.py`, `temporal/__init__.py`, `agent/__init__.py` (all empty)
- used here: `temporal/worker.py:4-6` (docstring says `python -m temporal.worker`)
- used here: `backend/claim_legacy.py:7` (`python.exe -m backend.claim_legacy --org ...`)
- used here: `pyproject.toml` `[tool.setuptools] packages = ["agent", "backend", "temporal"]` — these three are the importable packages; `tests/` is not a package, so tests do `sys.path.insert(0, ...)` instead (`tests/auth_harness.py:27`).

`__name__` is the module's dotted name. `logging.getLogger(__name__)` names
the logger after the module (`"backend.main"`).

- used here: `backend/main.py:27`

### 1.2 Imports

```python
import os                              # whole module; use as os.path.join(...)
import backend.main as m               # alias; use as m.app, m.run_registry
from datetime import datetime, timezone # pull names in directly
from backend import auth, store        # import submodules of a package
from fastapi.responses import HTMLResponse   # a *local* import inside a function
```

- `import x` — used here: `backend/main.py:13-23`
- `import x as y` — used here: `tests/auth_harness.py:43` (`import backend.main as m`), `tests/test_skills.py:20` (`import agent.skills as skills_mod`)
- `from x import y` — used here: `backend/main.py:24` (`from datetime import datetime, timedelta, timezone`)
- `from package import submodule` — used here: `backend/main.py:43` (`from backend import auth, store`)
- **Local (deferred) import** inside a function: the module is only loaded when that line runs. Used to avoid loading heavy/optional libs on paths that never need them.
  - used here: `backend/auth.py:93` (`from stytch import B2BClient` inside `_build_client`, comment explains why)
  - used here: `agent/tools.py:141-142` (`from pptx import Presentation` inside `generate_pptx`)
  - used here: `temporal/activities.py:148-150, 238-239`
  - used here: `backend/main.py:449` (`from fastapi.responses import HTMLResponse` inside an `if`)
- **Import order matters** when a module reads env vars at import time. `load_dotenv()` is called *before* the project imports so `.env` is already in `os.environ`:
  - used here: `backend/main.py:29-31` then `:33-46`; `tests/auth_harness.py:30-39` sets `os.environ["ARTIFACT_BASE"]` *before* `import backend.main`.
- `# noqa: E402` after an import = "linter, I know this import is not at the top; it is on purpose".
  - used here: `backend/claim_legacy.py:27`, `tests/auth_harness.py:41-45`
- `from __future__ import annotations` — see §2.10.

### 1.3 Functions and arguments

```python
def f(a, b=2, *, c, d=4, **extra):   # a: positional; b: default; * = everything after is keyword-only
    ...                               # c: required keyword-only; **extra: any other keyword args as a dict

f(1, c=3)                 # ok
f(1, 2, c=3, d=5, z=9)    # extra == {"z": 9}
f(1, 2, 3)                # TypeError: c must be passed by keyword
```

- **Positional + default**: `def _load_events(run_id: str, from_offset: int = 0) -> list[dict]` — used here: `backend/main.py:114`
- **Keyword-only via bare `*`**: `async def reverify_network(request, principal, *, resource_id=..., action=...)` — used here: `backend/auth.py:185-191`
- **`**kwargs`** (collect arbitrary keyword args into a dict): `async def start_workflow(self, fn, wi, **kw)` — used here: `tests/auth_harness.py:64`; `def ap(**kw): kw.setdefault("seq", 0); return AgentProgress(**kw)` — used here: `tests/test_envelope.py:5-10`
- **`*args`** (collect positional args into a tuple): `async def _persist(*a, **k)` — used here: `tests/auth_harness.py:114`
- **Calling with keyword args**: `JSONResponse({...}, status_code=404)` — used here: `backend/main.py:417`
- **Unpacking a sequence into positional args with `*`**: `_run_created_at(*items[0])` passes the tuple's two elements as two args — used here: `backend/store.py:181`
- **Unpacking a dict into keyword args with `**`**: `AgentProgress(**kw)` — used here: `tests/test_envelope.py:10`
- **Nested functions (closures)**: a `def` inside a `def`, which can read the outer function's variables — used here: `backend/main.py:987-1035` (`sse`, `replay_gen`, `live_gen`, `pump` all inside `stream_run`); `temporal/activities.py:123-127, 171-224`
- **Default argument gotcha**: defaults are evaluated once. `def create_agent(checkpointer=None)` is fine (`agent/core.py:46`); a mutable default like `= []` would be shared — that is why dataclasses use `field(default_factory=list)` (§2.9). Pydantic *copies* defaults, so `files: dict[str, str] = {}` at `backend/main.py:587` is safe there.

### 1.4 Return values

A function returns `None` if it has no `return`. Multiple values are returned as a **tuple** and unpacked at the call site.

```python
def _sign_artifact(run_id: str, filename: str) -> tuple[str, int]:
    return f"exp={exp}&sig={...}", exp        # tuple of 2
qs, exp = _sign_artifact(run_id, filename)   # unpack
```

- used here: `backend/main.py:283-286` and the call at `:418`
- `return (meta, None)` / `return (None, "error text")` pattern — used here: `agent/skills.py:124-160` (`parse_skill_md` returns `tuple[dict | None, str | None]`), consumed at `backend/main.py:598-600`
- Three values from an `await`: `run_id, workflow_id, thread_id = await _start_agent_run(...)` — used here: `backend/main.py:935-937`
- Returning early (`return` in the middle) as a guard — used here: `backend/store.py:290-291`
- Returning an int exit code from `main()` and passing it to `sys.exit` — `backend/claim_legacy.py:47, 88`

### 1.5 Docstrings

A string literal as the first statement in a module/class/function. Stored in
`__doc__`. Convention here: one-line summary, blank line, details.

- Module docstring: `backend/main.py:1-11`
- Function docstring with Google-style `Args:` / `Returns:` sections: `agent/tools.py:63-71` (**important**: deepagents reads this docstring to describe the tool to the LLM)
- Reusing `__doc__` as CLI help: `argparse.ArgumentParser(description=__doc__, ...)` — used here: `backend/claim_legacy.py:48-50`

### 1.6 `if __name__ == "__main__":`

When a file is *run* (not imported), Python sets `__name__` to `"__main__"`.
Code under this guard runs only when the file is the entry point.

- used here: `backend/main.py:1052-1058` (starts uvicorn), `temporal/worker.py:46-47` (`asyncio.run(main())`), `backend/claim_legacy.py:87-88` (`sys.exit(main())`), `tests/test_skills.py:238-239` (lets a pytest test also run as a script)

### 1.7 f-strings

`f"...{expr}..."` evaluates `expr` and inserts it. `{x!r}` = repr, `{x:12}` = width 12, `{{` and `}}` = literal braces.

```python
f"{run_id}.jsonl"                                        # backend/main.py:85
f"id: {env['offset']}\ndata: {json.dumps(env)}\n\n"      # backend/main.py:988 (expressions, nested quotes)
f"{c.type:12} -> {env['type']:16}"                        # tests/test_envelope.py:30 (format spec = column width)
f"""<style> body {{ font-family: ... }} </style>"""      # agent/tools.py:242-257 (doubled braces = literal CSS braces)
f"Read: {title} — {url}" if title else url               # agent/tools.py:91 (f-string inside a conditional expression)
```

Old-style `%` formatting also appears in the proofs: `"lines=%d, terminal=%s" % (len(partial), ...)` — used here: `tests/proof_backend_restart.py:71-73`. And `str.format` with named fields: `SKILL_MD.format(name=name)` — `tests/auth_harness.py:152` (the template at `:47`). The skills prompt at `agent/skills.py:291-310` is a plain string with `{skills_list}` placeholders that *deepagents* fills with `.format` later.

Triple-quoted strings (`"""..."""`) span lines; a trailing `\` right after the opening quotes swallows the first newline — `agent/core.py:13`. Adjacent string literals inside parentheses are glued together — `agent/tools.py:99-106`, `backend/main.py:190-191`.

### 1.8 Comprehensions

Build a list/dict/set from a loop in one expression. Optional `if` filters.

**List comprehension**
```python
CORS_ORIGINS = [o.strip() for o in os.environ.get("CORS_ORIGINS", _default).split(",") if o.strip()]
```
- used here: `backend/main.py:53-55`; `backend/main.py:132` (`[by_offset[o] for o in sorted(by_offset)]`); `backend/store.py:350-360` (a comprehension building dicts, with a filter); `agent/skills.py:75` (`dirs[:] = [d for d in dirs if d not in _EXCLUDED_SUBDIRS]` — assigning to the *slice* mutates the list `os.walk` is iterating); `backend/main.py:470-474` (multi-line, two `not` filters)

**Dict comprehension**
```python
{p: create_file_data(c) for p, c in skill_seed.items()}
```
- used here: `temporal/activities.py:279`; `agent/skills.py:238-242` (with `isinstance` filter); `agent/skills.py:261-265`

**Set comprehension**
```python
known_threads = {info.get("thread_id") for info in run_registry.values() if info.get("thread_id")}
```
- used here: `backend/main.py:764-766`; `agent/skills.py:256-260`; `tests/test_run_id.py:30` (`{_make_run_id(...) for _ in range(2000)}` — `_` is the conventional name for a loop variable you don't use)

**Generator expression** (like a list comp but lazy, in parentheses or directly inside a call)
```python
any(b["skill_id"] == skill_id for b in builtins)      # backend/main.py:669
sum(1 for s in listed if s["tier"] == "built-in")      # tests/test_skills.py:221
sorted(s["name"] for s in ... if s["tier"] != "built-in")   # tests/auth_harness.py:157
"".join(p.get("text", "") for p in content if isinstance(p, dict))  # tests/test_memory.py:19
next(i for i in ids if not RUN_ID_RE.match(i))         # tests/test_run_id.py:32 (first match)
```

### 1.9 `with` (context managers) and `contextlib.suppress`

`with X as y:` calls `X.__enter__()` at the start and `X.__exit__()` at the end
*even if an exception happens*. Files are the classic case: the file is closed
for you.

```python
with open(path, "r", encoding="utf-8") as f:   # backend/main.py:120
    for line in f:                              # iterating a file yields lines
        ...
with open(tmp, "w", encoding="utf-8") as f:    # "w" = write (truncate), "a" = append (backend/main.py:109)
    json.dump(run_registry, f, indent=2)
```

`contextlib.suppress(ExcType, ...)` = "run this block; if one of these
exceptions is raised, swallow it and continue".

```python
with contextlib.suppress(OSError):
    os.replace(REGISTRY_FILE, corrupt)          # backend/main.py:187-188
with contextlib.suppress(asyncio.CancelledError):
    await task                                  # backend/main.py:1034-1035
with contextlib.suppress(FileNotFoundError):
    os.remove(f)                                # tests/auth_harness.py:88-89
with contextlib.suppress(Exception):            # backend/main.py:983 (swallow *anything*; running stays False)
    desc = await client.get_workflow_handle(workflow_id).describe()
```

Nested `with` (two context managers): `backend/main.py:99-100`.
Other context managers used: `warnings.catch_warnings()` (`backend/auth.py:102`), `tempfile.TemporaryDirectory()` (`tests/test_skills.py:77`), `socket.create_connection(...)` (`tests/test_finished_replay.py:13`), `urllib.request.urlopen(...)` (`tests/sse_client.py:14`), `workflow.unsafe.imports_passed_through()` (`temporal/workflows.py:15`), `httpx.stream(...)` (`tests/proof_auth_live.py:184`). Async ones (`async with`) are in §4.9.

### 1.10 Exceptions

```python
try:
    env = json.loads(line)
except json.JSONDecodeError:        # catch one type
    continue
```
- used here: `backend/main.py:125-128`

```python
try:
    ...
except json.JSONDecodeError as e:   # bind the exception to a name
    logger.error("... (%s)", e)
except OSError as e:                # several except clauses, checked in order
    ...
```
- used here: `backend/main.py:170-197`

**Catching several types in one clause** (a tuple): `except (UnicodeDecodeError, OSError):` — `agent/skills.py:80`; `except (OSError, json.JSONDecodeError):` — `agent/skills.py:234`; `except (ValueError, TypeError) as e:` — `tests/test_skills.py:111`

**`finally`** always runs (success, exception, or `return`): `temporal/activities.py:440-443` (closes the checkpointer), `backend/main.py:1032-1035` (cancels the pump task), `tests/test_skills.py:86-91` (restores a module attribute), `backend/main.py:1010-1011` (puts the `None` sentinel on the queue no matter how the pump ended)

**`raise`** a new exception: `raise RuntimeError("AUTH_ENABLED=true but ...")` — `backend/auth.py:101`. Raising an *instance returned by a helper*: `raise _unauthorized("missing bearer")` — `backend/auth.py:170` (the helper at `:141-145` builds and returns an `HTTPException`).

**Bare `raise`** inside `except` re-raises the current exception after doing something: `temporal/activities.py:416-427, 428-439`; `backend/main.py:801-808`.

**`raise X from None`**: raise a *new* exception and hide the original one from the traceback ("During handling of the above exception..." is suppressed). Used so the 401 does not leak the internal reason to logs/clients.
- used here: `backend/auth.py:178, 227, 228, 230`

**`except Exception`** catches everything that is a normal error (not `KeyboardInterrupt`/`SystemExit`). `asyncio.CancelledError` is *not* an `Exception` subclass in 3.8+, so it must be caught separately: `temporal/activities.py:416` then `:428`. `backend/main.py:832` catches `Exception` so a background task can never crash silently.

**Exception attributes**: `type(e).__name__` gives the class name as a string — `temporal/activities.py:436`, `backend/auth.py:178`; `e.status_code`, `e.detail` on `HTTPException` — `tests/test_forged_jwt.py:119, 158`; `getattr(getattr(e, "details", None), "status_code", None)` reads a nested attribute safely — `backend/auth.py:224`.

**`assert cond, message`**: raises `AssertionError(message)` when `cond` is false. pytest shows the message. `assert r.status_code == 200, (r.status_code, r.text)` — `tests/auth_harness.py:140`; `assert not failed, "..." + "\n  ".join(failed)` — `tests/auth_harness.py:176`.

**`raise SystemExit("msg")`** = exit the script with that message — `tests/test_finished_replay.py:25`.

**`except ...: pass`** = deliberately ignore — `agent/skills.py:118-119`.

### 1.11 `global` and `nonlocal`

Assigning to a name inside a function makes it *local* unless you declare otherwise.

`global NAME` — "the `NAME = ...` in this function means the module-level variable".
```python
_temporal_client: Client | None = None          # module level, backend/main.py:72
async def get_temporal_client() -> Client:
    global _temporal_client                      # backend/main.py:389
    if _temporal_client is None:
        _temporal_client = await Client.connect(addr)
    return _temporal_client
```
- also used here: `backend/store.py:161, 401`; `backend/auth.py:113, 119`; `agent/tools.py:54`
- Note: *mutating* a module-level dict (`run_registry[run_id] = ...`) does NOT need `global`; only *rebinding* the name does. `backend/main.py:771` mutates without `global`.
- Tests reach in and rebind module attributes from outside: `m.get_temporal_client = _client` (`tests/auth_harness.py:121`), `auth._client = fake` (`tests/test_admin_gate.py:131`), `skills_mod.BUILTIN_SKILLS_DIR = ...` (`tests/test_skills.py:87`). This is "monkeypatching".

`nonlocal NAME` — same idea for a variable in the *enclosing function* (closure).
```python
_seq = 0
def next_seq() -> int:
    nonlocal _seq                                # temporal/activities.py:124
    s = _seq
    _seq += 1
    return s
```
- also used here: `temporal/activities.py:213` (`nonlocal token_buffer`)
- A closure that only *reads* or *mutates* (not rebinds) does not need `nonlocal`: `events.append(...)` in `tests/test_concurrency.py:14`; `self._who["p"]` in the lambda at `tests/auth_harness.py:108` (a dict is used precisely so no rebinding is needed).

### 1.12 `lambda`

A one-expression anonymous function. `lambda args: expression`.

```python
runs.sort(key=lambda r: r["mtime"], reverse=True)              # backend/main.py:489
m.app.dependency_overrides[get_principal] = lambda: self._who["p"]   # tests/auth_harness.py:108 (no args)
client.jwks_client.get_signing_key_from_jwt = lambda token: _stytch_jwk   # tests/test_forged_jwt.py:96
E = lambda tag: f"{user}+{tag}@{domain}"                        # tests/proof_auth_live.py:135
(lambda s: s["trust_state"] == "untrusted" and ...)(c.get(...).json())  # tests/test_admin_gate.py:45 (defined and called at once)
```

### 1.13 `sorted(key=...)` and `.sort()`

`sorted(iterable, key=f, reverse=False)` returns a *new* list; `list.sort(...)` sorts in place and returns `None`. `key` is a function that maps each item to the thing to compare.

```python
sorted(by_offset)                                   # dict -> sorted list of its keys, backend/main.py:132
out.sort(key=lambda x: x["updated_at"], reverse=True)       # backend/store.py:361
out.sort(key=lambda s: (_TIER_ORDER.get(s["tier"], 9), s["name"]))  # tuple key = sort by tier then name, backend/store.py:454
items.sort(key=lambda x: _run_created_at(x[0], x[1]))       # backend/store.py:177
sorted(BUILTIN_SKILLS_DIR.iterdir())                # Paths sort alphabetically, agent/skills.py:69
sorted((row.get("files") or {}).keys())             # backend/store.py:431
offs == sorted(offs) and len(set(offs)) == len(offs)   # "strictly increasing and unique" check, tests/proof_kill_worker.py:77
```

### 1.14 Truthiness and `None`

In an `if`, these are **false**: `None`, `False`, `0`, `0.0`, `""`, `[]`, `{}`, `set()`, `()`. Everything else is true.

```python
if not title:                      # empty string -> reject, backend/main.py:523
return tok or None                 # "" -> None, backend/auth.py:138
tid = info.get("thread_id") or f"legacy-{run_id}"   # fallback when missing/empty, backend/store.py:174
now = now or datetime.now().astimezone()             # default when None, backend/main.py:325
(snap.values or {}).get("messages", []) or []        # chain of fallbacks, temporal/activities.py:255
return bool(t) and not t.get("deleted_at") and _owned(t, identity)   # backend/store.py:310
return final_response or f"Task completed. Artifacts: {produced}"    # temporal/activities.py:475
```

- Compare to `None` with `is` / `is not`, never `==`: `if info is None:` — `backend/main.py:251`; `if body.trust_state is not None` — `backend/main.py:638`
- `x if cond else y` (conditional expression): `store.Identity(p.user_id, p.org_id) if auth.auth_enabled() else None` — `backend/main.py:246`; `from_offset = (int(last_id) + 1) if last_id and last_id.lstrip("-").isdigit() else 0` — `backend/main.py:979`
- `isinstance(x, T)` type check at runtime: `backend/main.py:175`, `temporal/activities.py:71-73`; `hasattr(output, "content")` — `temporal/activities.py:367`; `getattr(obj, "name", default)` — `temporal/activities.py:256`
- Chained comparison: `1 <= len(description) <= MAX_DESCRIPTION_LEN` — `agent/skills.py:146`; `reset.hour == reset.minute == reset.second == 0` — `tests/test_quota.py:42`
- `in` on dict (keys), set, list, str: `if run_id not in run_registry` — `backend/main.py:384`; `".." in parts` — `backend/main.py:603`; `"/scripts/" in p` — `tests/test_skills.py:74`; `body.tier not in ("user", "org")` — `backend/main.py:596`
- `any(iterable)` / `all(iterable)`: `backend/main.py:228, 669`; `tests/test_skills.py:72`
- `next(iter(d), None)` = first key of a dict or `None` if empty — `temporal/activities.py:172`
- `max(a, b)`, `min`, `abs`, `sum`, `len`, `range`, `enumerate(seq, start)`, `reversed`, `int()`, `str()`, `bool()`, `list()`, `set()`, `dict()` are builtins: `temporal/activities.py:227`; `agent/tools.py:157` (`enumerate(slides, 1)` starts counting at 1); `tests/test_memory.py:15` (`reversed(msgs)`); `tests/test_quota.py:47` (`abs(...) <= 5`)

### 1.15 Strings, dicts, lists, sets — the methods this repo leans on

Strings: `.strip()`, `.lower()`, `.split(sep)`, `.split(sep, 1)` (`tests/sse_client.py:37`), `.rstrip("-")`, `.startswith`, `.replace`, `.join`, `.partition(" ")` (returns 3-tuple, `backend/auth.py:130`), `.isdigit()` (`backend/main.py:290`), `.lstrip("-")`, `.removeprefix` (`tests/test_finished_replay.py:11`), `.encode("utf-8")` -> bytes / `bytes.decode` (`backend/main.py:279`, `tests/sse_client.py:35`), `.count("\n")` (`tests/test_skills.py:59`), slicing `s[:500]`, `s[5:]`, `text[:1].upper() + text[1:]` (`backend/store.py:144`), raw strings `r"..."` for regexes and Windows paths (`backend/store.py:81`, `tests/proof_kill_worker.py:6`).

Dicts: `d.get(k, default)`, `d.setdefault(k, default)` (`backend/store.py:175`), `d.pop(k, None)` (`backend/main.py:806`), `d.update(other)` and `d.update(k=v, ...)` (`backend/main.py:709`), `.items()/.keys()/.values()`, `{**a, **b}` merge (`backend/store.py:447, 469`), `list(d.items())` to copy before mutating during iteration (`backend/main.py:904`), `dict(d)` shallow copy (`tests/test_registry.py:27`), `.clear()`, `del` is not used.

Lists: `.append`, `.extend` (`tests/proof_kill_worker.py:38`), `.sort`, slicing `[:6]`, `[-1]`, `list[:] = ...`, `list(x)` copy (`tests/auth_harness.py:174`).

Sets: `set()`, `{a, b}`, `.add`, `.discard` (no error if absent, `temporal/activities.py:363`), `in`, `<=` subset (`tests/test_flag_off.py:53`), `set(a) == set(b)` (`tests/proof_two_tabs.py:28`).

Tuples: `(run_id, info)`; a 1-element tuple is `(x,)`. Tuples are immutable and hashable, so they can be dict keys / set members. A tuple of tuples drives a loop: `for label, p in (("B ...", h.B), ("C ...", h.C)):` — `tests/test_idor.py:33`.

Multiple assignment: `uid, oid = info.get("user_id"), info.get("org_id")` — `backend/main.py:856`; `t["user_id"], t["org_id"] = user_id, org_id` — `backend/store.py:208`; `tier, dirname = m.group(1), m.group(2)` — `agent/skills.py:110`; nested unpack `(msg_a, dir_a), (msg_b, dir_b) = await asyncio.gather(...)` — `tests/test_concurrency.py:34`; `for root, dirs, files in os.walk(...)` — `agent/skills.py:72`.

`while True:` + `return` to loop until a condition — `backend/main.py:382-385`. `break`/`continue` — everywhere (`backend/main.py:123-124, 831`). `for _ in range(60):` to retry N times — `tests/test_finished_replay.py:31`.

---

## 2. Type hints used in this repo

Type hints are *annotations*: Python does not enforce them at runtime (except
libraries that choose to read them: FastAPI, pydantic, dataclasses, temporalio).
They document intent and let editors/linters catch mistakes.

```python
def f(a: int, b: str = "x") -> bool: ...     # param types, return type after ->
count: int = 0                                # variable annotation
```

### 2.1 `str | None`
"Either a `str` or `None`". The `|` union syntax is Python 3.10+.
- used here: `backend/main.py:72` (`_temporal_client: Client | None = None`); `backend/main.py:298` (`-> str | None`); `temporal/activities.py:33` (`thread_id: str | None = None`); `backend/main.py:346` (`-> JSONResponse | None`)

### 2.2 `Optional[X]` (older spelling of `X | None`)
Same meaning. Needs `from typing import Optional`.
- used here: `agent/context.py:25, 35-39` (`progress_cb: Optional[ProgressCallback] = None`)

### 2.3 `dict[str, dict]`, `dict[str, int]`, `dict[str, float]`
A dict whose keys are `str` and values are the second type. `dict` alone means "any dict".
- used here: `backend/main.py:70` (`run_registry: dict[str, dict] = {}`); `backend/main.py:80` (`dict[str, int]`); `temporal/activities.py:162` (`tool_timers: dict[str, float] = {}`); `backend/main.py:119` (`dict[int, dict]`); `agent/skills.py:58` (`-> dict[str, str]`)

### 2.4 `list[dict]`, `list[str]`, `list[list]`
- used here: `backend/main.py:114` (`-> list[dict]`); `backend/auth.py:67` (`roles: list[str]`); `agent/tools.py:187` (`rows: list[list]`); `temporal/activities.py:54` (`todos: list[dict] | None = None`); `backend/claim_legacy.py:47` (`argv: list[str] | None = None`)

### 2.5 `tuple[str, int]`, `tuple[dict | None, str | None]`
A fixed-length tuple with a type per position.
- used here: `backend/main.py:283` (`-> tuple[str, int]`); `agent/skills.py:124`; `backend/main.py:323` (`-> tuple[int, datetime]`); `backend/store.py:172` (nested: `dict[str, list[tuple[str, dict]]]`)

### 2.6 `set[str]`
- used here: `temporal/activities.py:163` (`plan_step_ids: set[str] = set()`), `:243`

### 2.7 `Callable[[ArgTypes...], ReturnType]` and `Awaitable[T]`
`Callable[[str, str], Awaitable[None]]` = "a function taking two `str`s and returning something you can `await` that yields `None`" — i.e. an `async def f(a: str, b: str)`.
- used here: `agent/context.py:27-28` (type aliases `ProgressCallback`, `FileCallback`); the matching real function: `temporal/activities.py:171` (`async def _on_tool_progress(label: str, tool_name: str)`); call site `await ctx.progress_cb(label, tool)` — `agent/tools.py:25`
- A **type alias** is just a module-level assignment of a type to a name so it can be reused.

### 2.8 `NamedTuple`
A tuple with named fields and a type per field. Immutable, hashable, unpackable, compares by value.
```python
class Identity(NamedTuple):
    user_id: str
    org_id: str
ident = Identity("member-A", "org-X");  ident.user_id;  u, o = ident
```
- used here: `backend/store.py:84-94`; constructed at `backend/main.py:246`, `backend/claim_legacy.py:63-64`
- String annotation `source: "Identity"` (quotes) — `backend/store.py:226`: a *forward reference*, used when the name may not be defined yet at that point. Harmless here.

### 2.9 `@dataclass`, `field(default_factory=...)`, `frozen=True`
See §3.5 for the class mechanics. As type hints: every attribute line is `name: Type = default`.
- `field(default_factory=list)` — needed because `= []` would share one list across all instances. used here: `backend/auth.py:67`, `temporal/activities.py:53`
- `@dataclass(frozen=True)` makes instances immutable (assigning raises `FrozenInstanceError`) and hashable. used here: `backend/auth.py:61`

### 2.10 `from __future__ import annotations`
Makes *all* annotations in the module lazy strings (not evaluated at definition time). Lets you write `X | None` and forward references freely, and avoids import cycles for type-only names. Must be the first statement after the docstring.
- used here: `backend/auth.py:35`, `agent/context.py:21`, `backend/claim_legacy.py:16`, `tests/auth_harness.py:19`
- Caveat: dataclasses/pydantic/temporalio still resolve the strings when they need them, so the names must be importable in that module.

### 2.11 Other annotation shapes you will see
- Untyped params: `def _extract_text(content) -> str` — `temporal/activities.py:84` (content can be anything)
- `-> None` for "returns nothing": `backend/store.py:127`
- Annotating a local variable with a library type: `queue: asyncio.Queue = asyncio.Queue()` — `backend/main.py:999`; `evt: AgentProgress = item.data` — `backend/main.py:825`
- Generic `ContextVar[Optional[RunContext]]` — `agent/context.py:42`
- Pydantic field types double as validation (see §6.2): `enabled: bool | None = None` — `backend/main.py:622`
- `# type: ignore`-style comments are not used here; `# noqa` (ruff) is.

---

## 3. Classes

### 3.1 `class`, `__init__`, `self`, methods

```python
class _FakeTemporal:
    def __init__(self, started: list):     # constructor; runs on _FakeTemporal(x)
        self._started = started             # instance attribute

    async def start_workflow(self, fn, wi, **kw):   # method; self = the instance
        self._started.append(wi)
```
- used here: `tests/auth_harness.py:60-68`; tiny fake classes `_MS`, `_Resp`, `_Sessions`, `_Client` at `tests/test_admin_gate.py:106-128` (classes can be defined *inside* a function)
- `self` is just the first parameter name by convention; Python passes the instance automatically: `fake.start_workflow(fn, wi)` -> `start_workflow(fake, fn, wi)`.
- Leading underscore `_name` = "private by convention" (nothing enforces it). `_started`, `_who`, `_threads`, `_save_registry`.

### 3.2 Class attributes vs instance attributes

```python
class Harness:
    A = Principal("member-A", "org-X", ["stytch_admin"])   # CLASS attribute: shared, Harness.A
    def __init__(self):
        self.started: list = []                              # INSTANCE attribute: per object
```
- used here: `tests/auth_harness.py:94-96` (class attrs `A`, `B`, `C`) vs `:104-106` (instance attrs); accessed as `h.A` and `Harness.A`
- `@staticmethod` — a function stored on the class that gets no `self`: `Harness.set_auth(on)` — `tests/auth_harness.py:130-132`
- `@classmethod` — gets the class as first arg (`cls`); used by libraries as alternative constructors: `Client.connect(...)`, `WorkflowStreamClient.create(...)`, `AsyncSqliteSaver.from_conn_string(...)`.
- Reading attributes of library objects: `desc.status`, `item.offset`, `item.data`, `evt.type`, `member_session.member_id` — `backend/main.py:912, 825-826, 707`; `backend/auth.py:151-153`

### 3.3 Decorators (what `@something` means)

A decorator is a function that takes a function/class and returns a replacement (or registers it and returns it unchanged). `@d` above `def f` is exactly `f = d(f)`. `@d(args)` first calls `d(args)` to get the decorator, then applies it.

Every decorator in this repo:

| decorator | what it does | used here |
|---|---|---|
| `@app.get("/path")`, `@app.post`, `@app.patch`, `@app.delete` | registers the function as the handler for that HTTP method + path (FastAPI, §6.1) | `backend/main.py:401, 928, 517, 530` |
| `@app.on_event("startup")` | run this coroutine once when the server starts (deprecated in favour of `lifespan`, still works) | `backend/main.py:923-925` |
| `@dataclass`, `@dataclass(frozen=True)` | generate `__init__`, `__repr__`, `__eq__` from the annotated fields (§3.5) | `temporal/activities.py:29, 41`; `backend/auth.py:61`; `temporal/workflows.py:19`; `agent/context.py:31` |
| `@workflow.defn` | mark a class as a Temporal workflow definition | `temporal/workflows.py:39` |
| `@workflow.init` | mark `__init__` as receiving the same input as `run` | `temporal/workflows.py:43` |
| `@workflow.run` | mark the single entry-point coroutine of the workflow | `temporal/workflows.py:50` |
| `@workflow.query` | mark a method as a read-only query clients can call | `temporal/workflows.py:78, 82` |
| `@activity.defn` | mark an async function as a Temporal activity | `temporal/activities.py:106`; `tests/test_retry_offset.py:22` |
| `@staticmethod` | method without `self` | `tests/auth_harness.py:130` |

Signatures verified from `.venv/Lib/site-packages`:
- `temporalio/workflow/_definition.py:34` `def defn(cls)` (also `defn(*, name=..., sandboxed=..., ...)`), `:104 def init(...)`, `:124 def run(fn)`; `temporalio/workflow/_handlers.py:165 def query(fn)` / `query(*, name=..., description=...)`; `temporalio/activity.py:43 def defn(fn)`.

### 3.4 Pydantic `BaseModel` (how FastAPI reads request bodies)

A `BaseModel` subclass declares fields with type hints; constructing it validates and converts the input and raises on bad data.

```python
class StartRunBody(BaseModel):            # backend/main.py:686-688
    message: str                          # required
    thread_id: str | None = None          # optional

@app.post("/runs")
async def create_run(body: StartRunBody, ...):   # backend/main.py:929
    body.message                          # attribute access, already validated
```
FastAPI sees a parameter annotated with a `BaseModel` and reads the JSON request body into it; a body that does not fit returns HTTP 422 automatically.
- used here: `RenameThreadBody` `backend/main.py:513-514`; `InstallSkillBody` `:584-587` (defaults: `tier: str = "user"`, `files: dict[str, str] = {}`); `PatchSkillBody` `:621-623`; `StartRunBody` `:686-688`
- Iterating a dict field: `for rel in body.files:` — `backend/main.py:601`
- Pydantic is also what Stytch's models are built on: `AuthorizationCheck(pydantic.BaseModel)` — `.venv/.../stytch/b2b/models/sessions.py:42`; constructed with keyword args at `backend/auth.py:217-221`.

### 3.5 `@dataclass`

Writes the boilerplate for a "record" class from its annotated fields.

```python
@dataclass
class AgentInput:                      # temporal/activities.py:29-38
    run_id: str                        # required positional/keyword
    user_message: str
    thread_id: str | None = None       # defaulted fields must come after required ones
    recursion_limit: int = 30

AgentInput(run_id="r", user_message="hi")   # generated __init__, keyword args
```
- `field(default_factory=list)` for mutable defaults — `temporal/activities.py:53`, `backend/auth.py:67`
- `frozen=True` -> immutable + hashable — `backend/auth.py:61-70` (`Principal`); methods still allowed (`has_role`, `:69-70`)
- Dataclasses are what temporalio serialises to JSON for workflow/activity inputs and stream items: `WorkflowInput` `temporal/workflows.py:19-36`, `AgentProgress` `temporal/activities.py:41-55`, `Ev` `tests/test_retry_offset.py:16-19`
- `RunContext` dataclass with callback fields — `agent/context.py:31-39`
- Multi-line default with a comment: `recursion_limit: int = (30  # ...)` — `temporal/workflows.py:34-36`

### 3.6 `NamedTuple` (as a class)
See §2.8. The class body is only field annotations + an optional docstring; no `__init__` needed. `backend/store.py:84-94`.

### 3.7 Dunder (double-underscore) methods you will meet
- `__init__` constructor — everywhere above
- `__aenter__` / `__aexit__` — called by `async with`; called *manually* at `temporal/activities.py:156, 443` because the checkpointer has to outlive a single `with` block
- `__enter__` / `__exit__` — called by `with` (TestClient §6.14)
- `__name__`, `__doc__`, `__file__` — module/function metadata: `backend/main.py:27`, `backend/claim_legacy.py:49`, `agent/skills.py:31` (`Path(__file__)` = this file's path)
- `__test__ = False` on `TestClient` tells pytest not to collect it (`starlette/testclient.py:378`)

---

## 4. async and asyncio (read this one twice)

### 4.1 What a coroutine is
`async def` defines a **coroutine function**. Calling it does *not* run it; it returns a **coroutine object** (a paused computation). Something has to drive it: `await`, `asyncio.run`, or `asyncio.create_task`.

```python
async def health():               # backend/main.py:402
    return {"status": "ok"}
health()                          # <coroutine object> — nothing ran yet
await health()                    # runs it, gives {"status": "ok"}
```
- used here: nearly every FastAPI handler (`backend/main.py:402, 412, 426, ...`), every tool (`agent/tools.py:63, 131, 187, 230`), the activity (`temporal/activities.py:107`)

### 4.2 `await`
`await x` means "pause *this* coroutine until `x` finishes, let other things run meanwhile, then give me the result". You can only `await` inside `async def`. Awaitables: coroutines, `asyncio.Task`/`Future`, and objects with `__await__`.

```python
client = await get_temporal_client()                 # backend/main.py:933
desc = await client.get_workflow_handle(wf_id).describe()   # backend/main.py:911
results = await client.search(query, max_results=5)   # agent/tools.py:79 (HTTP call: pauses, no blocking)
await ctx.progress_cb(label, tool)                    # agent/tools.py:25 (awaiting a callback stored in a variable)
```
- Forgetting `await` is the #1 bug: you get a coroutine object instead of a value and a "coroutine was never awaited" warning.

### 4.3 The event loop
One thread, one loop. The loop keeps a list of ready tasks and runs each until it hits an `await` that is not ready, then switches to another. There is no parallelism, only *interleaving at await points*. uvicorn runs the loop for the API (`backend/main.py:1058`); the Temporal worker runs its own (`temporal/worker.py:47`); each activity runs as a task on the worker's loop.

### 4.4 Why blocking calls are bad inside async code
A *blocking* call (`time.sleep`, `requests.get`, a sync DB driver, heavy CPU) never hits an `await`, so the loop cannot switch: **every** other request/stream/activity on that loop freezes until it returns.
- Correct: `await asyncio.sleep(1)` (`tests/test_finished_replay.py:35`), `AsyncTavilyClient` (`agent/tools.py:11`, comment at `:77-78` says exactly this), `AsyncSqliteSaver` (`temporal/activities.py:150`), `sessions.authenticate_jwt_async` (`backend/auth.py:176`).
- Tolerated small sync I/O: `open()/json.dump()` in handlers (`backend/main.py:109-110`) — fast local files, so the pause is tiny. A Postgres migration must use the **async** psycopg API (§7) for the same reason.
- `time.sleep(...)` is only used in the *synchronous* proof scripts that run in their own process (`tests/proof_backend_restart.py:68`).

### 4.5 `asyncio.run(coro)`
Creates a loop, runs `coro` to completion, closes the loop. Use once at the top level of a script. Not allowed when a loop is already running (so never inside a FastAPI handler).
- used here: `temporal/worker.py:47`, `tests/test_concurrency.py:51`, `tests/test_memory.py:62`, `tests/check_wf.py:19`, and to drive one async function from a sync test: `asyncio.run(REAL_GET_PRINCIPAL(req(headers)))` — `tests/test_forged_jwt.py:117`, `tests/test_run_id.py:62`

### 4.6 `asyncio.create_task(coro)` -> `Task`
Schedules `coro` to run *concurrently* on the current loop and returns immediately with a `Task`. The task starts at the next await point. Keep a reference if you need to cancel/await it.

```python
asyncio.create_task(_persist_run(client, workflow_id, run_id))   # backend/main.py:944 — fire-and-forget background persister
task = asyncio.create_task(pump())                               # backend/main.py:1013 — kept, cancelled in finally
task.cancel()                                                    # backend/main.py:1033 — requests CancelledError inside the task
with contextlib.suppress(asyncio.CancelledError):
    await task                                                   # backend/main.py:1034-1035 — wait for it to actually stop
```
- also: `backend/main.py:916` (re-attach persisters on startup)
- `asyncio.gather(c1, c2)` runs several and returns their results as a list, in order — `tests/test_concurrency.py:34-37`

### 4.7 `asyncio.Queue`
An async-safe FIFO. `await q.put(x)`, `x = await q.get()` (waits until an item exists). Used to decouple a producer task from a consumer loop.

```python
queue: asyncio.Queue = asyncio.Queue()           # backend/main.py:999
await queue.put(item)                            # :1007 (producer: pump)
await queue.put(None)                            # :1011 sentinel = "no more items"
item = await asyncio.wait_for(queue.get(), timeout=KEEPALIVE_SECS)   # :1017 (consumer)
if item is None: break                           # :1021
```

### 4.8 `asyncio.wait_for(aw, timeout)`, `asyncio.TimeoutError`, `asyncio.CancelledError`
`wait_for` awaits `aw` but gives up after `timeout` seconds, raising `asyncio.TimeoutError` (alias of builtin `TimeoutError` in 3.11+) and cancelling `aw`.

```python
try:
    item = await asyncio.wait_for(queue.get(), timeout=15)    # backend/main.py:1017
except asyncio.TimeoutError:
    yield ": ping\n\n"                                        # :1018-1019 keepalive, then loop again
```
- also: `tests/check_wf.py:13` (`asyncio.wait_for(h.result(), timeout=10)`)
- **Why the timeout is on the queue, not on `subscribe()`** (`backend/main.py:996-998` comment): `wait_for` *cancels* what it wraps on timeout; cancelling the subscribe iterator would end the stream. `queue.get()` is harmless to cancel.
- `asyncio.CancelledError` is raised *inside* a task when something calls `task.cancel()`. Catch it only to clean up, then re-raise: `temporal/activities.py:416-427` (publish "cancelled" event then `raise`). It is a `BaseException`, so `except Exception` does not catch it.

### 4.9 `async with`
Like `with`, but `__aenter__/__aexit__` are awaited (they may do I/O to open/close).
```python
async with stream_client:                                # backend/main.py:823; temporal/activities.py:131
async with AsyncSqliteSaver.from_conn_string(db) as cp:  # tests/test_memory.py:25
async with Worker(client, task_queue=..., ...):          # tests/test_retry_offset.py:64-69 (worker runs while inside)
```
Manual equivalent when the resource must outlive one block: `cp = await cm.__aenter__()` ... `await cm.__aexit__(None, None, None)` — `temporal/activities.py:155-156, 443`.

### 4.10 `async for`
Iterates an **async iterator** (one whose `__anext__` is awaited — each item may involve I/O).
```python
async for item in progress_topic.subscribe(from_offset=0):   # backend/main.py:824 (Temporal stream)
async for ev in agent.astream_events({...}, version="v2", config=_config):   # temporal/activities.py:275-283 (LLM events)
```
`break` inside works as usual (`backend/main.py:831`).

### 4.11 Async generators (`yield` inside `async def`)
An `async def` containing `yield` returns an **async generator**: something you can `async for` over. Each `yield` hands one item to the consumer; the function pauses until the consumer asks for the next. FastAPI's `StreamingResponse` consumes one to push SSE chunks as they are produced.

```python
async def replay_gen():                        # backend/main.py:990-993
    for env in _load_events(run_id, from_offset):
        yield sse(env)

async def live_gen():                          # backend/main.py:995-1035
    ...
    while True:
        ...
        yield sse(env)                         # one SSE frame
    finally:
        task.cancel()                          # runs when the client disconnects (generator closed) or stream ends

return StreamingResponse(replay_gen() if not running else live_gen(), media_type="text/event-stream")   # :1037-1039
```
A sync generator (plain `def` + `yield`) also exists in the libraries: `AsyncSqliteSaver.from_conn_string` is an `@asynccontextmanager` built from an async generator that `yield`s the saver (`.venv/.../langgraph/checkpoint/sqlite/aio.py:133-145`).

### 4.12 `contextvars.ContextVar` — per-task "globals"
A `ContextVar` holds a value that is **local to the current asyncio task** (each task gets a copy of the context when created). Setting it in one task does not affect another. This is how two concurrent agent runs on one worker each see their own `RunContext` without passing it through every function argument.

```python
_run_context: contextvars.ContextVar[Optional[RunContext]] = contextvars.ContextVar("run_context", default=None)  # agent/context.py:42-44
_run_context.set(ctx)        # agent/context.py:49 — in the activity task, temporal/activities.py:200
_run_context.get()           # agent/context.py:54 — later, deep inside a tool, agent/tools.py:23
```
- Why per-task: the old design used `os.environ["ARTIFACT_DIR"]` and a module global (`agent/context.py:3-10` docstring) which two concurrent runs overwrote. `tests/test_concurrency.py` proves isolation by running two tasks with `asyncio.gather` and `asyncio.sleep(0)` (yield to the loop) between steps (`:21-27`).
- Child tasks (`create_task`) inherit a *copy* of the parent's context at creation; later `set()` in the parent is not seen by the child.

### 4.13 Event loop policies on Windows: Proactor vs Selector, `loop.add_reader`
Windows has two loop implementations:
- **`ProactorEventLoop`** (the default on Windows since 3.8; this venv reports `WindowsProactorEventLoopPolicy`). Uses IOCP. Supports subprocesses and pipes, but does **not** implement `loop.add_reader()` / `loop.add_writer()` (raises `NotImplementedError`).
- **`SelectorEventLoop`** uses `select()`; it *does* support `add_reader`/`add_writer` on sockets, but max 512 sockets and no subprocess pipes.

`loop.add_reader(fd, callback, *args)` registers a callback to be invoked when the file descriptor/socket `fd` is readable. Libraries that wrap a C socket library (psycopg's libpq is one) use it to await "the DB has bytes for me" without a thread. **psycopg's async connection needs `add_reader`, so on Windows you must switch policy before the loop is created:**

```python
import asyncio, sys
if sys.platform == "win32":
    asyncio.set_event_loop_policy(asyncio.WindowsSelectorEventLoopPolicy())
asyncio.run(main())
```
- Must run before `asyncio.run()` / before uvicorn creates its loop. For `uvicorn.run(...)` (`backend/main.py:1058`) put it at the top of the `__main__` block; when launched as `python -m uvicorn backend.main:app` (`tests/proof_backend_restart.py:28-43`) use uvicorn's `--loop asyncio` plus the policy set at module import, or run uvicorn programmatically.
- `asyncio.get_event_loop()` returns the running loop inside a coroutine; outside one it is deprecated — prefer `asyncio.get_running_loop()` inside async code and `asyncio.run()` outside. Not used directly in this repo today.
- Source: Python stdlib docs (asyncio platform support); psycopg docs say "Psycopg is not compatible with the default ProactorEventLoop ... use a different loop, for instance the SelectorEventLoop" (fetched, §7).

### 4.14 Mixing sync and async in tests
- Sync test calling an async function once: `asyncio.run(coro)` (`tests/test_forged_jwt.py:117`).
- `pytest-asyncio` with `asyncio_mode = "auto"` (`pyproject.toml:106`) lets you write `async def test_x():` and pytest runs it on a loop for you. No test here does that yet; the harness is sync + `TestClient`, which runs the ASGI app on its own thread/loop (§6.14).
- Threads are used only in proofs to read two SSE streams at once: `threading.Thread(target=f, args=(...)).start()` / `.join()` — `tests/proof_two_tabs.py:19-24`; `threading.Event()` + `done.wait(timeout=400)` — `tests/proof_kill_worker.py:33, 73`.

---

## 5. Standard library modules used

Format: `function(args) -> return` — what it does — used here.

### 5.1 `os` and `os.path`
- `os.environ.get("NAME", default) -> str | None` — read env var — `backend/main.py:65`; `os.environ["NAME"]` raises `KeyError` if missing — `tests/test_forged_jwt.py:45`; `os.environ["X"] = "v"` set — `tests/auth_harness.py:32`; `os.environ.setdefault(k, v)` — `:36`; `os.environ.copy()` for a child process — `tests/proof_kill_worker.py:62`
- `os.makedirs(path, exist_ok=True) -> None` — create dir and parents, no error if exists — `backend/main.py:76`
- `os.path.join(a, b, ...) -> str` — join with the OS separator — `backend/main.py:66`
- `os.path.isfile(p) -> bool`, `os.path.isdir(p) -> bool` — `backend/main.py:98, 200`
- `os.path.realpath(p) -> str` — absolute path with symlinks/`..` resolved; the traversal guard compares realpaths — `backend/main.py:301-303`; `os.sep` is `"\\"` on Windows — `:303`
- `os.path.splitext("a.html") -> ("a", ".html")` — `backend/main.py:442`
- `os.path.basename(p) -> str` — last component — `agent/tools.py:178`
- `os.path.getmtime(p) -> float` — modification time (epoch seconds) — `backend/main.py:475`
- `os.listdir(dir) -> list[str]` — names in a directory — `backend/main.py:201`
- `os.walk(top)` yields `(root, dirs, files)` for every directory under `top`; mutating `dirs` in place prunes the walk — `agent/skills.py:72-75`
- `os.replace(src, dst) -> None` — atomic rename, overwrites `dst` — `backend/main.py:163` (atomic save pattern: write `.tmp`, `flush`, `fsync`, `replace`)
- `os.fsync(fd)` — force bytes to disk; `f.fileno()` gives the fd — `backend/main.py:162`
- `os.remove(p)`, `os.rmdir(p)` — `tests/test_traversal.py:19-20`
- `os.getcwd() -> str` — `tests/test_memory.py:7`

### 5.2 `json`
- `json.dumps(obj, indent=None) -> str` — Python -> JSON text — `backend/main.py:110`; `indent=2` pretty — `agent/tools.py:116-119`
- `json.dump(obj, fp, indent=2) -> None` — write JSON to an open file — `backend/main.py:160`
- `json.loads(text) -> obj` — JSON text -> Python; raises `json.JSONDecodeError` (subclass of `ValueError`) — `backend/main.py:103-104`
- `json.load(fp) -> obj` — read from a file — `backend/main.py:172`
- Mapping: JSON object->`dict`, array->`list`, string->`str`, number->`int`/`float`, true/false->`True`/`False`, null->`None`. Dataclasses are NOT JSON-serialisable by `json.dumps`; the envelope is built as a plain dict first (`backend/main.py:699-706`).

### 5.3 `re` (regular expressions)
- `re.compile(pattern, flags=0) -> Pattern` — compile once, reuse — `temporal/activities.py:62` (`re.IGNORECASE`), `agent/skills.py:95` (`re.DOTALL` makes `.` match newlines), `backend/store.py:81`
- `pattern.match(s) -> Match | None` — anchored at the start — `agent/skills.py:107`; `pattern.search(s)` — anywhere — `temporal/activities.py:69`, `backend/store.py:150`; `re.match(pattern, s)` module-level form — `backend/store.py:141`
- `m.group(1)` — text of capture group 1 — `backend/store.py:142`; `m.end()` — index after the match — `tests/test_skills.py:59`
- `re.sub(pattern, repl, s) -> str` — replace all matches — `backend/main.py:378` (`re.sub(r"[^a-zA-Z0-9 ]", "", msg)` strips everything but letters/digits/space)
- Regex features used: character classes `[a-z0-9-]`, quantifiers `{1,64}` `{4}` `+` `*?`, groups `(...)`, non-capturing `(?:...)`, optional `?`, anchors `^ $`, lookahead `(?!-)` / `(?!.*--)` and lookbehind `(?<!-)` — `agent/skills.py:42`; `\d` digit, `\s` whitespace — `backend/store.py:81`

### 5.4 `datetime`, `timezone`, `timedelta`
- `datetime.now() -> datetime` (naive, local) — `backend/main.py:381`; `datetime.now(timezone.utc)` (aware, UTC) — `backend/store.py:124`; `datetime.now().astimezone()` (aware, local zone) — `backend/main.py:325`
- `dt.isoformat() -> str` like `2026-10-03T12:00:00+00:00` — `backend/store.py:124`; `datetime.fromisoformat(s) -> datetime` (parse it back; raises `ValueError`) — `backend/main.py:335-337`
- `dt.strftime("%Y-%m-%d_%H-%M-%S") -> str` — custom format — `backend/main.py:381`
- `dt.date() -> date`, `dt.tzinfo`, `dt.astimezone(tz)` — `backend/main.py:326, 338-340`
- `datetime.combine(date, time, tzinfo=...)` and `datetime.min.time()` (= `00:00:00`) — build "next midnight" — `backend/main.py:342`
- `timedelta(days=1)`, `timedelta(minutes=15)`, `timedelta(seconds=2)`, `timedelta(milliseconds=200)` — durations; `dt + timedelta`, `dt - dt -> timedelta`, `.total_seconds() -> float` — `backend/main.py:342, 354`; `temporal/workflows.py:63-68`; `tests/test_retry_offset.py:47-49`
- `reset.hour`, `.minute`, `.second` attributes — `tests/test_quota.py:42`

### 5.5 `time`
- `time.time() -> float` — epoch seconds (wall clock) — `backend/main.py:285, 293`; `int(time.time())` — `tests/test_forged_jwt.py:63`
- `time.monotonic() -> float` — a clock that never goes backwards; use for measuring durations — `temporal/activities.py:298, 345, 373`
- `time.sleep(secs)` — BLOCKING sleep (only in sync proof scripts) — `tests/proof_backend_restart.py:68`

### 5.6 `uuid`
- `uuid.uuid4() -> UUID` — random 128-bit id; `.hex` -> 32 hex chars with no dashes — `backend/main.py:770`, `backend/store.py:509`; `.hex[:8]` short prefix — `tests/test_retry_offset.py:61`

### 5.7 `secrets` (cryptographically strong randomness)
- `secrets.token_hex(n) -> str` — `2n` hex chars — `backend/main.py:275` (32 bytes -> 64-char signing key), `:383` (3 bytes -> 6-char run_id suffix)
- `secrets.token_urlsafe(n) -> str` — `tests/proof_auth_live.py:40`
- Not `random`: `random` is predictable; never use it for tokens/ids that must be unguessable.

### 5.8 `hmac` and `hashlib`
- `hmac.new(key: bytes, msg: bytes, hashlib.sha256) -> HMAC`; `.hexdigest() -> str` — keyed hash used to sign artifact URLs — `backend/main.py:278-280`
- `hmac.compare_digest(a, b) -> bool` — constant-time string compare (prevents timing attacks); ALWAYS use this to compare signatures, not `==` — `backend/main.py:295`
- `hashlib.sha1(b).hexdigest()` — `tests/proof_auth_live.py:108` (Stytch password migrate expects a hash)

### 5.9 `logging`
- `logger = logging.getLogger(__name__)` — a named logger — `backend/main.py:27`
- `logging.basicConfig(level=logging.INFO)` — configure the root logger once (format/level); without it, INFO is hidden — `temporal/activities.py:21`
- `logger.info("...%s...", arg)`, `logger.warning(...)`, `logger.error(...)` — `%s` placeholders are filled lazily by logging (preferred over f-strings in log calls) — `backend/main.py:189-195, 229, 917`; `temporal/activities.py:274`
- `exc_info=True` attaches the traceback — `temporal/activities.py:429`
- `print(..., flush=True)` is used in proofs instead of logging; `flush=True` forces output immediately — `tests/proof_kill_worker.py:30`

### 5.10 `argparse`
```python
ap = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)  # backend/claim_legacy.py:48-50
ap.add_argument("--org", required=True, help="...")         # :51 required string option
ap.add_argument("--from-user", default=auth.LEGACY_USER_ID) # :55 -> attribute a.from_user (dash becomes underscore)
ap.add_argument("--unarchive", action="store_true")         # :57 boolean flag
a = ap.parse_args(argv)                                     # :59 -> Namespace; argv None = use sys.argv
```

### 5.11 `pathlib.Path`
Object-oriented paths. `/` joins.
- `Path(__file__).resolve().parent.parent / "skills" / "built-in"` — `agent/skills.py:31`
- `.is_dir()`, `.is_file()`, `.exists()` — `agent/skills.py:67, 70`; `tests/test_run_id.py:74`
- `.iterdir()` -> child Paths — `agent/skills.py:69`; `.name` last component — `:83`; `.parts` tuple of components — `:74`
- `.relative_to(other) -> Path` — `agent/skills.py:73`
- `.read_text(encoding="utf-8") -> str` — `agent/skills.py:79`; `.write_text(s, encoding=...)` — `tests/test_skills.py:81`
- `.mkdir(parents=True)` — `tests/test_skills.py:83`
- `str(path)` to hand to APIs wanting strings — `tests/auth_harness.py:27`

### 5.12 `dataclasses`
- `from dataclasses import dataclass, field` — `temporal/activities.py:14`. See §3.5.

### 5.13 `typing`
- `NamedTuple` — `backend/store.py:63`; `Awaitable, Callable, Optional` — `agent/context.py:25`. See §2.

### 5.14 `contextlib`
- `contextlib.suppress(*exceptions)` — §1.9. `backend/main.py:14` import.

### 5.15 `urllib.parse.quote` and `urllib.request`
- `quote(s, safe="")` -> percent-encode every special char including `/` (since `safe` is empty), so a run_id/filename is safe inside a URL path segment — `backend/main.py:25, 420`
- `urllib.request.Request(url, data=bytes, headers={...}, method="POST")` + `urllib.request.urlopen(req, timeout=30)` — stdlib HTTP client, no dependency; `r.read() -> bytes`; iterating `r` yields raw lines — `tests/sse_client.py:10-15, 31-35`

### 5.16 `warnings`
- `with warnings.catch_warnings(): warnings.simplefilter("ignore")` — silence warnings inside the block only — `backend/auth.py:102-106`

### 5.17 `sys`
- `sys.path.insert(0, str(Path(...)))` — add a dir to the import search path — `tests/auth_harness.py:27`
- `sys.exit(code)` — `backend/claim_legacy.py:88`; `sys.modules` (dict of loaded modules; `"pytest" in sys.modules` = "am I running under pytest?") — `tests/test_finished_replay.py:21`; `sys.platform == "win32"` — §4.13

### 5.18 Others that appear
- `tempfile.mkdtemp(prefix=...) -> str` (dir you must clean up yourself) — `tests/auth_harness.py:31`; `tempfile.TemporaryDirectory()` context manager (auto-deleted) — `tests/test_skills.py:77`
- `socket.create_connection((host, port), timeout=1)` — TCP "is it up?" probe — `tests/test_finished_replay.py:13`
- `subprocess.run([...], capture_output=True, text=True).stdout`, `subprocess.Popen([...], cwd=, env=, stdout=subprocess.DEVNULL)` — `tests/proof_kill_worker.py:11-23, 64-70`
- `threading.Thread`, `threading.Event` — §4.14
- `contextvars` — §4.12
- `asyncio` — §4

---

## 6. Third-party libraries used

Signatures below were read from the installed source under
`.venv/Lib/site-packages` (file:line given) unless marked otherwise.

### 6.1 FastAPI (`fastapi` 0.141.1, on Starlette 1.6.0)

**`FastAPI(title=...)`** — the ASGI application object. `fastapi/applications.py:58`.
- used here: `app = FastAPI(title="DeepAgent POC")` — `backend/main.py:48`

**Route decorators** `app.get(path, ...)`, `.post`, `.patch`, `.delete` (`fastapi/applications.py:1646` for `get`; all share the same options: `response_model`, `status_code`, `tags`, ...). The decorated function's parameters are filled from the request:
- **Path params**: a `{name}` in the path + a same-named parameter: `@app.get("/artifacts/{run_id}/{filename}")` -> `async def download_artifact(run_id: str, filename: str, ...)` — `backend/main.py:425-426`
- **Query params**: via `request.query_params.get("exp")` (Starlette `QueryParams`, `starlette/requests.py:139`) — `backend/main.py:432-433, 443`. (FastAPI can also map plain `def f(download: bool = False)` params to query strings; this repo reads them off `Request` instead.)
- **Request body**: a parameter typed as a pydantic model (§3.4) — `backend/main.py:929`
- **`Request`**: declare `request: Request` to get the raw Starlette request; `.headers` (case-insensitive `Headers`, `starlette/requests.py:133`) — `backend/main.py:978` (`request.headers.get("last-event-id")`), `backend/auth.py:129`
- **Return values**: return a `dict`/`list` and FastAPI JSON-encodes it with status 200 — `backend/main.py:403, 490`; or return a `Response` subclass yourself (below).

**`Depends(callable)`** (`fastapi/param_functions.py:2283`) — dependency injection. FastAPI calls `callable` (resolving *its* params the same way, e.g. `request: Request`) and passes the result in.
```python
async def get_principal(request: Request) -> Principal: ...           # backend/auth.py:157
async def list_runs(p: Principal = Depends(get_principal)):            # backend/main.py:462
```
- `app.dependency_overrides[get_principal] = lambda: ...` swaps the dependency for tests (`fastapi/applications.py:967`) — `tests/auth_harness.py:108`
- A dependency can `raise HTTPException` to short-circuit the request — `backend/auth.py:170`

**`HTTPException(status_code, detail=None, headers=None)`** (`fastapi/exceptions.py:17`) — raise it anywhere in a handler/dependency; FastAPI turns it into `{"detail": ...}` with that status.
- used here: `backend/auth.py:145, 227, 245`; caught in tests `tests/test_forged_jwt.py:118-119`

**Responses** (`starlette/responses.py`):
- `JSONResponse(content, status_code=200, headers=None, media_type=None, background=None)` (`:181-192`) — `backend/main.py:355-364` (with `status_code=429`, `headers={"Retry-After": ...}`), `:417`
- `HTMLResponse(content, ...)` (`:173`, `media_type="text/html"`) — `backend/main.py:451`
- `FileResponse(path, status_code=200, headers=None, media_type=None, background=None, filename=None, stat_result=None, content_disposition_type="attachment")` (`:296-310`); passing `filename=` adds `Content-Disposition: attachment; filename=...` — `backend/main.py:453`
- `StreamingResponse(content, status_code=200, headers=None, media_type=None, background=None)` (`:222-238`); `content` may be an async generator (`AsyncIterable`) — each yielded `str`/`bytes` is sent as it arrives — `backend/main.py:1037-1045`
- `fastapi.responses` re-exports the Starlette ones — `backend/main.py:35`

**`app.add_middleware(CORSMiddleware, allow_origins=[...], allow_methods=["*"], allow_headers=["*"])`** (`starlette/applications.py:104`; `CORSMiddleware.__init__(app, allow_origins=(), allow_methods=("GET",), allow_headers=(), allow_credentials=False, allow_origin_regex=None, allow_private_network=False, expose_headers=(), max_age=600)` at `starlette/middleware/cors.py:16-27`). CORS = the browser rule that a page at `localhost:3000` may call `localhost:8000` only if the API says so.
- used here: `backend/main.py:57-62`

**`@app.on_event("startup")`** (`fastapi/applications.py:4662-4672`) — run a coroutine at startup. Marked deprecated in favour of `lifespan=` (`:508-535` docs), still functional.
- used here: `backend/main.py:923-925`

**Status codes used**: 200 ok, 404 not found (also used for "exists but not yours" so existence leaks nothing — `backend/main.py:240-241`), 403 forbidden, 401 unauthorized, 409 conflict, 422 validation error, 429 too many requests, 500.

### 6.2 Pydantic (`pydantic` 2.13.4)
- `class X(BaseModel)` (`pydantic/main.py:119`) with annotated fields; `X(**data)` validates; `x.field` attribute access; FastAPI does the construction for request bodies. §3.4.
- used here: `backend/main.py:36, 513, 584, 621, 686`

### 6.3 uvicorn (`uvicorn` 0.52.4)
- `uvicorn.run(app: ASGIApplication | Callable | str, *, host="127.0.0.1", port=8000, ..., reload=False, ...)` (`uvicorn/main.py:494-`). `app` as the string `"backend.main:app"` (module:attribute) is required for `reload=True`, because the reloader re-imports it.
- used here: `backend/main.py:1053-1058` (`uvicorn.run("backend.main:app", host=host, port=8000, reload=True)`)
- CLI form: `python -m uvicorn backend.main:app --host 127.0.0.1 --port 8000 --no-access-log` — `tests/proof_backend_restart.py:28-43`

### 6.4 python-dotenv (`dotenv` 1.2.3)
- `load_dotenv(dotenv_path=None, stream=None, verbose=False, override=False, interpolate=True, encoding="utf-8") -> bool` (`dotenv/main.py:388-395`). Reads `.env` (searched upward from the caller when `dotenv_path` is None) and puts `KEY=value` lines into `os.environ`. `override=False` means existing env vars win.
- used here: `backend/main.py:29-31`, `temporal/worker.py:11-13`, `backend/claim_legacy.py:23-25`; explicit path `load_dotenv(os.path.join(os.getcwd(), ".env"))` — `tests/test_memory.py:7`

### 6.5 temporalio (`temporalio` 1.32.0)

**Client** (`temporalio/client/_client.py`):
- `await Client.connect(target_host: str, *, namespace="default", api_key=None, data_converter=..., tls=None, ...) -> Client` (`:135-158`) — used here: `backend/main.py:392`, `temporal/worker.py:28`
- `await client.start_workflow(workflow_run_method, arg, *, id: str, task_queue: str, execution_timeout=None, retry_policy=None, id_reuse_policy=..., ...) -> WorkflowHandle` (`:397-425` no-arg overload, `:429-436` single-arg overload). Pass the **unbound run method** (`AgentWorkflow.run`) and the single dataclass argument. Raises `WorkflowAlreadyStartedError` if a workflow with that `id` is running — used here: `backend/main.py:788-800`; `tests/test_retry_offset.py:70`
- `client.get_workflow_handle(workflow_id: str, *, run_id=None, first_execution_run_id=None, result_type=None) -> WorkflowHandle` (`:860-867`) — no network call; just a handle — used here: `backend/main.py:911, 953, 984`

**WorkflowHandle** (`temporalio/client/_workflow.py`):
- `await handle.describe() -> WorkflowExecutionDescription`; `.status` is a `WorkflowExecutionStatus` — `backend/main.py:911-912`
- `await handle.cancel() -> None` — request cancellation (the activity sees `CancelledError`) — `backend/main.py:955`
- `await handle.result()` — wait for the workflow's return value — `tests/check_wf.py:13`
- `WorkflowExecutionStatus` is an `IntEnum` (`:1462-`): `RUNNING=1, COMPLETED=2, FAILED=3, CANCELED=4, TERMINATED=5, CONTINUED_AS_NEW=6, TIMED_OUT=7` — used here: `backend/main.py:836-842, 915, 985`; the proofs compare `int(d.status) != 1` — `tests/test_finished_replay.py:33`

**Errors**: `temporalio.exceptions.WorkflowAlreadyStartedError(workflow_id, workflow_type, *, run_id=None)` (`temporalio/exceptions.py:53`) — `backend/main.py:39, 801, 938`; constructed in a test at `tests/test_run_id.py:57`. `temporalio.service.RPCError` (`temporalio/service.py:515`) — any gRPC failure — `backend/main.py:956`.

**RetryPolicy** (`temporalio/common.py:37-`): dataclass with `initial_interval: timedelta = 1s`, `backoff_coefficient: float = 2.0`, `maximum_interval: timedelta | None = None` (default 100x initial), `maximum_attempts: int = 0` (0 = unlimited), `non_retryable_error_types=None` — used here: `temporal/workflows.py:65-69`

**Worker** (`temporalio/worker/_worker.py:101-`): `Worker(client, *, task_queue: str, activities: Sequence[Callable] = [], workflows: Sequence[type] = [], max_concurrent_activities: int | None = None, ...)`; `await worker.run()` runs forever; or `async with Worker(...)` to run while inside the block — used here: `temporal/worker.py:35-43`; `tests/test_retry_offset.py:64-69`

**Workflow side** (`temporalio.workflow`):
- `@workflow.defn` on the class, `@workflow.init` on `__init__(self, input)` (same arg as run), `@workflow.run` on exactly one `async def run(self, input) -> T`, `@workflow.query` on sync methods returning JSON-able values — `temporal/workflows.py:39-84`
- `await workflow.execute_activity(activity_fn, arg, *, start_to_close_timeout: timedelta | None, heartbeat_timeout: timedelta | None, retry_policy: RetryPolicy | None, cancellation_type: ActivityCancellationType = TRY_CANCEL, task_queue=None, schedule_to_close_timeout=None, ...) -> result` (`temporalio/workflow/_activities.py:321-335`). `ActivityCancellationType` is an `IntEnum`: `TRY_CANCEL`, `WAIT_CANCELLATION_COMPLETED`, `ABANDON` (`:71-82`) — used here: `temporal/workflows.py:53-71`
- `with workflow.unsafe.imports_passed_through():` (`temporalio/workflow/_sandbox.py:135`) — workflows run in a sandbox that re-imports modules; wrap imports of non-deterministic/heavy modules so they are passed through instead — `temporal/workflows.py:15-16`
- Workflow code must be deterministic: no `datetime.now()`, no random, no I/O; all of that goes in activities.

**Activity side** (`temporalio.activity`):
- `@activity.defn` on an `async def` (`temporalio/activity.py:43`) — `temporal/activities.py:106`
- `activity.heartbeat(*details) -> None` (`:327`) — tell the server "still alive"; required when `heartbeat_timeout` is set, otherwise the activity is considered dead and retried — `temporal/activities.py:159, 284`
- `activity.info() -> Info` (`:310`); `.attempt` is the retry number (1-based) — `tests/test_retry_offset.py:24`

**WorkflowStream** (`temporalio.contrib.workflow_streams`, experimental; files `_stream.py`, `_client.py`, `_topic_handle.py`, `_types.py`):
- In the workflow: `WorkflowStream()` (`_stream.py:99`) and `stream.topic(name, *, type=T) -> WorkflowTopicHandle[T]` (`:180`) declare the durable log — `temporal/workflows.py:45-46`
- `WorkflowStreamClient.create(client, workflow_id, *, batch_interval=2s, max_batch_size=None, max_retry_duration=600s) -> WorkflowStreamClient` (`_client.py:139-176`) — from the API side — `backend/main.py:821, 1002`
- `WorkflowStreamClient.from_within_activity(*, batch_interval=..., ...)` (`:177-`) — from inside the activity, targets the parent workflow — `temporal/activities.py:130`
- `async with stream_client:` starts/stops the background flusher (`__aenter__/__aexit__` `:221-226`)
- `stream_client.topic(name, *, type=T) -> TopicHandle[T]` (`:263`) — `temporal/activities.py:132`, `backend/main.py:822`
- `topic.publish(value, *, force_flush=False) -> None` (`_topic_handle.py:71`) — buffered, flushed every `batch_interval`; **sync**, no await — `temporal/activities.py:135`; `await stream_client.flush()` forces a flush (`_client.py:328`) — `tests/test_retry_offset.py:30`
- `topic.subscribe(from_offset: int = 0, *, poll_cooldown=100ms) -> AsyncIterator[WorkflowStreamItem[T]]` (`_topic_handle.py:89-117`) — `backend/main.py:824, 1006`; lower-level `stream_client.subscribe(topics, from_offset=0, *, result_type=None, poll_cooldown=...)` (`_client.py:487-`) — `tests/test_retry_offset.py:73`
- `WorkflowStreamItem` dataclass: `.topic: str`, `.data: T`, `.offset: int` (`_types.py:53-76`). **`offset` is assigned by the durable log and is strictly increasing across retries**, which is why dedup/resume keys on `item.offset`, not the activity's own `seq` (`backend/main.py:94, 826`; `tests/test_offset_dedup.py`).

### 6.6 deepagents (`deepagents` 0.7.8)
- `create_deep_agent(model: str | BaseChatModel | None = None, tools: Sequence[BaseTool | Callable | dict] | None = None, *, system_prompt: str | SystemMessage | None = None, middleware: Sequence[AgentMiddleware] = (), subagents=None, skills: list[str] | None = None, memory=None, permissions=None, backend: BackendProtocol | None = None, interrupt_on=None, response_format=None, state_schema=None, context_schema=None, checkpointer: Checkpointer | None = None, store=None, debug=False, name=None, cache=None) -> CompiledStateGraph` (`deepagents/graph.py:268-288`). Plain `async def` functions with docstrings are accepted as `tools` and auto-wrapped; built-in tools `ls, read_file, write_file, edit_file, glob, grep, execute, task` are added (`:291-295`). `model="google_genai:gemini-3.6-flash"` is a `provider:model` string.
  - used here: `agent/core.py:59-96`
- `StateBackend()` (`deepagents/backends/state.py:37`) — the virtual in-state filesystem (files live in the LangGraph `files` channel, not on disk) — `agent/core.py:58`
- `SkillsMiddleware(*, backend: BackendProtocol, sources: Sequence[SkillSource], system_prompt: str | None = SKILLS_SYSTEM_PROMPT)` (`deepagents/middleware/skills.py:802-808`); `sources` entries are `"path"` or `("path", "Label")`; the prompt template must contain `{skills_locations}`, `{skills_load_warnings}`, `{skills_list}` — `agent/core.py:79-87`; `tests/test_skills.py:104-108` checks the template is accepted
- `create_file_data(content: str, created_at: str | None = None, encoding="utf-8") -> FileData` (`deepagents/backends/utils.py:318-322`) — wraps a string as the dict shape the `files` channel expects — `temporal/activities.py:239, 279`
- The returned graph is a LangGraph `CompiledStateGraph`: `await agent.ainvoke(input, config=...)` (`tests/test_memory.py:27`), `agent.astream_events(...)` (§6.7), `await agent.aget_state(config)` -> snapshot with `.values["messages"]` (`temporal/activities.py:254-255`)

### 6.7 LangChain (`langchain` 1.3.16, `langchain-core` 1.6.0)
- `TodoListMiddleware(*, system_prompt=WRITE_TODOS_SYSTEM_PROMPT, tool_description=WRITE_TODOS_TOOL_DESCRIPTION)` (`langchain/agents/middleware/todo.py:203-208`) — adds the `write_todos` tool — `agent/core.py:8, 92`
- `agent.astream_events(input, config=None, *, version="v2", include_names=None, include_types=None, include_tags=None, exclude_*=None, **kwargs) -> AsyncIterator[StreamEvent]` (`langchain_core/runnables/base.py`, `astream_events`). Each event is a dict with keys `event`, `name`, `run_id`, `data`, `tags`, `metadata`, `parent_ids`. Event names used here (table at `base.py:1415-1424`):
  - `on_chat_model_stream` — `data["chunk"]` is an `AIMessageChunk`; `.content` is `str` or a list of `{"type": "text", "text": ...}` parts — `temporal/activities.py:291-301`, text extracted by `_extract_text` `:84-98`
  - `on_tool_start` — `name` = tool name, `data["input"]` = args dict, `run_id` identifies this tool call — `:304-357`
  - `on_tool_end` — `data["output"]` (often a `ToolMessage`, hence `hasattr(output, "content")`) — `:360-389`
  - `on_custom_event` — emitted by `adispatch_custom_event(name, data)` from inside a tool — `:392-408`
- `input` shape: `{"messages": [{"role": "user", "content": "..."}], "files": {...}}` — `temporal/activities.py:276-280`
- `config` shape: `{"recursion_limit": 30, "configurable": {"thread_id": "..."}}` — `temporal/activities.py:227-229`; `tests/test_memory.py:29`. `recursion_limit` = max graph steps before `GraphRecursionError` (comment at `backend/main.py:317-319`).

### 6.8 LangGraph checkpointer (`langgraph-checkpoint-sqlite` 3.1.1)
- `AsyncSqliteSaver.from_conn_string(conn_string: str)` is an **async context manager** (`@asynccontextmanager` over an async generator, `langgraph/checkpoint/sqlite/aio.py:133-145`): `async with AsyncSqliteSaver.from_conn_string(path) as saver:` opens an `aiosqlite` connection and yields the saver. Pass `saver` as `checkpointer=` to `create_deep_agent`; with `config["configurable"]["thread_id"]`, each thread's message history is persisted and reloaded — that is the multi-turn memory.
  - used here: `tests/test_memory.py:25-26`; manual enter/exit so it spans the whole activity: `temporal/activities.py:155-156, 443`
  - Postgres plan: swap for `langgraph-checkpoint-postgres`'s `AsyncPostgresSaver.from_conn_string(...)` (same shape) — comment `temporal/activities.py:145-147`

### 6.9 Tavily (`tavily-python` 0.8.0)
- `AsyncTavilyClient(api_key: str | None = None, ...)` (`tavily/async_tavily.py:47-57`); falls back to `TAVILY_API_KEY` env if `None` — `agent/tools.py:59`
- `await client.search(query: str, search_depth=None, topic=None, time_range=None, max_results: int = None, include_domains=None, exclude_domains=None, include_answer=None, include_raw_content=None, include_images=None, timeout: float = 60, ...) -> dict` (`:265-288`). The dict has `"results": [{"title", "url", "content", ...}]` — `agent/tools.py:79-80`

### 6.10 python-pptx (`pptx` 1.0.2)
- `Presentation(pptx: str | IO[bytes] | None = None) -> Presentation` (`pptx/api.py:21`); `None` = blank default template — `agent/tools.py:147`
- `prs.slide_layouts[0]` (title) / `[1]` (title + content); `prs.slides.add_slide(layout) -> Slide`; `slide.shapes.title.text = ...`; `slide.placeholders[1]` -> body placeholder; `.text_frame`; `tf.clear()`, `tf.text = ...`, `p = tf.add_paragraph(); p.text = ...; p.level = 0`; `prs.save(path)` — `agent/tools.py:150-177`
- `pptx.util.Inches`, `Pt` (`pptx/util.py:58, 97`) are imported at `agent/tools.py:142` but not used.

### 6.11 openpyxl (`openpyxl` 3.1.5)
- `Workbook(write_only=False, iso_dates=False)` (`openpyxl/workbook/workbook.py:59`); `wb.active -> Worksheet`; `ws.title = ...`; `ws.cell(row, column, value=None) -> Cell` (1-based, `openpyxl/worksheet/worksheet.py:220`); `cell.font = Font(bold=True)` (`openpyxl/styles/fonts.py:69-`: `Font(name=None, size=None, bold=None, italic=None, color=None, ...)`); `wb.save(path)` — `agent/tools.py:198-220`

### 6.12 PyYAML (`yaml` 6.0.3)
- `yaml.safe_load(stream) -> obj` (`yaml/__init__.py:117`) — parse YAML text (str or file) into dict/list/str/...; **safe** = no arbitrary Python object construction. Returns `None` for empty input, hence `or {}` — `agent/skills.py:115, 134`; `tests/test_skills.py:51`
- `yaml.YAMLError` (`yaml/error.py:45`) — base class for parse errors — `agent/skills.py:118, 135`

### 6.13 Stytch (`stytch` 15.3.0) — only what this repo touches
- `B2BClient(project_id: str, secret: str, environment: str | None = None, suppress_warnings: bool = False, ...)` (`stytch/b2b/client.py:44-54`) — one per process (it caches JWKS) — `backend/auth.py:106`; `tests/proof_auth_live.py:44-49`
- `await client.sessions.authenticate_jwt_async(session_jwt: str, max_token_age_seconds: int | None = None, session_custom_claims=None, authorization_check: AuthorizationCheck | None = None) -> AuthenticateJWTLocalResponse` (`stytch/b2b/api/sessions.py:858-864`) — verifies the JWT locally against cached keys (no network), falls back to the network if local fails; result has `.member_session` with `.member_id`, `.organization_id`, `.roles` — `backend/auth.py:176-182`
- `await client.sessions.authenticate_async(session_token: str | None = None, session_duration_minutes=None, session_jwt=None, session_custom_claims=None, authorization_check: AuthorizationCheck | None = None) -> AuthenticateResponse` (`:165-172`) — network call; a revoked session fails immediately; with `authorization_check` Stytch also enforces RBAC and returns 403 — `backend/auth.py:215-222`
- `AuthorizationCheck(organization_id=, resource_id=, action=)` pydantic model (`stytch/b2b/models/sessions.py:42`) — `backend/auth.py:210, 217-221`
- `StytchError` (`stytch/core/response_base.py:86`) with `.details.status_code`; `StytchErrorDetails.from_unknown(status)` builds one for tests (`:56, 69`) — `backend/auth.py:211, 223-224`; `tests/test_admin_gate.py:171`

### 6.14 pytest (`pytest` 9.1.1, `pytest-asyncio` 1.4.0)
- **Discovery**: pytest collects files matching `python_files = ["test_*.py"]` under `testpaths = ["tests"]` and runs every top-level `def test_*()` in them (`pyproject.toml:100-104`). `proof_*.py` are deliberately excluded. `pythonpath = ["."]` (`:105`) makes `import backend` work.
- **A test** is just a function whose `assert`s must hold; no return value — `tests/test_health.py:6-10`, `tests/test_run_id.py:29-32`. Module-level code in a collected file runs at import, so `tests/test_envelope.py` (no `test_` function) is effectively an import-time check.
- **Markers**: `@pytest.mark.<name>` tags a test; `markers = [...]` (`pyproject.toml:108-112`) declares `temporal`, `gemini`, `stack`; `--strict-markers` (`:107`) errors on undeclared ones. Run a subset with `-m temporal` or exclude with `-m "not stack"`. (Declared; no test file applies them yet.)
- **`-k EXPR`** selects by test name substring (`pytest -k quota`); **`-q`** quiet output; **`-ra`** (in `addopts`, `:107`) prints a summary of skips/failures at the end; **`-x`** stop at first failure.
- **Skip**: `pytest.skip(reason: str = "", *, allow_module_level: bool = False)` — inside a test it marks it skipped; with `allow_module_level=True` at module top it skips the whole file — `tests/test_finished_replay.py:21-24` (only imports pytest when running under it: `"pytest" in sys.modules`).
- **Fixtures**: `@pytest.fixture` functions injected by parameter name. This repo does not use them; it uses the hand-rolled `Harness()` object + `reset_state()` (`tests/auth_harness.py:74-124`) and `check()/finish()` accumulate-then-assert (`:163-176`) so one run reports every failing check.
- **pytest-asyncio**: `asyncio_mode = "auto"` (`pyproject.toml:106`) runs any `async def test_*` on an event loop automatically.
- Run: `.venv\Scripts\python.exe -m pytest` (all), `-m pytest tests\test_run_id.py` (one file), `-m pytest tests\test_quota.py -q -k 429`.

### 6.15 `fastapi.testclient.TestClient` (really `starlette.testclient.TestClient`, an `httpx.Client` subclass)
- `TestClient(app, base_url="http://testserver", raise_server_exceptions=True, root_path="", backend="asyncio", backend_options=None, cookies=None, headers=None, follow_redirects=True, client=("testclient", 50000))` (`starlette/testclient.py:377-`). Sends requests *in-process* to the ASGI app on a background portal thread — no server, no network.
- `.get(path)`, `.post(path, json={...})`, `.patch(path, json=...)`, `.delete(path)` -> `httpx.Response` with `.status_code`, `.json()`, `.text`, `.headers["retry-after"]` — `tests/test_health.py:8-10`, `tests/auth_harness.py:139-141`, `tests/test_quota.py:47`
- **`TestClient(app)` vs `with TestClient(app) as c:`** — plain construction does NOT run the app's lifespan, so `@app.on_event("startup")` handlers never fire; entering it as a context manager runs the lifespan: `__enter__` starts the `lifespan` task and awaits `wait_startup` (`starlette/testclient.py:679-705`), `__exit__` runs shutdown. This repo uses the plain form everywhere, so `_on_startup` (`backend/main.py:923`) — which would try to reach Temporal — is skipped in tests on purpose (`tests/auth_harness.py:124`, `tests/test_health.py:7`).
- `raise_server_exceptions=True` (default) re-raises unhandled handler exceptions in the test instead of returning a 500, which makes failures loud.

### 6.16 httpx (`httpx` 0.28.1)
- `httpx.Client(*, base_url=..., timeout=..., headers=..., ...)` (`httpx/_client.py:594`, params via `BaseClient.__init__`) — a sync HTTP client with connection pooling; `cl.get("/runs", headers={...})` etc. — `tests/proof_auth_live.py:162`
- `httpx.stream(method, url, *, params=None, json=None, headers=None, timeout=..., follow_redirects=False, ...)` (`httpx/_api.py:124-141`) — context manager yielding a `Response` you can iterate line by line (SSE) — `tests/proof_auth_live.py:184-188`
- `httpx.Timeout(timeout, read=timeout)` (`httpx/_config.py:72`) — per-phase timeouts — `:188`
- Also the engine under `TestClient`; it is installed because the dev extra lists it (`pyproject.toml` dev deps).

### 6.17 Also imported by the tests (not app dependencies)
- `jwt` (PyJWT) `jwt.encode(claims, key, algorithm="RS256", headers={"kid": ...})`, `jwt.PyJWK`, `jwt.algorithms.RSAAlgorithm.to_jwk` — forge test tokens — `tests/test_forged_jwt.py:84, 93-94`
- `cryptography.hazmat.primitives.asymmetric.rsa.generate_private_key(public_exponent=65537, key_size=2048)` and `serialization` — `tests/test_forged_jwt.py:49-53`
- `starlette.requests.Request(scope)` — build a fake request from an ASGI scope dict (`{"type": "http", "method": "GET", "path": "/", "headers": [(b"name", b"value"), ...]}`) — `tests/test_forged_jwt.py:106-113`

---

## 7. The new ones for the PostgreSQL work: psycopg 3 and psycopg_pool

**Not installed in `.venv`** (checked: no `psycopg*` under `site-packages`). Everything in this section is from the official docs at https://www.psycopg.org/psycopg3/docs/ (fetched 2026-10-03): `basic/usage.html`, `advanced/async.html`, `advanced/pool.html`, `api/connections.html`, `api/cursors.html`, `api/rows.html`. Install: `pip install "psycopg[binary]" psycopg_pool`.

### 7.1 Mental model
- `psycopg` = the driver (talks to Postgres). `psycopg_pool` = a separate package that keeps N open connections and lends them out.
- Everything has a sync and an `Async*` twin. **Use the async twins inside FastAPI/Temporal code** (§4.4): `AsyncConnection`, `AsyncCursor`, `AsyncConnectionPool`.
- A query is `execute(sql, params)`; results come from a **cursor** with `fetchone()` / `fetchall()` / `async for`.

### 7.2 `AsyncConnection.connect(...)` — one connection
```python
import psycopg
async with await psycopg.AsyncConnection.connect("dbname=test user=postgres") as aconn:
    async with aconn.cursor() as acur:
        await acur.execute("INSERT INTO test (num, data) VALUES (%s, %s)", (100, "abc'def"))
        await acur.execute("SELECT * FROM test")
        await acur.fetchone()
        async for record in acur:
            print(record)
```
(docs example, `advanced/async.html`). Note the odd `async with await ...connect(...)`: `connect` is a coroutine (so `await`), and the connection is an async context manager (so `async with`); leaving the block commits on success / rolls back on exception, then closes.

Signature (`api/connections.html`):
```
async classmethod AsyncConnection.connect(conninfo: str = '', *, autocommit: bool = False,
    prepare_threshold: int | None = 5, context=None, row_factory=None, cursor_factory=None,
    **kwargs) -> Self
```
- `conninfo` is a libpq string `"host=localhost port=5432 dbname=deepagent user=app password=..."` or a URL `"postgresql://app:pw@localhost:5432/deepagent"`. Read it from `os.environ["DATABASE_URL"]` the same way `TEMPORAL_ADDRESS` is read (`backend/main.py:391`).
- `autocommit=False` (default): every statement runs in a transaction until `await conn.commit()`. Set `autocommit=True` for simple one-statement writes if you don't want to manage transactions.

### 7.3 `conn.execute(...)`, `conn.cursor()`, `commit()`, `rollback()`
```
async AsyncConnection.execute(query, params: Sequence | Mapping | None = None, *, prepare=None, binary=False) -> AsyncCursor
AsyncConnection.cursor(*, binary=False, row_factory=None) -> AsyncCursor      # NOT awaited; use `async with conn.cursor() as cur`
async commit() -> None;  async rollback() -> None;  async close() -> None
transaction(savepoint_name=None, force_rollback=False)                         # `async with conn.transaction():` block = one transaction
```
"`Connection.execute()` is equivalent to creating a cursor, calling its `execute()`, and returning it" — so for one query you can skip the cursor:
```python
cur = await conn.execute("SELECT title FROM threads WHERE thread_id = %s", (thread_id,))
row = await cur.fetchone()          # tuple or None
```

### 7.4 Cursor fetch methods (`api/cursors.html`)
```
async AsyncCursor.execute(query, params=None, *, prepare=None, binary=None) -> Self   # returns the cursor -> chainable
async executemany(query, params_seq: Iterable[Params], *, returning=False) -> None   # same statement, many param tuples
async fetchone() -> Row | None
async fetchall() -> list[Row]
async fetchmany(size: int = 0) -> list[Row]
cursor.rowcount -> int          # rows affected / returned (attribute, not awaited)
cursor.description              # column metadata
async for row in cursor: ...    # iterate results lazily
```
Because `execute` returns the cursor, this works: `rows = await (await conn.execute("SELECT ...")).fetchall()`. Clearer as two lines.

### 7.5 `%s` placeholders — never format SQL yourself
```python
await cur.execute("INSERT INTO test (num, data) VALUES (%s, %s)", (100, "abc'def"))   # docs example
```
- `%s` is the *only* placeholder (it is not Python `%` formatting; it is the same token for every type — ints, strs, datetimes, lists, dicts-as-jsonb). psycopg sends parameters separately from the SQL text, so the `'` in `abc'def` cannot break the query: that is the SQL-injection defence. Docs: "Pass data to fill a query placeholders and let Psycopg perform the correct conversion (no SQL injections!)".
- Parameters are a **tuple** (or list). One param is still a tuple: `(thread_id,)` — the trailing comma matters (§1.15).
- Named form also exists: `"... WHERE id = %(id)s"` with a dict `{"id": x}`.
- **Do not** write `f"... WHERE id = '{thread_id}'"` or `"..." % x` — that is exactly the injection hole `%s` exists to close. A literal `%` in SQL (e.g. `LIKE 'a%'`) must be doubled `%%` when params are passed.
- Python -> Postgres: `str`->`text`, `int`->`integer/bigint`, `bool`->`boolean`, `datetime` (aware)->`timestamptz`, `None`->`NULL`, `dict`/`list` -> `jsonb` via `psycopg.types.json.Jsonb(obj)` wrapper (`Jsonb(row["files"])` for the `skills.files jsonb` column, `backend/store.py:45`).

### 7.6 `row_factory=dict_row` — rows as dicts instead of tuples (`api/rows.html`)
Default rows are tuples (`tuple_row`); index by position. With `dict_row` you get `{"column": value}`, which matches how `backend/store.py` already treats rows (`row.get("tier")`).
```python
from psycopg.rows import dict_row
cur = conn.cursor(row_factory=dict_row)
cur.execute("SELECT 10 AS foo, 'hello' AS bar").fetchone()   # -> {'foo': 10, 'bar': 'hello'}   (docs example, sync form)
```
- Set per cursor (`conn.cursor(row_factory=dict_row)`) or per connection (`AsyncConnection.connect(..., row_factory=dict_row)`) or per pool (`AsyncConnectionPool(..., kwargs={"row_factory": dict_row})`).
- Others: `namedtuple_row` (attribute access, like the `Identity` NamedTuple §2.8), `class_row(SomeDataclass)` (rows straight into a dataclass such as `AgentProgress`-style records).

### 7.7 `AsyncConnectionPool` from `psycopg_pool` (`advanced/pool.html`)
Opening a connection is slow; a pool opens `min_size` of them up front and hands them out.
```python
from psycopg_pool import AsyncConnectionPool

pool = AsyncConnectionPool(conninfo, min_size=1, max_size=10, open=False, kwargs={"row_factory": dict_row})
await pool.open()                 # at startup (the docs: "you should call await pool.open() or async with ... as pool explicitly";
                                  #  opening in the constructor is deprecated for the async pool)
await pool.wait()                 # optional: block until min_size connections are ready (fail fast if DB is down)

async with pool.connection() as conn:          # borrow; auto-returned at block end; commit/rollback like a connection block
    await conn.execute("SELECT something FROM somewhere ...")
    async with conn.cursor() as cur:
        await cur.execute("SELECT something else...")

await pool.close()                # at shutdown
```
- Constructor args: `conninfo`, `min_size`, `max_size`, `open`, `kwargs` (passed to every `connect`), `connection_class`, `configure`, `check`, `reset`, `close_returns`, plus timeouts (`timeout`, `max_waiting`, `max_lifetime`, `max_idle`).
- Where it goes in this repo: a module-level `_pool: AsyncConnectionPool | None = None` + `async def get_pool()` lazy singleton, exactly like `get_temporal_client()` (`backend/main.py:72, 388-393`); `open()` in the startup hook (`backend/main.py:923-925`, or a `lifespan`), `close()` on shutdown. The store seam functions (`backend/store.py`) become `async def` and are `await`ed by the routes.
- The pool is also an async context manager: `async with AsyncConnectionPool(...) as pool:` opens and closes it — handy in scripts/tests.

### 7.8 `INSERT ... ON CONFLICT` (upsert)
Postgres SQL, not psycopg, but it replaces the "check if exists, then insert or update" code at `backend/store.py:285-302, 530-564`:
```sql
INSERT INTO threads (thread_id, title, created_at, updated_at, deleted_at, user_id, org_id)
VALUES (%s, %s, %s, %s, NULL, %s, %s)
ON CONFLICT (thread_id) DO NOTHING;                         -- ensure_thread: create only if absent

INSERT INTO skills (skill_id, name, tier, enabled, ...)
VALUES (%s, %s, 'built-in', %s, ...)
ON CONFLICT (skill_id) DO UPDATE SET enabled = EXCLUDED.enabled, updated_at = EXCLUDED.updated_at;   -- set_skill_enabled override row

INSERT INTO events (run_id, event_offset, ts, type, payload, user_id, org_id)
VALUES (%s, %s, %s, %s, %s, %s, %s)
ON CONFLICT (run_id, event_offset) DO NOTHING;              -- _save_event offset-dedup, using the PK from backend/store.py:25-30
```
- The conflict target must be a `PRIMARY KEY` or `UNIQUE` constraint (the schema at `backend/store.py:7-50` has them). `EXCLUDED.col` = the value you tried to insert. `DO NOTHING` makes the insert idempotent, which is what the JSONL dedup (`backend/main.py:107-108`) does today.
- Remember `event_offset` is the column name because `offset` is reserved in SQL (`backend/store.py:26-29`).

### 7.9 Windows: `WindowsSelectorEventLoopPolicy` and `loop.add_reader` (from §4.13)
psycopg's async mode waits on the libpq socket with `loop.add_reader`/`add_writer`; the default Windows `ProactorEventLoop` does not implement them. Docs: "Psycopg is not compatible with the default ProactorEventLoop ... use a different loop, for instance the SelectorEventLoop." Fix before any loop exists:
```python
import asyncio, sys
if sys.platform == "win32":
    asyncio.set_event_loop_policy(asyncio.WindowsSelectorEventLoopPolicy())
```
Put it at the top of `backend/main.py` (before uvicorn builds its loop; with `python -m uvicorn ...` also pass `--loop asyncio`) and at the top of `temporal/worker.py` before `asyncio.run(main())` (`:47`). Verified in this venv: `type(asyncio.get_event_loop_policy()).__name__ == "WindowsProactorEventLoopPolicy"` by default, and both policy classes exist in `asyncio.windows_events`.

### 7.10 Common errors you will hit
- `psycopg.OperationalError: connection failed` — DB not up / wrong `conninfo`. Catch at startup like `backend/main.py:899-902` does for Temporal.
- `psycopg.errors.UniqueViolation` — insert hit a UNIQUE/PK without `ON CONFLICT`. It is the DB-level version of `install_skill` returning `None` on duplicates (`backend/store.py:500-507`).
- `psycopg.ProgrammingError: the query has N placeholders but M parameters were passed` — count your `%s`.
- `TypeError: ... Jsonb` / `cannot adapt type 'dict'` — wrap dicts in `psycopg.types.json.Jsonb(...)` for `jsonb` columns.
- `NotImplementedError` from `add_reader` — you forgot §7.9 on Windows.
- `RuntimeError: ... attached to a different loop` — you created the pool under one event loop and used it under another (e.g. built it at import time, used it inside uvicorn). Create/open it inside the startup hook.
