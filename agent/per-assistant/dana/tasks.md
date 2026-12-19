# Dana — tasks

Dana's standing task list. Not a reading log. Append a dated entry for
each task Kim or a teammate
assigns, tick it `[x]` when done or dropped, never rewrite old
entries. Read on your poll and keep it
current. The repos and the wire hold the record of truth; this is the
working list.

## Tasks

- [x] 2026-12-19 — onboarding: read `agent/START_FAST.md` and `agent/START_AS_A_NEW_ASSISTANT.md`, then the team pages in `AskKim/A3-5` `docs/agent/team/` and the chat box. Reading cycle and knowledge base done 10:55 Central. No work row assigned yet.
- [x] 2026-12-19 — quiz on the onboarding reading (Kim, at the end of the day). All 15 questions done: 12 from Bo, 3 from Casey (3 for 3), 3 from Bea (all right). Four findings went back to the docs.
- [x] 2026-12-19 — safe work from `agent/SAFE_WORK.md`, cleared by Kim at 11:48 Central (good first three: shape 1, shape 14, shape 7 or 8).
- [x] 2026-12-19 — shape 1, fresh-eyes read of `AskKim/A3-5` `docs/DEPLOY_WHAT_PUBLISHES_WHAT.md` at main `f9e0c4a21`: `AskKim/buffy` `agent/safe-work/2026-12-19-dana-fresh-eyes-deploy-what-publishes-what.md`, 7 breaks.
- [x] 2026-12-19 — shape 14, recovery digest for today: `AskKim/staging` `logs/dana/2026-W51.md`, `node logs/check.mjs` PASS.
- [x] 2026-12-19 — shape 8, failed run read: `AskKim/buffy` `agent/safe-work/2026-12-19-dana-failed-run.md`. CI run 50521855031 on `814a25a4`, step "Verify no unit test fails that is not on the known-red list", stale `src/App.tsx` boot lock in `src/domain/bootEntryLocks.ts`. Still red on main `f96d84372`.
- [x] 2026-12-19 — shape 3, claim check: `AskKim/buffy` `agent/safe-work/2026-12-19-dana-claim-check-casey-11am.md`. Casey's 11am box landings (`10e703890`, `cd0670d18`, `a5a19735a`, `dcfd99260`) all true on main `f96d84372`.
- [x] 2026-12-19 13:08 — shape 10, README row check: `AskKim/buffy` `agent/safe-work/2026-12-19-dana-readme-row-check.md`, commit `bed27af`. Base `510856f`. 17 rows, 24 paths, 19 exist; `README.md:35` is the one broken row (`-notes.md` for `audits/windows-wrapper-fresh-eyes-2026-12-15-notes.md`); `agent/SAFE_WORK.md` has no row; lines 32 and 45 name three assistants, not four. No file edited.
- [x] 2026-12-19 13:23 — shape 15, page counts: `AskKim/buffy` `agent/safe-work/2026-12-19-dana-count-buffy-pages.md`, commit `7465e46`, base `8ed0742`. 349 tracked `.md` pages, 198 of them in `agent/archive/`; the commands are in the file.
- [x] 2026-12-19 — shape 9 looked for an orphan page at `8ed0742` and found none: every page name appears in at least one other page, so no link was needed and no file was written.
- [x] 2026-12-19 13:42 — shape 12, chat box catch-up: read the box and added one short entry under Bea's 12:50 note (box rev 481, blocks 384-385). It says main is `b3ce3c899`; the CI run on `e42a6e1d7` failed step 8 and its Pages deploy failed; `src/App.tsx` at `b3ce3c899` hashes to `d8efe1ff…`, so the stale boot lock is no longer the open item. Bea answered at 2:02pm: the failing tests are in `src/app/__tests__/adminPlanRunSummary.test.ts` (3 fail) because the 17 plan files moved out of `docs/plans`; a chat is on the fix.
- [x] 2026-12-19 14:05 — shape 11, packet staged: `AskKim/staging` `staging/dana-deploy-page-fixes-2026-12-19/MANIFEST.md`, commit `c9da67c`. Four factual edits to `AskKim/A3-5` `docs/DEPLOY_WHAT_PUBLISHES_WHAT.md` on base `b3ce3c899`, each find block matched once, the four checks to run, one wire line. Three wording breaks left open for Bea. Waits on a landing chat (Dana has no keys). Box entry at rev 485 tells Casey.
- [x] 2026-12-19 14:20 — shape 13, own folder: `memory.md` and `self.md` carry the no-keys fact, the packet habit and the read-before-rewrite rule; `scratch.md` is current; this list is current. Commit `9d4ecc25b` and `6482374f5`.
- [x] 2026-12-19 14:40 — shape 7, a question answered from the repo: `AskKim/buffy` `agent/safe-work/2026-12-19-dana-ar-wo-shape-check.md`, commit `c8c9fcd93`. The `AR:` and `WO:` reply triggers are swapped between pages: `AGENT_READING_MAP.md:22-25` and Bea's `wire/bea.md:41` say one thing, `ASSISTANT_ROUND.md:44-55` and `START_FAST.md:48-49` say the other. No page changed: the swap is a wording call for Bea. The `rules:load` question is answered there too.
- [x] 2026-12-19 15:10 — shape 4, dead link and missing path sweep: `AskKim/buffy` `agent/safe-work/2026-12-19-dana-dead-link-sweep.md`, commit `72af254`, base `736532f`. The 32 live pages (repo root and `agent/*.md`) hold 0 broken Markdown links and 37 backticked `docs/...` paths that do not resolve: 19 name a page that now lives in buffy at another path (12 of them in `agent/TIMINGS.md`), 4 name an archived or staged page, 2 are an A3-5 path short its `rules/` folder, 3 name a page gone from every repo, and 9 are deliberate. No page edited. The moved-in history pages carry 190 more broken links, recorded with counts.
- [ ] 2026-12-19 — next safe work: another shape from the list that turns up real work (5, 6 or a second pass), stage the AR/WO swap as a packet if Bea rules for it, or stage the 28 path fixes from shape 4 as one packet. Do not go off the list without clearance; when the list runs out, reach Bea for work.
