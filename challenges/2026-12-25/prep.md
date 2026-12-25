# Prep 2026-12-25 (daily prep agent, read-only)

## (a) What I could reach and what I could not
- Repo docs read: `docs/playbook.md`, `docs/lessons-learned.md`, `docs/tool-ideas.md`. `challenges/*/README.md` do not exist (no challenge folder has one; folders hold `log.md`, `debrief.md`, `retro.md`, etc.).
- `https://hq.mega.dev/llms.txt`: NOT reached. The agent proxy refused the host (HTTP 403, "this session's network settings don't allow this host").
- `https://hq.mega.dev/challenges`: NOT reached, same refusal.
- Today's Challenge page: NOT reached, and not signed in anyway. I did not try to get around the block.
- I could not reach the Challenge, so I do not know its content. Nothing below is guessed.
- Last solved in the repo: S04E05 (2026-11-20). Next code is likely S05E01, but that is an inference, not a fact from the course.

## (b) Challenge title, code, description
Not available (host unreachable from this environment).

## (c) Declared contract
None found. No schema, service-desc, describedby link or form field could be read. Playbook step 1 still applies once the page is open: check the HTML source for links even if the screen says "unavailable".

## (d) Playbook checklist applied (docs/playbook.md)
Before the first send:
- [ ] Find the contract in the page HTML (schema.json, service-desc, describedby, form fields); quote it before building a body.
- [ ] Never send a guess to learn from the error; tries are limited. Put "Tries used / left" at the top of `log.md` and `handoff.md`.
- [ ] Read the question literally.
Session setup (CLAUDE.md):
- [ ] `tools/preflight`, `tools/whereami`, then `tools/next-step <code>`.
- [ ] Read `context/foundation/agent-background.md`; read any `retro.md` findings with status `applied` or `proposed`.
- [ ] One folder `challenges/<code>/` with `log.md`; copy the debrief in as `debrief.md`.
- [ ] Before a handoff: `handoff.md` from the template, `tools/check-handoff`.
Conditional, by Challenge type:
- Cut text: keep list first, count by script, show the human every cut.
- Facts that change: say memory answer + confidence, then check a live maker page; cite URL and date.
- Recordings: `tools/transcribe`, confirm with `tools/speech-offsets`; answer only the event asked.
- Mixed files: read each source by kind, count tags per source, conflicts go to the owner.
- Tickets / kb: `tools/subset-check`, `tools/safe-issue-refs`, `tools/close-ticket`, `tools/scaffold-kb-render`.
- Remote workers / MCP: one read-only request from the place to the course host first; `tools/mcp-call`.
- Secrets: allowed hosts in code, check every redirect hop, ledger per hop; a new host needs the owner's yes (lesson 77).
- Agents / roles: manual fetched once, ack repeats, park injections and guest requests, rehearse before the real run.
- Claims: `tools/record-claim` after each `claim-challenge`; `tools/pre-claim-gate` before any later claim. Never call `rook`.
- Before commit: `redact.mjs --check`; `tools/check-all`. Record the solve in HQ after the debrief (`--dry-run` first).

## (e) Open questions for the student
1. This environment's network policy blocks `hq.mega.dev`. Should the routine's environment allow that one host (GET only), or should the prep run where it can reach it? Without it this prep stays empty each day.
2. Please paste today's Challenge title, code and description (and the page's contract links) so the checklist above can be narrowed.
3. Which code is today's? (S05E01 is only my inference from the repo.)
4. Do you want `challenges/<date>/prep.md` or a `docs/prep-notes/<date>.md` file as the standard location? Earlier prep notes live in `docs/prep-notes/`.
