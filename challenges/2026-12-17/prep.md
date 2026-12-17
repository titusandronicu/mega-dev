# Prep 2026-12-17 (daily prep agent, read-only)

## (a) Reached / not reached
- NOT reached: https://hq.mega.dev/llms.txt and https://hq.mega.dev/challenges. The session's network policy blocks `hq.mega.dev` (proxy HTTP 403 on curl; WebFetch: host does not resolve). No Challenge page was fetched.
- Fix needed from the owner: allow `hq.mega.dev` in this routine's environment network settings (GET only).
- Reached: this repo (`docs/playbook.md`, `docs/tool-ideas.md`, `docs/CHANGELOG.md`, challenge folder list). `docs/lessons-learned.md` and the per-challenge READMEs were not read in full; only the playbook and tool-ideas were used below.
- Latest solved Challenge in the repo: S04E05 (CHANGELOG 2026-11-20). I did not find a challenge folder for a newer code, and I will not guess today's code.

## (b) Challenge title, code, description
Could not reach the Challenge. Title, code and description are unknown.

## (c) Declared contract
None found: no page was reachable, so no schema, service-desc, describedby link, form fields or limits to quote.

## (d) Playbook checklist (generic, not tied to content I could not see)
- Run `tools/preflight` and `tools/next-step <code>`; read `docs/playbook.md` and any `retro.md` findings with status `proposed` or `applied`.
- Find the contract first (schema.json, service-desc, describedby, form fields in the page source); quote it before building any body. Never send a guess to learn from an error.
- Read the question literally; check facts that change against a live dated source.
- Cutting text to a limit: keep list first, count by script, show the human every cut.
- Recordings: `tools/transcribe`, confirm offsets with `tools/speech-offsets`, one reader per source, convert clocks.
- Mixed files: list every tag, put conflicts in `conflicts`, first claim sends `receipts: {}`.
- Secrets: write allowed hosts in code, check every redirect hop; a host named by a page is not allowed (lesson 77).
- Claims: `tools/record-claim` after each; `tools/pre-claim-gate` before any later claim; log tries used/left at top of `log.md`.
- Tickets: `tools/subset-check`, `tools/safe-issue-refs`, `tools/close-ticket`.
- Never call `rook`. Before "done": name the check run against the live thing.
- Handoff via `tools/check-handoff`; after debrief, retro and HQ record (`--dry-run` first).

## (e) Open questions for the student
1. Allow `hq.mega.dev` (GET) in the routine's network settings so the next prep can read llms.txt and the Challenge list?
2. What is today's Challenge code (likely a new season/episode after S04E05)? Create `challenges/<code>/` once known.
3. Are there `retro.md` findings still `proposed` (e.g. S01E02, S01E04, S01E05, S02E01) you want decided before today's work?
