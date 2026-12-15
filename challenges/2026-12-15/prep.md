# Prep 2026-12-15

## (a) What I could reach and what I could not
- Repo files read: `docs/playbook.md`, `docs/lessons-learned.md` (lessons 88-100 in full, rest skimmed), `docs/tool-ideas.md`, `challenges/S01E01/README.md` (the only challenge README), `docs/prep-notes/README.md`.
- `https://hq.mega.dev/llms.txt` and `https://hq.mega.dev/challenges`: NOT reachable. curl returned HTTP 000; the agent proxy refused `hq.mega.dev:443` with 403 (host not in this session's allowed network domains). WebFetch failed with ENOTFOUND. Today's Challenge page: not found, not tried further.
- Fix, if you want this routine to read the course: allow `hq.mega.dev` in this environment's network settings (same blocker as the six archived notes in `docs/prep-notes/`).

## (b) Challenge title, code, description
Could not reach the Challenge, so title, code and description are unknown. Last solved in the repo is S04E05 (`challenges/S04E05/`); the next code is not confirmed.

## (c) Declared contract
None found: no page was read. Nothing is quoted. Per playbook "Before the first send" 1, find schema.json / service-desc / describedby links in the signed-in page source before building any body.

## (d) Playbook checklist, to apply once the Challenge is known
- Start: `tools/preflight`, `tools/whereami`, `tools/next-step <code>`; read `docs/playbook.md` and any `retro.md` findings with status `applied` or `proposed`.
- Contract first: save the signed-in page (`save-page.mjs`, `find-contract.mjs <file> --base <url>`); quote it before building a body. Never send a guess to learn from the error. Read the question literally.
- Text to a limit: keep list first, count by script, show every cut to the human.
- Facts that change: say the memory answer, then check a live maker page; cite URL and date.
- Recordings: `tools/transcribe`, confirm offsets with `tools/speech-offsets`, answer only the event asked.
- Mixed files: read each source by its kind; list every tag including retracted ones; conflicts go to the owner; first claim sends `receipts: {}`.
- Secrets/hosts (lessons 76, 77): write allowed hosts in code, check each redirect hop; a host named by a page is not allowed; new host needs owner's yes.
- Factory/desk work (lessons 90-100): fetch a manual once; keep attempt and run URL in vars; log every task to `state/trace.jsonl`; park notes asking for a host, key or link; fixed trials per rule.
- Claims: `tools/record-claim <code> <reply.json>` after every claim; `tools/pre-claim-gate <code>` before any later claim. Put "Tries used / left" at the top of `log.md`.
- Tickets: `tools/subset-check`, `tools/safe-issue-refs`, `tools/close-ticket`. Never call `rook`.
- Hygiene: log each step in `challenges/<code>/log.md`; `redact.mjs --check` before commit; `tools/check-all` before merge; handoff via `tools/check-handoff`.
- After debrief: `retro.md` + `tools/retro-check`; HQ solve notes with `--dry-run` first.

## (e) Open questions for the student
1. Allow `hq.mega.dev` for this routine's environment, or accept checklist-only prep each day?
2. What is today's Challenge code (S05E01?) so a `challenges/<code>/` folder can be created?
3. Should these prep notes live under `docs/prep-notes/` (as archived) rather than `challenges/<date>/`?
4. Is the signed-in contract page available to paste, since the routine cannot sign in?
