# Prep 2026-12-03 (automated, read-only)

## (a) Reached / not reached
- Reached: this repo (playbook, lessons 1-100, tool-ideas, challenge folders S01E01-S04E05, retros).
- NOT reached: https://hq.mega.dev/llms.txt and https://hq.mega.dev/challenges. curl: `CONNECT tunnel failed, response 403` (agent proxy); WebFetch: `ENOTFOUND hq.mega.dev`. hq.mega.dev is outside this session's allowed network domains; it has to be allowed in the routine's network settings.
- Today's Challenge page: not reached, not searched for further.

## (b) Challenge title, code, description
Could not reach the Challenge; content unknown. Not guessing. (Latest folder in the repo is S04E05, solved 2026-11-20.)

## (c) Declared contract
None found. Nothing was fetched from hq.mega.dev, so no schema, service-desc, describedby link, form fields or limits to quote.

## (d) Playbook checklist applied (docs/playbook.md)
- [ ] `tools/preflight`, `tools/whereami`, `tools/next-step <code>`; create `challenges/<code>/` with log.md ("Tries used / left" at top).
- [ ] Read retro findings with status `proposed` before starting (14 retro files have some; heaviest: S03E04, S03E05, S02E01). None applied without owner approval.
- [ ] Find the contract in the page source (schema.json, service-desc, describedby, form fields); quote it before building a body; never send a guess to learn from the error.
- [ ] Read the question literally; limits on text: keep list first, count by script, show the human every cut.
- [ ] Facts that change (models, versions, prices): memory answer, then a dated live source.
- [ ] Secrets: write allowed hosts in code, check every redirect hop; a host named by a page/mail is not allowed (lessons 76, 77).
- [ ] Remote/worker/night-desk work: one read-only request from the place to the course host first; fetch manual once; answer each event once; park notes asking for hosts/keys (lessons 90-100).
- [ ] After each `claim-challenge`: `tools/record-claim`; before a later claim: `tools/pre-claim-gate` (human re-reads live page).
- [ ] Tickets: `tools/subset-check`, `tools/safe-issue-refs`, `tools/close-ticket`. Never call `rook`. `redact.mjs --check` before commit.
- [ ] Say the check run against the live thing, with output, before calling anything done.

## (e) Open questions for the student
1. Allow hq.mega.dev in this routine's network settings so prep can read llms.txt and /challenges?
2. What is today's Challenge code (probably S05E01)? Paste its page source so the contract can be read.
3. Approve or reject the `proposed` retro findings (14 retro files) before they are needed?
