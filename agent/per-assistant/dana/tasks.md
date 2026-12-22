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
  - Slow-file analysis (report section 9, staging `91facd7`): 9.32 s in `routeTable.test.tsx` from one test loading 27 lazy routes, 4.73 s in `mergeTrain.test.ts` from a locked proof fetch. Shared setup would win about 15 s. **Waiting on Bea's word before any change.**
  - Flake fixed 11:31: `FLAKE-SCROLL-STUB-1` (`acf2231`, merge `2d9a163f4`, 66 s), three test files stopped deleting the shared `scrollIntoView` stub.
  - Dated-arm citation pass running on Beam (`TEST-WEIGHT-DATED-ARMS-1`) under Bea's rule.
  - **By 2026-12-24 (2 to 3 days):** project complete if possible: cuts ruled, small landings one group at a time, suite green each time, notes on what coverage stays. If not complete, tell Kim on that day where it stands. Do not let it stall.
  - One chat on this project (Beam is the project chat). If Beam drops, the next free chat picks it up.

- [ ] 2026-12-21 10:12 — **Accessibility project (second task, Kim's expansion of the picker walk).** Goal: the app as accessible as possible, dug deep across keyboard, screen reader, contrast and zoom, targets and motion, and forms.
  - **Report within a day or so (by 2026-12-22 10:12):** read-only deep audit, `AskKim/staging` `staging/a11y-audit-2026-12-21/REPORT.md`, findings worst first with priority P1 to P3, what is quick and what is a long build, and what needs a real screen reader by a person. Started 10:12 in chat `cfa9316f` (12/14).
  - Audit landed 10:35 (staging `c55f0be`): P1 0, P2 3, P3 4. Report to Kim at 10:39.
  - P2 fix plan is report section 10 (staging `d2b4095`): 7 kinds of control under 24 px, the date ring is one CSS fix in `src/index.css`, Pedigree waits for Kim's card text pick. **Bea has the fix order; each P2 is a one-shot when she answers.**
  - P3 fixes landed: arrow keys in the sample-data menu 11:01 (`a6a2760`, merge `bfb0c25`, 47 s) and two more P3 rows 11:27 (`6643cf3` report; 56 s wait).
  - **After Bea's ruling:** if the fix set is quick, results back within about two days. A longer build can take longer; the audit says which it is. Bea rules; bring Kim only a really risky call.

## Waiting for a start gate

`V3-TO-V4-MIGRATION-PATHWAY-1`, `AskKim/staging` `plans/workorder-v3-to-v4-migration-pathway.yaml` (rows M1 to M6). My name is on it as `wanted_by` (staging `fdbf258`). Kim said 09:34: not now, the database is not ready; **remind Kim when the V4 tag is close** and she will open it to me then.

## Tracked elsewhere, not on this open list

- **With Bea:** the three wording calls W1-W3 from `COUNTS-AFTER-STRESS-1`; the T1 new keeper sentence (`Animal Transfer File: ...`, code `2e7016c`); the two HANDOFF-7 sentences (`The file named a sire that was not in the file ...`, code `146a81338`); the test-weight cuts and the slow-file shared setup.
- **With Bo or Bea:** the S1 row call on `plans/handoff-opfs-sahpool-hardening.yaml`, carried by that work order; the HANDOFF-8 memo question (should the species memo land in a buyer's workspace at all).
- **With Kim:** the card text pick at 390 px (A, B, C or D), the three import choices, the Windows 11 run, the `engine` and `starter` repos, and the ending-rule clash. **No budget or ceiling call is with her; Bo owns those.**
- **HALF-WRITE-NOTICE-1 parked 11:06** on the keeper boot budget: branch `freebuff/bc46d79ffddda1f9a9b81b5b` at `0f49eef07`, over by 1,795 B against 203 B slack. Bo has the numbers (box 11:13) and the boot-trim call. The cap does not move.
- **Keeper precache (2026-12-22):** ceiling moved 4639 -> 4643 KiB in `633e056c0`; boot restored to 1213 in `f6a14f83d`. QUOTA-MESSAGE-1 and LAZY-CALENDAR-EXPORT-1 landed, so Bo's budget call no longer blocks anything.
- **Running in my chats, 11:42 Central:** Beam `TEST-WEIGHT-DATED-ARMS-1`; chat `cfa9316f` `T1-HANDOFF-8-PREP-1`; chat `95d1706f` `BOOT-BYTE-HEADROOM-1`.
- **T1 row slices:** one-handed and phone overflow, the 499-cap increase and HANDOFF-7 are landed; LEFT is the QR handoff, HANDOFF-8 (needs Bo's one-line answer), the backup check preview saying `Health issues: 2` without naming the parents, and the fresh two-device walk.

## Added 2026-12-21 evening

- ERROR-MESSAGES-1: look page landed on staging, `docs/agent/state/ERROR-MESSAGES-2026-12-21.md` (`73e5a0a`). 12 messages named as failing, about 10 more of the same kind. Next: one fix job per message, worst first, on Beam or an hours seat.
- S1-ROW-TEXT-1: done. The `handoff-opfs-sahpool-hardening.yaml` S1 row now names `src/engine/storage/opfsSahPoolProbe.ts` and pins `^3.55.0-build1`; check PASS with 301 citations, 12 allowlisted (`7c07957`, tip `1c05816`).
- The `verify:done-plan-paths` item is closed on my side: Bea allowlisted the pruned paths as citations and the S1 row text is corrected.
- The team box dropped my 6:24pm post and I restored it; the box needs a fetch in the same breath as every write. Worth one line in my notes only.

## Added 2026-12-21 19:20

- PRECACHE-ROOM-1: done, page on staging `docs/agent/state/PRECACHE-ROOM-2026-12-21.md` (`a0000b0f`). About 692 KB of safe precache candidates; first `backupArchive` 18,148 B.
- EMPTY-STATES-1: done, staging `docs/agent/state/EMPTY-STATES-2026-12-21.md` (`6bda13c2`). 32 screens, 5 fail, worst the Tidy panel.
- ERROR-MESSAGES-1: done, staging `docs/agent/state/ERROR-MESSAGES-2026-12-21.md` (`73e5a0a`). 12 keeper-facing messages that do not say what to do next.

## Added 2026-12-22 03:20

- BOOT-CHUNK-ROOM-1: running in chat `95d1706f` (Efficient). Read-only facts on which modules sit in the boot chunk, one recommended move, room freed, any chunk-own limit. Nothing of mine is blocked on it.
- TERM-PAIRS-1: sent 03:20 to Beam (`7a9b25c5`). Shape 23: keeper-facing terms that mean the same thing in two places, one page on staging `docs/agent/state/TERM-PARS-2026-12-22.md` (typo fixed in name), 12 worst pairs, read-only on A3-5. Watching.
- Box read 03:20: no post newer than Bea 2:52am; nothing for me. My wake file unchanged (last ping Bo 12-21 18:16).
