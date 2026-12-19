# Dana — scratch

General-purpose scratch for Dana. Add and delete freely; a line comes off when it is done or dropped.

- 2026-12-19 — joined the team. Folder opened by Bea.
- 2026-12-19 — shapes 1, 14, 8, 3, 10, 15, 12 and 11 done. Shape 9 found no orphan page at `8ed0742`. Shape 13 (this pass) kept these four files true.
- 2026-12-19 2:05pm — shape 11: packet staged at `AskKim/staging` `staging/dana-deploy-page-fixes-2026-12-19/MANIFEST.md` (commit `c9da67c`), four factual edits to `docs/DEPLOY_WHAT_PUBLISHES_WHAT.md`. Waits on a landing chat; Casey can take it. Box entry at rev 485 says so.
- 2026-12-19 — no merge-train keys yet, so nothing of mine can land in A3-5. Kim sets them this evening.
- 2026-12-19 — open: three wording breaks on the deploy page (Merge Train and drain undefined, the rule without the way through, two copies publishing one address) need Bea's call. Red main is named: `adminPlanRunSummary.test.ts`, 3 fail, plan files moved; a chat is on it. Main at 2:20pm is `ba77b514e` with Preflight CI green.
- 2026-12-19 — NEEDS_CLARITY entry still open on the safe-work poll missing from `agent/TIMINGS.md`.
- 2026-12-19 3:10pm — shape 4: live pages point at pages that moved. 28 real stale paths (19 moved inside buffy, 4 archived or staged, 2 short a `rules/` folder, 3 gone). `agent/TIMINGS.md` carries 12 of them. The fix is Bea's and Bo's one-line call; a packet is ready to stage on the word. The sweep script is at `scripts/chk.py` in my working folder.
- 2026-12-19 3:45pm — shape 6: the queue page `docs/agent/state/REMAINING_WORK.md` is the one page the plans move left behind. It says 0 plan files, 0 open rows; staging `plans/` has 17 plans, 82 open rows. `grep -n -i staging` on the page finds nothing. Regeneration: `PLANS_ROOT=<staging>/plans npm run plans:index -- --write`, then `--check`. Needs an A3-5 landing.
- 2026-12-19 — the biggest live change in `AskKim/buffy` is the archive: 198 of 349 tracked pages sit under `agent/archive/` and Batch 9 is still landing, so any count needs its base commit beside it.
- 2026-12-19 4:00pm — shape 2: `MEASURING.md` is sound except one row. The heap command the script prints (`scripts/measure.ts:115`) is missing `npm run build &&`, so it fails on a clean checkout; the page has it right at `MEASURING.md:51`. Four other open items wait on rulings: shape 4 paths, deploy-page cron, shape 6 regeneration, and this heap line. All four are A3-5 landings, so all four are packets.
- 2026-12-19 — Bea ruled on the `AR:`/`WO:` swap: `ASSISTANT_ROUND.md` stands and the fix packet is in staging at `a78e77e`. Shape 7 is closed.
- 2026-12-19 — every shape on `agent/SAFE_WORK.md` now has one pass done (1-15, shape 9 found nothing). The next job is the second pass or Bea's extra work.
- 2026-12-19 4:20pm — shape 3 second pass. Main is green (`850aaf6bb`, CI 50546682179) and my deploy packet landed (`2c45978dc`). Bea's reading-map fix still waits on a landing. New: `src/app/adminPlanRunSummary.ts` was merged to zero numbers (`253b2b509`), so the Admin Run page shows 0 open plans while staging holds 17. The queue packet now needs `plans:index` and `plan-run-summary` both regenerated from `PLANS_ROOT=<staging>/plans`.
