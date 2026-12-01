# Prep 2026-12-01 (read-only routine)

## (a) Reached / not reached
- Not reached: `https://hq.mega.dev/llms.txt` and `https://hq.mega.dev/challenges`. curl: proxy CONNECT 403. WebFetch: DNS failure (host not in the session's allowed network domains). Today's Challenge page was not found.
- Reached: this repo (playbook, lessons-learned, tool-ideas, `challenges/*/README.md` list, `docs/prep-notes/README.md`). `tools/preflight` reported all checked tools present.
- Same failure as the six archived runs in `docs/prep-notes/`. To fix: allow `hq.mega.dev` in the routine's network settings.

## (b) Challenge title, code, description
Could not reach the Challenge; its content is unknown and not guessed. Latest folder in the repo is S04E05 (solved 2026-11-20).

## (c) Declared contract
None found, nothing was fetched. (Earlier contract seen in repo: S01E01 schema at `/challenges/where-the-story-begins/api/schema.json`; unrelated to today.)

## (d) Playbook checklist (docs/playbook.md, CLAUDE.md) for the new Challenge
1. Run `tools/preflight`; read `context/foundation/agent-background.md`; then `tools/next-step <code>`.
2. Find the contract first (page HTML links: schema.json, service-desc, describedby, form fields) and quote it before building a body. A "unavailable" file on screen may have a real link in source.
3. Never send a guess to learn from an error; read the question literally.
4. Cutting text to a limit: keep list first, count with a script, show the human every cut.
5. Facts that change: say the memory answer, then check a live maker page; cite URL and date.
6. Recordings: `tools/transcribe`, confirm with `tools/speech-offsets`, one source-reader per recording.
7. Log every step in `challenges/<code>/log.md` with "Tries used / left" at top; tokens redacted; update `docs/` in the same commit.
8. Secrets only to allowed hosts; new host needs owner's yes (lesson 77).
9. After any `claim-challenge`: `tools/record-claim`; before a repeat claim: `tools/pre-claim-gate`.
10. Handoff via `tools/check-handoff`; after debrief, retro + `tools/retro-check`, then HQ `solve-notes.mjs --dry-run`.
11. Before saying done: run a check against the live thing and paste output.
(Only the head of the playbook and lessons were skimmed by this routine; read the full files, incl. `docs/lessons-learned.md`, before sending anything.)

## (e) Open questions for the student
- Can `hq.mega.dev` be added to the routine's allowed domains so prep can read public pages?
- Which code is today's Challenge (S05E01?) and what is its title?
- Is there a signed-in browser available today for re-reading the live page (playbook: refusal step 4)?
- Should these unmerged prep branches keep being archived into `docs/prep-notes/`?
