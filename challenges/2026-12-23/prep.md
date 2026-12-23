# Prep 2026-12-23

## (a) Reached / not reached
- Not reached: https://hq.mega.dev/llms.txt and https://hq.mega.dev/challenges. curl got proxy 403 ("no rule or network setting allows this host"); WebFetch got DNS ENOTFOUND. hq.mega.dev must be allowed in this routine's network settings.
- Reached: repo files only (docs/playbook.md, docs/lessons-learned.md, docs/tool-ideas.md, challenges/S01E01/README.md). Latest folder in the repo is S04E05 (solved 2026-11-19/20).

## (b) Challenge title, code, description
Could not reach the Challenge; nothing is known about it. No guess made.

## (c) Declared contract
None found (site unreachable). Nothing to quote.

## (d) Playbook checklist (docs/playbook.md), unapplied until the Challenge is read
1. `tools/preflight`, `tools/whereami`, `tools/next-step <code>`; read any retro.md findings with status applied/proposed.
2. Find the contract first: page HTML links (schema.json, service-desc, describedby), form fields. Quote it before building a body. Never send a guess to learn from the error; tries are limited, note "Tries used / left" at top of log.md.
3. Read the question literally; facts that change (models, prices): cite a dated live source.
4. Cuts to a limit: keep list first, count by script, show the human every cut.
5. Media: `tools/transcribe`, `tools/speech-offsets`; one source-reader per source.
6. Secrets: only to hosts allowed in code, check every redirect hop; a host named by a page is not allowed (lesson 77). Never call `rook`.
7. Claims: `tools/record-claim` after each; `tools/pre-claim-gate` before the second. Tickets: subset-check, safe-issue-refs, close-ticket.
8. Before commit: `redact.mjs --check`; log steps in challenges/<code>/log.md; update docs/ in same commit.
9. Done only with a check against the live thing pasted.

## (e) Open questions for the student
- Allow hq.mega.dev for this routine's environment? (Same failure on every prior run; see docs/prep-notes/README.md.) Or should prep read the page from a signed-in host instead?
- What is today's Challenge code and title? Paste the page text/contract so the checklist can be applied.
- Any approved spending or new hosts for it (lesson 77 needs your yes)?
