# Design review: file uploads for DeepAgent

**Date:** 2026-10-21 · **Inputs:** 7 axis researchers + 7 challengers ([design space](../design-space/2026-10-21-file-upload-system.md)), 4 council members + 4 rebuttals ([design council](../design-council/2026-10-21-file-upload-system.md)), one judge each.

**Summary:** The two reviews reached the same design independently on every load-bearing decision. They differ on four details: the shape of the upload request, how a file is linked to a chat, when hidden-text stripping ships, and what the "untrusted" flag actually triggers. For each one, the table below says which argument is stronger. The seven questions at the end are ones only you can answer.

---

## Where both reviews agree

These are now settled. Both reached them separately, from evidence.

1. **Fix three bugs that exist today, as their own release, before uploads ship.** The web-result envelope can be closed early (`agent/tools.py:114-122`), agent-written HTML is served with no Content Security Policy (`backend/main.py:449-452`), and chat markdown loads remote images. Uploads make all three worse.
2. **Bytes go on local disk now**, behind `backend/storage.py` with an interface shaped like object storage. The rest of the system already assumes one shared disk, so moving only uploads to S3 buys nothing.
3. **Extract text once, at upload time, in a killable subprocess** with a timeout, zip/page/size checks first, and per-format libraries (pypdf, python-docx, openpyxl read-only, python-pptx). Not markitdown, not Temporal, not a threadpool.
4. **Write the file first, then exactly one `ready` record.** There is no pending state to filter while bytes stream through the API.
5. **Uploads belong to the member, not the thread**, because a new chat has no thread until its first message (`main.py:770`).
6. **The agent reads extracted text seeded into its virtual filesystem** at a server-minted `/uploads/<id>/….md` path. The path must end in `.md` because deepagents sends `.pdf`/`.pptx` paths as whole binaries. The path is write-denied, and every `read_file`/`grep` result is wrapped in an untrusted envelope by `wrap_tool_call` middleware.
7. **No native PDF in v1.** A scanned PDF gets a "no text found" warning.
8. **Deferred, with triggers:** S3/presigned uploads, a Temporal extraction workflow, Alembic, the read-only `CompositeBackend` route, OCR/`view_pages`, real erasure.

The single most decisive piece of evidence in either review was a **measurement**, not an argument. In the live checkpoint database, message writes totaled 2.78 MB and file writes 0.29 MB. That ended the debate about checkpoint bloat from seeding.

---

## Where they differ

| Issue | Design space says | Design council says | Stronger argument |
|---|---|---|---|
| **Upload request shape** | Two steps: `POST /uploads` (auth, quota, filename in JSON) returns an id, then `PUT /uploads/{id}` streams the bytes | One step: raw `POST /uploads` with the filename in a percent-encoded `X-Filename` header; move to two steps only if phone testing shows problems | **Design space.** You want this to work on phones, and that is exactly where the one-step version breaks. An expired login on a phone waking from background shows up as "Failed to fetch" instead of a readable 401, because the server closes the connection mid-upload. A retry also creates a duplicate. The two-step shape fixes both, and it is identical to the presigned flow you will move to later. Cost: one extra round trip. |
| **Linking a file to a chat** | Nullable `thread_id` on the upload, plus an `attachments` table | No thread field on the upload; record `upload_ids` on the **run** that attached them | **Design council.** Its version gets the same result with one less table. "Files in this chat" can be derived from the runs. Add the attachments table when a "My files" library ships. |
| **Hidden-text stripping** (invisible Unicode, zero-width chars, bidi overrides) | A later trust layer | Part of extraction from day one | **Design council.** It is about 30 lines. Uploads also lose the accidental protection web results get from `json.dumps` escaping these characters. Hidden text is how real attacks (AgentFlayer, ASCII smuggling) worked. |
| **What the "untrusted" flag triggers** | A confirmation step before `web_search` in runs that read an upload | Mark the run `saw_untrusted` for the future memory gate (C2) only | **A product call, not an evidence call.** The space review is safer: it closes the last leak channel, sending data out through search queries. The council's choice has less friction. This is question 7 below. |

Smaller differences, where either choice is fine: size cap of 25 MB (space) vs 20 MB (council); HTML extracted with BeautifulSoup + markdownify (space) vs stdlib `html.parser` (council, no new dependency, recommended). The council also gives concrete quotas (500 MB and 200 files per member, at most 5 attachments per run), which the space review leaves to you.

**Combined recommendation:** build the council's design, with three changes from the space review: the two-step mint-then-PUT upload, and both reviews' security slice shipped first.

---

## Questions only you can decide

1. **Limits:** 20 or 25 MB per file? Are 500 MB / 200 files per member and 5 files per run right?
2. **Deletion promise:** is "delete stops future reads, but past turns keep what the agent already read" acceptable, or do you need real erasure (wiping every conversation that read the file)?
3. **First UI:** only "attach in chat", or also a "My files" list on the phone?
4. **Hosting target:** S3, R2, or Supabase. It decides how size caps are enforced once uploads go presigned (R2 has no presigned POST).
5. **Scanned PDFs:** is "No text found" fine for v1, or is reading scanned documents a launch requirement?
6. **Google:** everything the agent reads is sent to Gemini under Google's retention terms. Is that acceptable for what your users will upload?
7. **Friction vs safety:** confirm before `web_search` in runs that read an upload?

## Test before building

Two experiments, about an hour each, would remove the biggest remaining uncertainty in both reports:

- **Run the extractors on 10–20 of your own real files.** Nobody ran pypdf, python-docx, or the others on real documents.
- **Run one live task on a 50-page document** and count steps against the recursion limit of 30.
