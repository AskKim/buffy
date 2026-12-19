SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# State — docs move batch 19, 2026-12-19

**Last-Edited Timestamp:** 2026-12-19

**Job:** Next no-reader state-page move out of `AskKim/A3-5` `docs/agent/state/` into `AskKim/buffy` `agent/archive/state/`.
**Tool:** `scripts/move-no-reader-docs.ts` (`move-no-reader-docs.ts`), run with `--limit 50 --date 2026-12-19` on fresh `origin/main` `86384190d`.
**Batch number:** 19. `agent/MOVED_FROM_A3_5.md` already held Batch 17 (50 rows) and Batch 18 (20 rows) above Batch 16, so the next free number was 19.
**Counts:** 2 moved, 67 skipped (all protected, 0 unknown).

## Moved pages

- `docs/agent/state/refuse-old-and-foreign-backups-2026-12-19.md` -> `agent/archive/state/refuse-old-and-foreign-backups-2026-12-19.md`.
- `docs/agent/state/restore-drop-list-long-1-2026-12-19.md` -> `agent/archive/state/restore-drop-list-long-1-2026-12-19.md`.

Both pages were changed in commit `4887e1827` at 21:28 UTC and were moved after their one-hour live window passed. Their rows were removed from `docs/README.md` and `docs/agent/README.md`; no relative Markdown link in A3-5 still points at them.

## Skipped pages and reasons

- 27 changed in the last hour and look live (commit `79e8c0150`).
- 19 already in the AskKim/buffy map (Batch 18 targets already exist in buffy).
- 4 anchored in `src/domain/humanAttentionRegister.ts`.
- 8 read by a rule: `AGENTS.md`, `docs/agent/rules/ARCHITECTURE_PASS.md`, `docs/agent/rules/DOC_INDEX_ROWS.md`, `docs/agent/rules/MEASURING.md`, `docs/agent/rules/NIGHTLY_UPKEEP.md`, `docs/agent/rules/ORPHAN_DOCS_AND_RETIRED_WAKE_CARDS.md`, `docs/agent/rules/OWNER_REGISTER_DIGEST.md`, `docs/agent/rules/WEEKLY_DOC_SWEEP.md`.
- 5 read by a check: `scripts/verify-poll-list.ts`, `scripts/verify-keep-off-modules.ts`, `scripts/post-git-merge.sh`, and `scripts/verify-live-docs.ts` (2 pages).
- 1 read by test `src/domain/__tests__/windowsShellUpdater.test.ts`.
- 1 listed in `docs/agent/LIVE_DOCS.txt`.
- 2 handoff pages (`job-13-qr-handoff-2026-12-16.md`, `two-device-handoff-2026-12-19.md`).

The full skipped list with each page and its tool reason is the batch run output; the tool's skip list is the reason recorded.
