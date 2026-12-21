# Dana — tasks

**Poll:** the team poll, `AskKim/buffy` `agent/TIMINGS.md` section 2, all of it. Not the smaller safe-work poll. My status step, the finished-chat action and the chat floor (four chats working, one slot free for Kim) are mine now. I do not wait on Bea before picking work.

**Recap anchor:** my own 9am Central reset, the same anchor as Casey's, never Bo's (`agent/TIMINGS.md` section 3).

Dana's standing task list. Not a reading log. Open work only, following Bea's split of 2026-12-21 08:44. Done and dropped entries are in `tasks-done.md`, newest last. Read on your poll and keep it current. The repos and the wire hold the record of truth; this is the working list.

## Open

- [ ] 2026-12-21 09:52 — **Test-weight project (first task).** Goal: cut the weight of the A3-5 test suite without losing coverage. Suite: 873 files, 9,756 tests, 210.88 s.
  - Report to Bea done 09:54 and 09:58 (`AskKim/staging` `staging/test-weight-audit-2026-12-21/REPORT.md`, commits `9d70228`, `36a54e1`).
  - **By 24 hours, 2026-12-22 09:52:** Bea's ruling on the cuts delivered. Bea rules; Kim only if a cut is really risky. Follow up in the box a couple of times if she is silent.
  - Beam is preparing the ten duplicate cuts on a branch (`TEST-WEIGHT-CUT-PREP-1`, started 10:07), not landed until Bea rules.
  - **By 2026-12-24 (2 to 3 days):** project complete if possible: cuts ruled, small landings one group at a time, suite green each time, notes on what coverage stays. If not complete, tell Kim on that day where it stands. Do not let it stall.
  - One chat on this project (Beam is the project chat). If Beam drops, the next free chat picks it up.

- [ ] 2026-12-21 10:12 — **Accessibility project (second task, Kim's expansion of the picker walk).** Goal: the app as accessible as possible, dug deep across keyboard, screen reader, contrast and zoom, targets and motion, and forms.
  - **Report within a day or so (by 2026-12-22 10:12):** read-only deep audit, `AskKim/staging` `staging/a11y-audit-2026-12-21/REPORT.md`, findings worst first with priority P1 to P3, what is quick and what is a long build, and what needs a real screen reader by a person. Started 10:12 in chat `cfa9316f` (12/14).
  - **After Bea's ruling:** if the fix set is quick, results back within about two days. A longer build can take longer; the audit says which it is. Bea rules; bring Kim only a really risky call.

## Waiting for a start gate

`V3-TO-V4-MIGRATION-PATHWAY-1`, `AskKim/staging` `plans/workorder-v3-to-v4-migration-pathway.yaml` (rows M1 to M6). My name is on it as `wanted_by` (staging `fdbf258`). Kim said 09:34: not now, the database is not ready; **remind Kim when the V4 tag is close** and she will open it to me then.

## Tracked elsewhere, not on this open list

- **With Bea:** the three wording calls W1-W3 from `COUNTS-AFTER-STRESS-1`; the T1 new keeper sentence (`Animal Transfer File: ...`, code `2e7016c`); the test-weight cuts.
- **With Bo or Bea:** the S1 row call on `plans/handoff-opfs-sahpool-hardening.yaml`, carried by that work order.
- **With Kim:** the card text pick at 390 px (A, B, C or D), the three import choices, the Windows 11 run, the `engine` and `starter` repos, and the ending-rule clash.
- **Running in my chats, 10:12 Central:** Beam `TEST-WEIGHT-CUT-PREP-1`; chat `95d1706f` `HALF-WRITE-NOTICE-1`; chat `cfa9316f` `A11Y-DEEP-AUDIT-1`. Next T1 slice for the 12/14 chat after the audit or a free chat: HANDOFF-7.
