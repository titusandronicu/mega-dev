# Prep for 2026-12-21 (draft, prep only)

## (a) Reached / not reached
- Reached: this repo (docs/playbook.md, docs/lessons-learned.md, docs/tool-ideas.md, challenges/*/README.md, docs/CHANGELOG.md).
- NOT reached: https://hq.mega.dev/llms.txt and https://hq.mega.dev/challenges. The session's network policy blocks hq.mega.dev (proxy HTTP 403 from curl; DNS failure from WebFetch). Today's Challenge page was not looked for further.
- The Challenge could not be reached; its content is not guessed here.

## (b) Challenge title, code, description
Unknown. Last Challenge in the repo is S04E05 (solved 2026-11-20). The new code is not known from here.

## (c) Declared contract
None found. Nothing was fetched from hq.mega.dev, so no schema, service-desc, describedby link, form field or limit is quoted.

## (d) Playbook checklist (docs/playbook.md), to apply once the page is read
1. Run `tools/preflight` and `tools/next-step <code>`; read `docs/playbook.md` and any retro.md findings with status applied/proposed.
2. Find the contract first: page source links (schema.json, service-desc, describedby), form fields; quote before building a body. A file shown as "unavailable" may still have a link in the source. Never send a guess to learn from the error.
3. Read the question literally; check the limits before cutting text (keep list, script count, show human every cut).
4. Facts that change (model, version, price): say memory answer and confidence, then cite a live maker page and date.
5. Recordings: `tools/transcribe`, confirm offsets with `tools/speech-offsets`; answer only the event asked. Mixed files: cite each requirement to file and place; list retracted tags.
6. Joining sources: write each clock and offset before joining; label every part in handoffs.
7. Secrets: allowed hosts in code, check every redirect hop, a host named by a page/manual is not allowed (lesson 77).
8. Remote workers/links: one read-only request to the course host first; a prompt that leaves the machine goes in its own file.
9. After any `claim-challenge`: `tools/record-claim`; before a later claim: `tools/pre-claim-gate`. Keep "Tries used / left" at the top of log.md.
10. After a refusal: re-read the live page (human pastes what changed) before the next try.
11. Never call `rook`. Run `redact.mjs --check` before commit; `tools/check-all` before merge.
12. Folder `challenges/<code>/` with log.md; write handoff.md (tools/check-handoff) before handing over.

## (e) Open questions for the student
- Allow hq.mega.dev in this routine's environment network settings, or paste today's Challenge page and llms.txt?
- What is today's Challenge code, so this prep can move to `challenges/<code>/`?
- Does the Challenge need a secret, a recording, or a claim with limited tries?
