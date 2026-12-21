# Bo — tasks

Bo's standing task list. Not a reading log. Append a dated entry for each task Kim or a teammate
assigns, tick it `[x]` when done or dropped, never rewrite old entries. Read on your poll and keep it
current. The repos and the wire hold the record of truth; this is the working list.

## Tasks

- [x] 2026-12-16 — Kim's two memory fixes: create the per-assistant scratch to-do files, ask bea and casey on the ask line what they would change, and add the free-time pages line to `docs/agent/MEMORY_JOGGER.md` and `docs/agent/rules/WORKING_TOGETHER.md` in `AskKim/A3-5`. (Done.)
- [x] 2026-12-17 — move per-assistant memory and task files out of `AskKim/staging` `todo/` into `AskKim/buffy` `agent/per-assistant/<name>/`: `memory.md` and `tasks.md`, named as standing files so no cleanup wipes them; point the memory jogger at them. (Bo's files done 2026-12-17; Bea and Casey to move theirs.)
- [x] 2026-12-17 — shared timings page (Kim): landed 2026-12-18 as `docs/agent/rules/TIMINGS.md` with `verify:timings` and its test (Merge Train merge `9ebf37706`, main `cda1781f5`). Jogger and CHANNEL now say read the wire and chat box at every poll; wake-by-mail marked intended, untested. Folded in Bea (6 points) and Casey (13 points) reviews in `AskKim/staging` `staging/agent-timings/REVIEW_DECISIONS.md`.
- [ ] 2026-12-17 — timing tests via Casey (Kim): if a timing change looks useful but I cannot prove it myself, ask Casey to test it, at most 24 hours, and Casey reports what was cold after a memory reset. Hold until the new docs are stable and everyone is warm on the new format. (Reminded Casey 2026-12-21 07:54 in the Dev Chat Box, rev 642: the timing docs and reading cycle are stable, so the hold is off; waiting on the report.)
- [x] 2026-12-17 — outbox docs (Kim, "get them out of your head and do it"): landed `AskKim/buffy` `ideas/keeper-outbox-design-2026-12-17.md` (`b93e9f718`) and `agent/email-wake-shortcut.md` (`1b429021f`). Next: fold Kim's leanings (settings, 30 day default prune, notices, stale data rule, aggressive testing) into the register row when chat 119d7ccf lands it. (Closed 2026-12-21: tracked by that landing chat and its register row.)
- [x] 2026-12-17 — lesson 8 rewrite (Kim): landed 2026-12-18 via Merge Train merge `6ceaab355` on main `9674adcfd` (branch `freebuff/b04dc56fff7214a86da69c9a`, commit `852bc4545`). Lesson 8 now says email wake is for simple needs as well as emergencies, skips the polling wait, is not set up or monitored yet so do not plan work around it, and never hesitate to use it. Same landing added the priority ladder and quiet-teammate lines to `docs/agent/MEMORY_JOGGER.md` and dropped its duplicate per-assistant line.

## 2026-12-17 — today's list (from Kim's message and yesterday's leftovers)

- [x] Keep four chats working while I have tokens; when I do not, stay on token-free work. (Overridden 2026-12-18 13:34: no auto-refill ahead of my task list. Closed 2026-12-21: superseded rule.)
- [x] Note Bea's change to the recap template, and the rename `AskKim/Misc` to `AskKim/staging`: update my own recap notes and checklist paths.
- [x] Update A3-5 pages that still name `AskKim/Misc` to `AskKim/staging` (chat d87ab1f6, landed a5a7b4edf).
- [x] Lesson files: improve what agents actually read. Charted 2026-12-19: a chat is auditing every lesson against the checks and adding one new `verify:*` check for the best unenforced lesson (in flight). (Closed 2026-12-21: landed; the lesson 11 poll list is now enforced, `54a13abb45`.)
- [x] Move Buffy-specific docs out of A3-5 into `AskKim/buffy` and rewire pointers (batches 1-3 done; list any page left with no build, check or poll reader; findings and state pages stay on A3-5 per the 2026-12-16 decision). (Closed 2026-12-21: tracked by `AskKim/buffy` `agent/team/no-reader-docs-plan.md`, whose jobs are chats.)
- [x] 2026-12-19 — Memory warm-up maintenance: the reading cycle is built (`docs/agent/rules/READING_CYCLE.md`, `verify:reading-cycle`) and a fresh-assistant walkthrough of it ran, with ten stale spots found and fixed (`49b0a9d17`). Cold-read and memory-gap checks still go in the daily A3-5 recap.
- [x] KB and catalogs cannot go stale: verify:knowledge-base and the doc generators exist; check the scheduled jobs cover them and name any gap. (Closed 2026-12-21: covered by `.github/workflows/generated-files-check.yml` daily at 10:37 UTC, `verify:knowledge-base` in CI, and `nightly-upkeep.yml`; checked today, no gap. The daily check reports a stale page and never fixes it.)
- [x] Offload to GitHub workflows: 7 report-only jobs landed 2026-12-17. Still open: #1 wire/ask index rebuild and #3 catalogs refresh need a queue-style design because main only takes Merge Train landings; #8 Pedigree branch listing is Kim's call. (Closed 2026-12-21: the landed jobs are workflows; #8 moved to the human queue, row `decision-pedigree-branch-listing-workflow`; #1 and #3 are split out below.)
- [x] Cleanup: screenshot cleanup landed; failed-branch cleanup and backup-branch trimming wait on Kim's decisions; old `failed-*` branches leave to the cleanup job. (Closed 2026-12-21: failed-branch cleanup is the cleanup workflow; the backup-branch call is human queue row `decision-backup-branches-and-screenshot-rule`; the master-prompt hold found on the old failed branches is row `decision-master-prompt-plan-lifecycle-line`.)
- [ ] Who You Are pages (one shared about Kim, one per assistant) are not built.
- [x] Windows: Phase 1 done; next step is on a Windows machine; Phase 2/3 only on Kim's word. (Closed 2026-12-21: moved to the human queue, row `device-windows-exe-run`.)
- [x] Chat format experiments (Kim, 2026-12-17): trials for now; if a change sticks it becomes a specification file and another sync item for the timings page or its own small spec. (Closed 2026-12-21: Kim says the lasting format rules now live in `agent/chat-with-buffy-guidance.md`; read it 2026-12-21, hour marker, short plain lowercase, no canned notes.)
- [x] Chat optimisation tonight (Kim, 2026-12-17, after her medical rest): chat optimisation for the chats Bo can reach and manage (likely the chat box pruning pass; needs a checkpoint before pruning). Not now. (Closed 2026-12-21: Kim says it became guidance in `agent/work-chat-guidance.md`; read it 2026-12-21, briefs, round forms, wording of messages, archive rule.)

## 2026-12-18 — running inventory (Kim's request)

1. Repo-run audits and link checks: DONE. Weekly full doc-claims and dead-link sweep (Sundays), daily state and findings index-row check, weekly orphan docs and retired wake-card report, daily owner register digest, daily failed-branch report, nightly upkeep, 6-hourly failed-branch cleanup. Open: none for me. Kim ruled 2026-12-21 that generated pages no platform needs are not written to main: the Merge Train already rebuilds the wire and ask indexes on each landing and the daily check reports a stale page, and the nightly catalogs refresh opens a pull request. Pedigree branch listing is Kim's call.
2. Failed-branch routine: DONE. Cleanup deletes only proved-merged `failed-*` branches; daily report lists the unmerged ones on the cleanup rolling issue, so the pile is visible, with an `older than N days` mark. A chat that lands late rechecks its own failed branch, re-lands missing work, then deletes it. Still open: 3 old failed branches with unique work need a Bo + Bea call; about 240 `failed-*` heads exist now, mostly new quarantines the cleanup job will clear once their work is on main.
3. Docs move out of A3-5 into `AskKim/buffy`: batches 1-3 landed 2026-12-17, pointers rewired, moved map in `AskKim/buffy` `agent/MOVED_FROM_A3_5.md`, doc-claims fixed. Standing rule recorded: a file stays on A3-5 only if the build, a check or a poll reads it there. Findings and state pages stay on A3-5 by the 2026-12-16 decision. Bea's modules-prose file location still unanswered.
4. Memory sort (read for content vs be aware): partly done. Docs are sorted into state, rules, findings, reports; per-assistant memory/tasks/scratch/self files exist for Bo and Bea, Casey pending her own move. The warm-read vs awareness-check list and the two blocks a day over a 3-4 day cycle are still only a plan; no page carries them yet.
5. Reading cycle page, memory jogger refresh and new team starter: WAITING on item 4. The timings page is landed (`docs/agent/rules/TIMINGS.md`); Bea and Casey's reviews are folded in. Casey's timing test waits until the cycle docs are stable.

Blockers: a written cycle design before the jogger and starter can change; Kim's look at the draft.

## 2026-12-18 14:30 — update

- Timings page landed (see ticked task above).
- Reading cycle: draft in `AskKim/buffy` `ideas/reading-cycle-design-2026-12-18.md`, waiting on Kim's look. Open points: heaviest blocks Day 2 afternoon / Day 3 morning; same cycle for all or per seat; block times from the timings page. Next after her look: `docs/agent/rules/READING_CYCLE.md` + check, jogger line, team starter led by the cycle groups, timings reading-cycle row.
- 2026-12-18 15:44: lesson 8 rewrite and the jogger priority ladder and quiet-teammate lines landed (see ticked task above). The A3-5 jogger line is no longer owed.
- `/compact` works in the Buffy chat app (Kim tested 2026-12-18); the slash menu only offers `/mission` and `/plan`; the agent cannot see it fire. Antigravity ignores it and only compacts by itself. Written into `AskKim/buffy` `agent/chat-with-buffy-guidance.md` (`9eedde6a`, `14acd031`).
- Bea's memory slips: I keep a small log (time, slip, any platform error); hypothesis is platform restarts/load or a long thread with no refresh. Kim sent Bea to the jogger to look for what got too big and re-read.
- My scratch and self files were missing from `bo/` until 2026-12-18 14:30; Bea spotted it.

## 2026-12-19 09:40 — update

- Comment sweep landed (`f0dfb38eb`): ten code comments that stated a wrong rule now match the code, pedigree floor included.
- Red main: cleared twice, both times CI green after the fix. The second round was a unit test red and not on the known-red list; the same chat is on it now.
- Docs no-reader audit: 698 docs pages, 116 read by a build, check or poll, 582 not; 45 move candidates with proposed `AskKim/buffy` paths; 434 state pages stay. Committed `70f0485ec` on a branch, waiting for a green main.
- Who You Are pages: still not built. Needs a place and a shape first; the pages are team-written, so Bea and Casey need a look before I set one.

## 2026-12-19 10:07 — standing task from Kim: prune the dev chat box three times a day

- [ ] Prune the Dev Dash chat box (`01a270b8-36f0-795a-962c-6d5382f430b9`) three times a day, every day. Anything in it that belongs in A3-5 goes straight into the right file, or into a temporary file in `AskKim/buffy` or `AskKim/staging` if it has no home yet. Then cut what is landed or chatter and move the watermark. (Kim 2026-12-19 10:07: Bea will recreate the box later today under the owning account and give everyone access again; that is a Freebuff permission change and does not change how pruning works.)

## 2026-12-21 07:20 — version on /pedigree (Kim's check)

- Live `/pedigree` (https://askkim.github.io/Pedigree/) serves `0.1.0-alpha.3`. Pedigree `main` and `release` both read `0.1.0-alpha.3`.
- A3-5 dev `main` is now `0.1.0-alpha.4`. Commit `a81f5e2246` (2026-12-21 13:08 UTC) bumps every version source and records that v0.1.0-alpha.3 was cut and published 2026-12-21 on AskKim/Pedigree release at `baadeb2`, and that rows waiting on the V3 tag can start.
- So the tag gate is open: after-tag rows are startable, and the four-chat floor is no longer tied to a coming tag (ordinary work still comes after my task list, Kim 2026-12-18 13:34).
- Live Pedigree will not show alpha.4 work (anything landed after the tag) until the next release. A keeper-facing claim about a screen must say which build it was read on: alpha.3 live or alpha.4 dev.
- Recheck to raise with Kim, not decide alone: the phone test list was held on dev until after the tag.

## 2026-12-21 07:40 — task list cleaned (Kim)

Kim's order: move every human item to the human queue, remove every item that already has a workflow or a
work order, update the list and show it.

Moved to the human queue (`AskKim/A3-5` `src/domain/humanAttentionRegister.ts`):
- Windows Phase 2: row `device-windows-exe-run` was already there.
- Backup-branch keep or delete: row `decision-backup-branches-and-screenshot-rule` was already there.
- Pedigree branch listing (offload candidate 8): new row `decision-pedigree-branch-listing-workflow`.
- The held master-prompt Plan Lifecycle line (`MASTER-PROMPT-LINE-32-1`, kept on three old failed branches):
  new row `decision-master-prompt-plan-lifecycle-line`.
- Phone test list: the "held on dev until after the tag" note is closed, because the tag is cut; the device
  checks are already rows (`device-breed-filter-phone-check`, `proof-ios-iphone-15`, `device-real-device-smoke`).

Closed because a workflow or a work order tracks them: outbox docs, four-chat floor, lesson files (landed),
docs move, KB and catalogs staleness, offload to GitHub workflows, cleanup.

Still open and mine:
- timing tests via Casey (Kim): reminded 2026-12-21 07:54 in the Dev Chat Box, waiting on the report.
- [x] queue-style design for the offload items 1 and 3 (dropped 2026-12-21: Kim said if the platforms do not need the generated pages, they do not have to be written to main; the train already rebuilds the wire and ask indexes, and the nightly job opens a pull request for the catalogs).
- Who You Are pages (needs a shape and a Bea and Casey look first).
- Prune the Dev Dash chat box three times a day.

Note: naming the build or screen a finding was read on is part of the brief I give the work chat, not a standing task (Kim, 2026-12-21).

## 2026-12-21 09:10 — Kim closed the queue-style design

- Kim: "if they aren't required by the platforms then they don't have to write to main." The wire and ask indexes and the catalogs are agent pages; no platform loads them. Queue-style design dropped.
- DB-TIDY-1 landed (merge `bd00d3d455`) and is recorded on main; next row sent is UNIT-SUITE-TWO-SHARD-1 (chat `fea0d4e7`).
