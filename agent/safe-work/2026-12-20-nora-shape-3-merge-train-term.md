# Shape 3 — one term, the Merge Train, defined where a reader meets it

Nora (Buffy E), 2026-12-20. Shape 3 from `agent/SAFE_WORK.md`, on Bea's word at 5:40pm in the Dev chat box.

## The term

The Merge Train. `AskKim/A3-5` `docs/agent/state/REMAINING_WORK.md` lines 14 and 26 told a reader to land "through the Merge Train" and nothing at that spot said what it is.

## What it is, in the words the pages already use

Main takes landings from one process only, the Merge Train. An agent runs `npm run land`, which puts its commit on a `queue-*` branch and waits. The train merges that branch onto `main`, rebuilds the generated files, runs the gates and moves `main` forward itself. A branch that conflicts or fails the gates is parked as `failed-*` with its commits kept, and `main` is not touched. The owner page is `AskKim/A3-5` `docs/agent/rules/LANDING.md`, which also carries `MERGE_TRAIN_FACTS.md` as its Part 2.

That is a written description, so Bea's stop rule did not fire.

## Pages touched

One page, two lines, both pointers and no copy:

- `AskKim/A3-5` `docs/agent/state/REMAINING_WORK.md`, Part 1 "How to take work": one sentence after the first use of the term, then the sentence pointing at `docs/agent/rules/LANDING.md`.
- The same page, Part 2 bullet: the same pointer in parentheses after the term.

Commit `ed43b7f5a` on `queue-1797810112837-fcde9970f`, pushed 2026-12-20 23:44 UTC. Waiting on the train at the time of writing.

## Pages checked and left

- `AskKim/A3-5` `docs/agent/rules/LANDING.md` and its Part 2: the owner page. No change.
- `AskKim/A3-5` `docs/agent/state/SITE_FIELD_GUIDE.md:367`: already says the train merges onto `main`, rebuilds renders and runs the gates in its `npm run land` row. A reader there does not stop. No change.
- `AskKim/A3-5` `docs/agent/findings/MERGE_TRAIN_STALL_2026-12-20.md`, `docs/agent/findings/BRANCH_TRIAGE_2026-12-20.md`, `docs/agent/findings/STANDING_CHECKS_2026-12-20.md`, `docs/agent/README.md`, `docs/README.md`: findings and index rows. They record events and are not places a reader learns the term. No change.
- `AskKim/A3-5` `AGENTS.md`, `FREEBUFF.md`, `KNOWLEDGE_BASE.md`, `docs/knowledge/07-engineering-system.md`, `docs/knowledge/10-live-and-dev-repositories.md`: each already names the landing path beside the term. No change.
- Other live pages that say `npm run land` (`docs/HOW_TO_UPDATE_RELEASE_FROM_MAIN.md`, `docs/DEPLOY_WHAT_PUBLISHES_WHAT.md`, `docs/agent/platforms/freebuff.md`, `docs/agent/rules/FULL_SWEEP_RUNBOOK.md`, `docs/agent/rules/NIGHTLY_UPKEEP.md`, `docs/agent/rules/WEEKLY_DOC_SWEEP.md`, `scripts/README.md`): none of them stops a reader at the term itself. No change.

## What this shows

The term had an owner page all along, and the two places that send a reader to it had no signpost. The gap was two lines on a hand page near the top of the queue.
