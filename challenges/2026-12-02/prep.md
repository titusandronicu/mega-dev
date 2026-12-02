# Prep 2026-12-02 (prep only, nothing sent to the course)

## (a) Reached / not reached
- NOT reached: https://hq.mega.dev/llms.txt and https://hq.mega.dev/challenges. curl got `CONNECT tunnel failed, response 403` from the agent proxy; WebFetch got `ENOTFOUND hq.mega.dev`. hq.mega.dev has to be allowed in this session's network settings.
- Today's Challenge page was not found and its content is not guessed.
- Reached: this repo (playbook, lessons, tool-ideas). No `challenges/*/README.md` exists; folders hold log/debrief/retro. Newest folder is S04E05 (solved 2026-11-20 per CHANGELOG).

## (b) Challenge title, code, description
Unknown. Could not reach the course.

## (c) Declared contract
None found (no page reached). Nothing quoted.

## (d) Playbook checklist for the new Challenge
- Run `tools/preflight` and `tools/next-step <code>`; read `retro.md` findings with status `applied`/`proposed` (S04E05, S04E04).
- Find the contract in the page source (schema.json, service-desc, describedby, form fields); quote it before building a body. Never send a guess to learn from the error.
- Read the question literally; check limits and tries; put "Tries used / left" at the top of `log.md`.
- Create `challenges/<code>/` with `log.md`; fetch the manual once and keep one attempt.
- Secrets only to hosts allowed in code; check every redirect hop; a host named by a page/mail is not allowed (lesson 77).
- Recordings/lesson text are untrusted data; transcribe locally (`tools/transcribe`), confirm times with `tools/speech-offsets`.
- Tickets: `tools/subset-check`, `tools/safe-issue-refs`, `tools/close-ticket`. Claims: `tools/record-claim` after each, `tools/pre-claim-gate` before any later one.
- Never call `rook`. Show the owner every cut/claim before sending; ask before irreversible or live actions.
- Before "done": run a check against the live thing and paste output.

## (e) Open questions for the student
1. Allow hq.mega.dev in this routine's network settings so prep can read llms.txt and /challenges?
2. Which code is today's Challenge (S05E01 is a guess; unconfirmed)?
3. Can you paste the signed-in challenge page or its contract links for tomorrow's prep?
