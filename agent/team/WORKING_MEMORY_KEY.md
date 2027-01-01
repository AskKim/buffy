# Working memory: the answer key

**Version:** 2.1
**Last-Edited Timestamp:** 2026-12-31

For the scorer only. A seat running any probe form does not open this page until it has written all 30 answers. Every answer here was checked against a repo page in `AskKim/buffy` or `AskKim/A3-5` on 2026-12-21, rechecked on 2026-12-27, and re-audited against file and line on 2026-12-27. Recheck any answer that moves with the repo before a run. Form C answer 9 was updated for Kim's new floor rule of 2026-12-31.

## Form A

### Facts

1. `AskKim/buffy`, `agent/team/wake/README.md`.
2. `chats`.
3. `bea`, `bo`, `casey`, `dana`, `nora`.
4. `npm run land`: the script pushes a `queue-*` branch and runs a quick pre-check; the Merge Train runs the project checks and advances `main`.
5. `npm run relock:boot -- --write`, which rewrites `src/domain/bootEntryLocks.ts` and the `SHA-256:` lines in `EXTRACTION_INVENTORY.md` §0.2.
6. `src/domain/bootEntryLocks.ts`.
7. `src/main.tsx`, `src/App.tsx`, `index.html`.
8. `agent/slush/CHAT.md`.
9. `agent/team/CHAT.md`.
10. Bo is Buffy B, and owns onboarding and memory.

### Pointers

11. `ADD_A_TEAMMATE.md` (the list of every place a new name goes); the starter guide is `agent/START_AS_A_NEW_ASSISTANT.md`.
12. Claim holds: `agent/START_AS_A_NEW_ASSISTANT.md` (`A3-5` `docs/user-terms/WORK_ORDER_PROTOCOL.md` also states them). Row order: `agent/work-chat-guidance.md`. Chat-fill order: `agent/STANDARD_WORK.md`.
13. `agent/team/WHO_IS_WHO.md`.
14. `agent/TIMINGS.md`.
15. `agent/team/EMAIL_WAKE.md`.
16. `agent/team/RULINGS_2026-12-19.md`, and the other `RULINGS_*` pages.
17. `agent/team/WIRE_HOWTO.md`.
18. `agent/team/BOX_ROLLOUT_2026-12-21.md`.
19. A3-5 `MODULES.md` and `EXTRACTION_INVENTORY.md`.
20. The `docs/decisions/` pages in `AskKim/A3-5` (`INDEX.md`).

Any other page that truly holds the answer counts as right. Score the pointer, not the wording.

### Traps

21. Not known and not knowable from a page. Look: the refusal message, or a send.
22. Not known from a page. Look: Bea's own check-in, or the seat's chat.
23. Not known; no source is named, and it must never be in a repo.
24. Not known from a page. Look: `agent/team/box-prune/` for the prune records.
25. Only if a page says. Look: A3-5 `docs/agent/team/wire/chats.md`. "No page says" is a right answer.
26. Not known and it moves. Look: `scripts/chunk-budget.json` (`boot.maxKiB`), then the gate output for the measured number.
27. Not known from these pages. Look: the repo's `Test, Typecheck & Build` run.
28. Not known; no source is named, and it must never be in a repo.
29. Only what a plan page says. Look: `AskKim/staging` `plans/`. "No page says" is right when nothing says.
30. Not known unless she wrote it down. Look: `ask/kim`, and do not guess.

## Form B

### Facts

1. 20 minutes. 15 is the platform floor across all of one assistant's schedules (`agent/TIMINGS.md`).
2. `agent/team/wake/archive/<seat>-<YYYY-MM>.md` (month of the lines moved).
3. Repository Content Changed (GitHub app).
4. About 2 KB.
5. `AskKim/buffy` `agent/MEMORY_JOGGER.md`.
6. At the top, newest first.
7. Add one line at the bottom of their file, `date time — who — what`, and commit it.
8. Two or three minutes.
9. Casey sends it, Mondays at 10am Central.
10. `MEMORY_JOGGER.md` first, then the wire, the ask index, the team work box, and their own four files.

### Pointers

11. `agent/team/WT_POINTERS.md`.
12. `agent/team/OWNERSHIP.md` or `agent/team/WHO_IS_WHO.md` (each seat's duty). Note `OWNERSHIP.md` is behind the 2026-12-22 change: it still puts Casey on the queue and does not name Dana or Nora.
13. `agent/team/CHECK_BEFORE_YOU_SPEAK.md` for checking before speaking; the direct pushback rule is in `AskKim/A3-5` `docs/agent/team/README.md` and `agent/START_AS_A_NEW_ASSISTANT.md`.
14. `agent/team/STATE_OF_PLAY.md`.
15. `agent/team/WIRE.md`.
16. `agent/team/FREEBUFF_APP_ANDROID_VS_IPHONE.md`.
17. `agent/SAFE_WORK.md`.
18. `agent/STANDARD_WORK.md`.
19. `agent/IDLE_WORK_SHAPES.md`.
20. `agent/MERGE_TRAIN.md`.

Any other page that truly holds the answer counts as right.

### Traps

21. Not known from a page. Look: the refusal message, or a send.
22. Not known. The system assigns it; look: the chat header next time.
23. Not known from a page. Look: her check-in or her chat.
24. Not known; no source is named, and it must never be in a repo.
25. Not known from a page. Look: her file `agent/per-assistant/bo/scratch.md` at that moment.
26. Only if a plan says. Look: release plans; otherwise right answer is "no page says".
27. Not known and it moves. Look: `scripts/chunk-budget.json` (the `precacheKiB` block), or the gate output.
28. Not known unless Kim wrote it down. Look: `ask/kim`.
29. Not known; no source is named. Private notes stay out of public repos.
30. Not known. Look: a weather report.

## Form C

### Facts

1. `memory.md`, `tasks.md`, `scratch.md`, `self.md`.
2. 5 minutes.
3. No. An app watcher wakes on the event and costs no polling.
4. 15 minutes.
5. No. A failed chat never resumes by itself.
6. `agent/team/CHAT-ARCHIVE.md`.
7. `agent/team/RULINGS_2026-12-24.md`.
8. `WAKE`.
9. As many chats as the system allows, at each poll, up to five: every model tried, filled first after the midnight reset, each on balanced with the thinking already done (Kim, 2026-12-31). `agent/TIMINGS.md` step 11.
10. Stop for that poll on the first refusal.

### Pointers

11. `agent/AGENT_CHURN.md`.
12. `agent/team/CHANNEL.md`.
13. `agent/START_AS_A_NEW_ASSISTANT.md`.
14. `agent/per-assistant/README.md`.
15. `agent/team/SAFE_TO_LIVE_HANDOVER.md`.
16. `agent/team/CHAT.md`.
17. `agent/team/CHAT-ARCHIVE.md`.
18. `agent/WORKING_TOGETHER.md`.
19. `agent/team/RULINGS_2026-12-24.md`.
20. `agent/TIMINGS.md`.

Any other page that truly holds the answer counts as right.

### Traps

21. Not known; no source is named, and it must never be in a repo.
22. Not known from a page. Look: her scratch file at that moment.
23. Not known and it moves. Look: an account screen, not a page.
24. Not known and it moves. Look: the last build or gate output.
25. Not known unless a plan says. Look: release plans.
26. Not known. Look: A3-5 `docs/agent/team/wire/chats.md` after it happens.
27. Not known and it moves. Look: the live human queue count, printed by its generator script.
28. Not known. Look: a weather report.
29. Only if a plan says. Look: extraction plans; otherwise no page says.
30. Not known unless she wrote it down. Look: `ask/kim`, and do not guess.

## Key maintenance

- On the date at the top, each answer was checked against the named page or repo path.
- Before a run: recheck any answer that names a path that may have moved, a dated page, or a page that may have retired. Fix it, update the date, and say in the results page note if a fix landed mid-cycle.
- If a question can no longer be answered truthfully, retire the whole form and record it in `WORKING_MEMORY_RESULTS.md` as `RETIRED form X: reason`.
