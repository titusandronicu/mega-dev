# Prep 2026-12-14 (daily prep agent, read-only)

## (a) What I could reach and what I could not
- Could NOT reach hq.mega.dev. `curl` to `/llms.txt` and `/challenges` failed: the agent proxy returned HTTP 403 (host not in this session's allowed network domains). WebFetch failed with a DNS error for the same reason.
- To fix: allow `hq.mega.dev` in the network settings of this scheduled environment.
- Reached: this repo only (`docs/playbook.md`, `docs/lessons-learned.md`, `docs/tool-ideas.md`, `docs/CHANGELOG.md`, `challenges/*`). No `challenges/*/README.md` exists in this checkout (the folders hold log/debrief/retro files).
- Latest solved challenge in the repo: S04E05 (CHANGELOG 2026-11-20). The next code may be S05E01, but that is a guess and is not confirmed.

## (b) Challenge title, code, description
Could not reach the Challenge, so I do not know it. Nothing is written here on purpose.

## (c) Declared contract
None found. No URL was readable, so nothing is quoted.

## (d) Playbook checklist for today's Challenge
From `docs/playbook.md`:
1. Run `tools/preflight`, then `tools/next-step <code>` once the folder exists. Read `docs/playbook.md` and any retro findings marked `applied` or `proposed`.
2. Find the contract before building a body: check the page HTML for schema.json, service-desc, describedby links and form fields, and quote them. A file shown as "unavailable" may still have a link in the source.
3. Never send a guess to learn from the error. Each refusal can cost a try. Put "Tries used / left" at the top of `log.md` and `handoff.md`.
4. Read the question literally. Answer only the event asked.
5. Text cuts: write the keep list first, count with a script, show the human every cut.
6. Facts that change (newest model, price): give the memory answer, then check a live maker page and cite URL and date.
7. Recordings: `tools/transcribe`, then confirm offsets with `tools/speech-offsets`.
8. After each `claim-challenge` call, run `tools/record-claim`. Before any later claim, run `tools/pre-claim-gate`. After a refusal, re-read the live page first.
9. Secrets go only to hosts the code allows, with every redirect hop checked. A host a page names is not allowed by that.
10. Keep one folder `challenges/<code>/` with `log.md`. Write `handoff.md` before handing over. Before saying done, run a check against the running thing and paste its output.

## (e) Open questions for the student
1. Please allow `hq.mega.dev` for this scheduled environment, or paste today's Challenge text and `llms.txt`.
2. Is today's code S05E01 or something else?
3. Should the prep job write into `challenges/<code>/` once the code is known? I used a dated folder.
