# Prep 2026-12-04 (read-only routine)

## (a) What I could reach and what I could not
- Repo files: read `docs/playbook.md`, `docs/tool-ideas.md`, `docs/lessons-learned.md` (head), `docs/prep-notes/README.md`, retro status lines. Only `challenges/S01E01/README.md` exists as a README.
- `https://hq.mega.dev/llms.txt` and `https://hq.mega.dev/challenges`: NOT reached. curl: `CONNECT tunnel failed, response 403`. WebFetch: `getaddrinfo ENOTFOUND hq.mega.dev` (host not in the session's allowed network domains).
- Today's Challenge page: not found, not reachable. Not signed in.

## (b) Challenge title, code, description
Could not reach the Challenge. I do not know its content. The last one in the repo is S04E05 (solved 2026-11-20); today's code is unknown.

## (c) Declared contract
None found. No URL read, nothing to quote.

## (d) Playbook checklist applied (generic, no Challenge content)
- [ ] Run `tools/preflight` and `tools/whereami`; create `challenges/<code>/` with `log.md` ("Tries used / left" at top); run `tools/next-step <code>`.
- [ ] Contract first: save the signed-in page, run `find-contract.mjs`; quote schema/service-desc/describedby before building a body. Never send a guess to learn from the error.
- [ ] Read the question literally; read `skill read` before sending any body.
- [ ] Text limits: keep list, count by script, show the human each cut.
- [ ] Facts that change: memory answer, then a dated live source.
- [ ] Secrets: list hosts each may reach in code, check every redirect hop; a host a page names is not allowed (lesson 77).
- [ ] Recordings: `tools/transcribe`, confirm with `tools/speech-offsets`.
- [ ] After each `claim-challenge`: `tools/record-claim`; before a later claim: `tools/pre-claim-gate`.
- [ ] Tickets: `tools/subset-check`, `tools/safe-issue-refs`, `tools/close-ticket`.
- [ ] Never call `rook`. `redact.mjs --check` before commit. Name the check run on the live thing before saying done.
- [ ] Retro findings with status `proposed` still waiting for owner approval (count of lines): S01E02 1, S01E04 1, S01E05 2, S02E01 12, S02E02 4, S02E04 2, S02E05 5, S03E01 2, S03E02 7, S03E04 13, S03E05 9, S04E02 3, S04E03 1, S04E05 1 (59 total). Read the ones relevant to today's kind of task.

## (e) Open questions for the student
1. Allow `hq.mega.dev` in this routine's network settings? It has failed every day since 2026-10-27 (see `docs/prep-notes/README.md`).
2. What is today's Challenge code and title? Paste the page source so the contract can be read.
3. Approve, reject or archive the 59 `proposed` retro findings, so they stop piling up?
