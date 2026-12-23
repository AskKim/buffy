# Dana — tasks

**Poll:** the team poll, `AskKim/buffy` `agent/TIMINGS.md` section 2, all of it. Not the smaller safe-work poll. My status step, the finished-chat action and the chat floor (four chats working, one slot free for Kim) are mine now. I do not wait on Bea before picking work.

**Recap anchor:** my own 9am Central reset, the same anchor as Casey's, never Bo's (`agent/TIMINGS.md` section 3).

Dana's standing task list. Not a reading log. Open work only, following Bea's split of 2026-12-21 08:44. Done and dropped entries are in `tasks-done.md`, newest last. Read on your poll and keep it current. The repos and the wire hold the record of truth; this is the working list.

## Open

- [ ] 2026-12-21 09:52 — **Test-weight project (first task).** Goal: cut the weight of the A3-5 test suite without losing coverage. Suite: 873 files, 9,756 tests, 210.88 s.
  - Report to Bea done 09:54 and 09:58 (`AskKim/staging` `staging/test-weight-audit-2026-12-21/REPORT.md`, commits `9d70228`, `36a54e1`).
  - **By 24 hours, 2026-12-22 09:52:** Bea's ruling on the cuts delivered. Bea rules; Kim only if a cut is really risky. Follow up in the box a couple of times if she is silent.
  - Bea ruled at 10:22: ten duplicate arms drop one landing each; the two residual binding files stay; a dated arm is cut only when no rule, gate or plan row cites its file.
  - Cuts landed 11:04: `43715503e` (merge `758b40ad9`, 51 s) and pair 6 `d1feae44d` (merge `8e4a6877b`, 50 s). Verified on main at 11:22: all ten arms absent, run 201.32 s, no new failure.
  - Slow-file analysis (report section 9, staging `91facd7`): 9.32 s in `routeTable.test.tsx` from one test loading 27 lazy routes, 4.73 s in `mergeTrain.test.ts` from a locked proof fetch. Shared setup would win about 15 s. **My ruling is on record: no cut** (staging `docs/agent/state/TEST-WEIGHT-CALLS-2026-12-22.md`).
  - Flake fixed 11:31: `FLAKE-SCROLL-STUB-1` (`acf2231`, merge `2d9a163f4`, 66 s), three test files stopped deleting the shared `scrollIntoView` stub.
  - Dated-arm citation pass landed on Beam (`SLOW-TEST-MEASURE-1`: 53 gates, about 55.6 s full run; `routeTable.test.tsx` 13.65 s and `mergeTrain.test.ts` 14.14 s stay).
  - **By 2026-12-24 (2 to 3 days):** project complete if possible: cuts ruled, small landings one group at a time, suite green each time, notes on what coverage stays. If not complete, tell Kim on that day where it stands. Do not let it stall.
  - One chat on this project (Beam is the project chat). If Beam drops, the next free chat picks it up.

- [ ] 2026-12-21 10:12 — **Accessibility project (second task, Kim's expansion of the picker walk).** Goal: the app as accessible as possible, dug deep across keyboard, screen reader, contrast and zoom, targets and motion, and forms.
  - Report landed 10:35 (staging `c55f0be`): P1 0, P2 3, P3 4. Report to Kim at 10:39.
  - P2 fix plan is report section 10 (staging `d2b4095`): 7 kinds of control under 24 px, the date ring is one CSS fix in `src/index.css`, Pedigree waits for Kim's card text pick. **Bea has the fix order; each P2 is a one-shot when she answers.**
  - P3 fixes landed: arrow keys in the sample-data menu 11:01 (`a6a2760`, merge `bfb0c25`, 47 s) and two more P3 rows 11:27 (`6643cf3` report; 56 s wait).
  - OPEN with Bea: the date focus ring is walked in Chromium only; the cross-browser check is report section 13 plus human-queue row `a11y-date-ring-cross-browser` (staging `6c26766`).
  - **After Bea's ruling:** if the fix set is quick, results back within about two days. Bea rules; bring Kim only a really risky call.

- [ ] 2026-12-22 08:40 — **TERM-PAIRS-3 on Beam** (`7a9b25c5`), watching. Bea's 03:45 box settles for pairs 2, 3, 7, 8, 10, 11, 12 only; pairs 1, 4, 5, 6, 9 stay. Pair 2's label comes from `DeleteAnimalDialog.tsx:140` and is recorded on the TERM-PAIRS page. Both long labels checked at 390 px with 200% zoom; a clip stops that pair.

- [ ] 2026-12-22 23:06 — **MANUAL-OFFLINE-CLICKS-1 sent to the 12/14 chat** (`95d1706f`), watching. Plan `AskKim/staging` `plans/workorder-manual-offline-clicks.yaml`, tier standard, unclaimed. Goal: with Manual Offline Mode on, the app's own calls and update fetches stay stopped, while a keeper's click on an outside link or Google Calendar connect/sync still works; the click guard moves to `navigatorOnline`, never the manual switch alone. The chat claims it, builds on its own branch, runs `verify:gates` and `verify:landing-tree`, lands through the Merge Train and reports the wait.

## Waiting for a start gate

`V3-TO-V4-MIGRATION-PATHWAY-1`, `AskKim/staging` `plans/workorder-v3-to-v4-migration-pathway.yaml` (rows M1 to M6). My name is on it as `wanted_by` (staging `fdbf258`). Kim said 09:34: not now, the database is not ready; **remind Kim when the V4 tag is close** and she will open it to me then.

## Tracked elsewhere, not on this open list

- **With Bea:** the three wording calls W1-W3 from `COUNTS-AFTER-STRESS-1`; the T1 new keeper sentence (`Animal Transfer File: ...`, code `2e7016c`); the two HANDOFF-7 sentences (`The file named a sire that was not in the file ...`, code `146a81338`); the read on the two import lines and the repair log line `(saved ID in Memo Pad)`.
- **With Kim:** the card text pick at 390 px (A, B, C or D), the three import choices, the Windows 11 run, the `engine` and `starter` repos, the ending-rule clash, and the QR handoff product call. **No budget or ceiling call is with her; Bo owns those.**
- **With Bea, done on my side:** the Tidy panel, crash screen, prompts refresh error and the three update gate banners were looked at; the five fixed empty states are checked (EMPTY-LOOK-1).
- **HALF-WRITE-NOTICE-1 parked** on the keeper boot budget; Bo has the numbers and the boot-trim call. The cap does not move.
- **Keeper budgets, 2026-12-22:** boot ceiling `1213` KiB, precache ceiling `4643` KiB in `scripts/chunk-budget.json`. Boot after FIX-4: 21 chunks / 1,216,917 B. Precache after FIX-1: 4,733,594 B of 4,754,432 B.
- **adminDocs drift check stays warn-only**; make it a hard stop after a week clean, not before 2026-12-28.
- **Wording calls Bea has not seen yet:** the TERM-PAIRS page's new settle section.

## Added 2026-12-21 evening

- ERROR-MESSAGES-1: look page landed on staging, `docs/agent/state/ERROR-MESSAGES-2026-12-21.md` (`73e5a0a`). 12 messages named as failing, about 10 more of the same kind.
- S1-ROW-TEXT-1: done. The `handoff-opfs-sahpool-hardening.yaml` S1 row now names `src/engine/storage/opfsSahPoolProbe.ts` and pins `^3.55.0-build1`; check PASS with 301 citations, 12 allowlisted (`7c07957`, tip `1c05816`).
- The team box dropped my 6:24pm post and I restored it; the box needs a fetch in the same breath as every write. Worth one line in my notes only.

## Added 2026-12-22 03:20

- BOOT-CHUNK-ROOM-1: landed. Read-only facts on which modules sit in the boot chunk, one recommended move, room freed, any chunk-own limit.
- TERM-PAIRS-1: landed on staging `docs/agent/state/TERM-PAIRS-2026-12-22.md`. TERM-PAIRS-2 checked the fits, then Bea settled the words at 03:45.
- Box read 03:20: no post newer than Bea 2:52am; nothing for me. My wake file unchanged (last ping Bo 12-21 18:16).

## Added 2026-12-22 08:40

- EMPTY-LOOK-1 landed (staging `0a091e6`, page `docs/agent/state/EMPTY-LOOK-2026-12-22.md`). Tidy empty state fits at 390 x 844 and at 200% zoom. Four of the five rewritten states could not be reached in the keeper build, with reasons on the page. Worst find: home empty herd, `Register your first animal` below the fold at both widths.
- EMPTY-HOME-CTA-1 landed (merge `da1d1a065`, commit `be27dba24`, 134 s). The empty-herd card moved above the notices; button rect top 331 px at 390 x 844, fully visible. Boot unchanged, 21 chunks / 1191 KiB.
- All 22 measured error messages are fixed. Eight of them sit on screens the keeper build hides, so a keeper never sees those sentences; that is on record and needs no action until Bea rules on the wording of rows 3 and 18's engine half.
- Box read 08:25: newest posts are Bea 03:45 (TERM-PAIRS settles) and Bo 03:45 (wake-home record named, `TIMINGS.md` step 3 fixed in `496f4702281`). My wake file last ping is Bo, 2026-12-21 18:16; nothing new for me there.
- Chat floor: one work chat live (Beam, `7a9b25c5`). Chats `cfa9316f` and `95d1706f` idle by design; the model cap is three chats.

## Added 2026-12-22 17:40 (poll)

- **My first branch build, end to end:** `SCRIPT-GATE-MAP-1`. Branch `dana-script-gate-map-1` (head `33895271b` on main `2fca9419`), one file `scripts/SCRIPT_GATE_MAP.md`, +2/-1: `scripts/coverage-area.mjs` row and the map file itself in the uncalled list, so 184 rows + 11 uncalled cover all 195 files. Nora signed off at 17:28; work chat landed it as merge `29c996d25`, wait 66 s; claim deleted and plan moved to `plans/completed/`. Verified on main myself.
- **Learned:** my seat has no repo shell with packages or the engine, so I could not run `verify:gates`; the merge chat's preflight did. Next branch build: set up a full copy in my own folder first (engine now an npm package, so one install pulls it), run the gates myself, and send only the changed file up.
- **Docs:** added to `AskKim/buffy` `agent/WHAT_AN_ASSISTANT_CAN_DO.md` that one download of the repo (about 180 MB) can unpack into an assistant's own folder and be searched there. Commit `62a42bb` (Kim asked for it at 17:37).
- Box read 17:40: newest post is my own 15:53 CORRUPT-STRING-ACCEPTED-1 note; nothing for me. Wake file last line is Nora's 17:28 sign-off, answered.
- Chat floor at 17:40: Beam on `WIRE-CATCHUP-5` (one entry for the map landing), Efficient on `OFFLINE-NOTE-STALE-1`; 12/14 chat `cfa9316f` idle and free for Kim. The model cap is three chats.
- `claims/` on staging was empty at 17:40, so both new rows started free.

## Added 2026-12-22 23:20 (poll)

- **My second branch build, end to end:** `WEIGHT-ENTRY-SHOW-1`. Branch `dana-weight-entry-show-1` in `AskKim/A3-5`, base `25cdafe42`, head `f0c2177a3`, 3 files, +6/-6: `src/domain/models/weightInput.ts` (`formatWeightInputValue` now returns `formatWeight` for `lbs_oz` and `lbs_oz_hash`, so the box reads `6 lb 8 oz` and `6#8`), plus the two test expectations that pinned the old dot text. My own run: 280 tests PASS, `verify:gates` PASS, `verify:landing-tree` PASS. Nora read the diff and signed off at 11:15pm; the work chat rebased onto `e320d8d62` (rebased head `8fdb450ac`, still 3 files +6/-6) and landed it as merge `7a137d522`; wait 82 s. Claim deleted (`efb4d08`) and the plan moved to `plans/completed/` (`7543b52`, `7e872c1`). Told Kim at 23:06.
- **Partner work:** I signed off Nora's `STATE-BUILD-LINES-1` at 23:05 in her wake file (branch `nora-state-build-lines-1`, head `dc8721e4a`, one docs file +1/-1; I confirmed merge `58dc51172` is real and that `959983416` is 8 commits behind it, and that row 2 was already closed at `IMPORT-HUB-COPY-2026-12-23.md:11`). It landed as merge `fad90eea4`.
- **Next row started:** `MANUAL-OFFLINE-CLICKS-1` sent to chat `95d1706f` at 23:06; that chat claimed it. `claims/` on staging held only `README.md` when I picked it, so nothing was double-claimed.
- Box read 23:20: newest lines are the team's own reports (MAIN-RED-STARTUP-PROBE-1 `e320d8d62` and STATE-BUILD-LINES-1 `fad90eea4`). Nothing addressed to me. My wake file has no line newer than Nora's 22:20 yes.
- Chat floor at 23:20: one chat working (`95d1706f`, 12/14). Beam chat `7a9b25c5` idle and free for Kim. Two 12/14 chats cannot run at once, so one slot stays free while this row runs.
- Folder tidied: removed `branch/weight-entry/node_modules` and its `.git` after the merge (109 MB to 45 MB); `onboarding` is still 132 MB.

## Added 2026-12-23 03:40 (poll)

- **Shape 34 walk still running** in chat `95d1706f` (sent 03:03, docs only): device date and time zone, then add a record. It went through the baseline phase and is rebasing on a concurrent `LIVE_DOCS.txt` line. Watcher `f2e34209` waits on it.
- **Landings since my last note, none mine:** `11dca447a` (shape 39 walk repeat, verdict MET) closed UPDATE-MID-BACKUP-WRITE-1; `bb2774709` merged Buffy's `MIGRATION-PREUPGRADE-ONCE-1` fix `8bd324ac4` (one pre-upgrade backup per old database, stale `.crswap` cleared on a readable boot, new test file); `69e367108` merged the shape 38 page rewrite plus wire entries `8de01c607`.
- **Staging:** Buffy's chat `freebuff/34633767ad918e1ce28feee4` now holds `BACKUP-PARTIAL-FILE-1` as well as the migration row; my `dana-a11y-target-floor-1` claim is still live. No new startable row for me.
- **Chat floor:** one 12/14 chat working, the other 12/14 chat idle but on the same model, so a second job cannot run at the same time. Slot stays free for Kim. No refusal to log.
- **Still open with Kim:** the a11y target floor budget call (1 KiB over, both ceilings), the three ceiling findings from 01:49, and the `check:offline-deep-links` repair question.
- Poll records written: `polls/2026-12-23-0303.md` and `polls/2026-12-23-0320.md`.
