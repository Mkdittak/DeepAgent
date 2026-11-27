# Learning notes

Personal study material for the DeepAgent codebase. This folder is listed in
`.gitignore` and is never committed.

## How to use

Read the cheat sheets once, then keep them open while reading code. Each
`learning_<file>.md` is written the moment that file is created or heavily
changed, and explains the concept, the design choice, the libraries, the
functions and their arguments, and ends with mastery questions. Answers sit
under a heading at the bottom of each file.

## Cheat sheets

- `learning_cheatsheet_python.md` — every Python feature and library used in this repo, from `def` and `class` up to asyncio, FastAPI, Temporal, LangChain and psycopg.
- `learning_cheatsheet_sql.md` — every SQL statement the PostgreSQL migration will use, the full planned schema with comments, and the Python-function-to-SQL mapping.

## Questions and answers

- `random_questions.md` — answers to ad-hoc questions, one heading per question, with a glossary at the end. Add new questions there.

## Design reviews

Made with the `/design-review` skill (runs `/design-space` and `/design-council` together). Each report ends with concepts to learn and a self-test.

- [File uploads: comparison](../docs/design-review/2026-10-21-file-upload-system.md). Start here: where the two reviews agree and differ, plus the 7 questions only you can decide.
- [File uploads: design space](../docs/design-space/2026-10-21-file-upload-system.md). Every option for every decision, ranked, with when each would win.
- [File uploads: design council](../docs/design-council/2026-10-21-file-upload-system.md). The debate, the rulings, and one build plan with a file-by-file list.

## Per-file companions

Written as each file lands. Planned for the PostgreSQL slice, in this order:

| Companion | Explains |
|---|---|
| `learning_postgres_migration_overview.md` | the whole move before any code: the seam, why JSON breaks at two processes, pools, async drivers, upserts, partial indexes |
| `learning_store_types.md` | `Identity` and why it is shared |
| `learning_store_json.md` | today's store made async, with the run registry and event log folded in |
| `learning_store.md` | the facade that picks a backend from `DATABASE_URL` |
| `learning_store_pg.md` | the PostgreSQL backend: pool, SQL per function |
| `learning_schema.md` | every line of `schema.sql` |
| `learning_migrate_json_to_pg.md` | the one-off data move |
| `learning_docker-compose.md` | the compose file term by term |
| `learning_claim_legacy.md`, `learning_skills.md`, `learning_main.md` | what changed in each and why |
| `learning_test_store_contract.md` | one test over two backends |
