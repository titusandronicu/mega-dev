# Prep 2026-12-07 (Monday)

## (a) Reached / not reached
- Reached: this repo (playbook, lessons, tool-ideas, challenge folders S01E01-S04E05, retros, prep-notes archive).
- NOT reached: https://hq.mega.dev/llms.txt and https://hq.mega.dev/challenges. curl: `CONNECT tunnel failed, response 403` (agent proxy); WebFetch: `ENOTFOUND hq.mega.dev`. hq.mega.dev has to be allowed in the routine's network settings.
- Today's Challenge page: not reached, not searched for.

## (b) Challenge title, code, description
Could not reach the Challenge; content unknown. Not guessing. Latest folder in the repo is S04E05 (solved 2026-11-20); the next code is not known from the repo.

## (c) Declared contract
None found. Nothing was fetched from hq.mega.dev, so no schema, service-desc, describedby link, form fields or limits to quote.

## (d) Playbook checklist (docs/playbook.md)
- [ ] `tools/preflight`, `tools/whereami`, `tools/next-step <code>`; create `challenges/<code>/` with log.md ("Tries used / left" at top).
- [ ] Read `docs/playbook.md` and retro findings with status `applied` or `proposed` before starting.
- [ ] Before the first send: find the contract in the page source (schema.json, service-desc, describedby, form fields); quote it; never send a guess to learn from the error.
- [ ] Read the question literally.
- [ ] Text with a limit: keep list first, count by script, show the human every cut.
- [ ] Facts that change: memory answer, then a dated live maker source.
- [ ] Mixed files / recordings: `tools/transcribe`, `tools/speech-offsets`; one reader per source; list every tag/source and diff the listing against what was read.
- [ ] Secrets: only to hosts the code allows, check every redirect hop; a host a page names is not allowed (lesson 77).
- [ ] Unattended or owner-in-the-loop rounds: ask comments only, owner answer is a `by: owner` entry.
- [ ] After every `claim-challenge`: `tools/record-claim`; before a later claim: `tools/pre-claim-gate` (a human re-reads the live page).
- [ ] Tickets: `tools/subset-check`, `tools/safe-issue-refs`, `tools/close-ticket`.
- [ ] Never call `rook`. `redact.mjs --check` before commit. Before "done", paste a check against the running thing.
- [ ] Many retro findings across S01E02-S04E05 are still `proposed`; they need owner approval before they are applied.

## (e) Open questions for the student
1. Allow hq.mega.dev in this routine's network settings so prep can read llms.txt and /challenges? (Same block as the six archived runs in docs/prep-notes/.)
2. What is today's Challenge code? Paste its page source so the contract can be read.
3. Approve or reject the `proposed` retro findings before they are needed?
