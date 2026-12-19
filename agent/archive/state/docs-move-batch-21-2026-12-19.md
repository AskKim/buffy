SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# State — docs move batch 21, 2026-12-19

**Last-Edited Timestamp:** 2026-12-19

**Job:** Next no-reader state-page move out of `AskKim/A3-5` `docs/agent/state/` into `AskKim/buffy` `agent/archive/state/`.
**Tool:** `scripts/move-no-reader-docs.ts` (`move-no-reader-docs.ts`), run with `--limit 50 --date 2026-12-19` on fresh `origin/main` `a5fcd82a1`, against buffy `main` `d51e914`.
**Batch number:** 21. `agent/MOVED_FROM_A3_5.md` already held Batch 20 (20 rows, the renumbered duplicate-state rows), and `agent/archive/state/` held records through `docs-move-batch-19-2026-12-19.md`; no batch-21 file existed, so the next free number was 21. A concurrent run took Batch 20 while this run was starting, so this run moved up to 21.
**Counts:** 0 moved, 43 skipped (all protected, 0 unknown). Exit code 0.

## Moved pages

None. Every direct `docs/agent/state/*.md` page is protected, already in the buffy map, or changed in the last hour. The direct state tree is nearly picked over.

## Skipped pages and reasons

- 2 changed in the last hour and look live (commit `f07d1cd88`, 22:23 UTC): `readiness-base-audit-2026-12-15.md` (also a Batch 20 map row) and `findings-needs-2026-12-18.md`.
- 20 already in the AskKim/buffy map (Batch 20 rows): `dd-restore-1-2026-12-16.md`, the two `network-gain-loss-1-*-2026-12-19.md` pages, the three `plan-reconcile-*-2026-12-19.md` pages, `pre-birth-date-doors-2026-12-19.md`, the three `reading-cycle-*-2026-12-19.md` pages, the two `recurring-job-offload-*-2026-12-19.md` pages, `red-main-animal-editor-tests-2026-12-19.md`, `sample-parent-reminder-1-2026-12-19.md`, `simulate-errors-1-2026-12-19.md`, `species-age-bounds-1-2026-12-19.md`, the two `tab-close-*-2026-12-19.md` pages, and the two `windows-installer-*-2026-12-19.md` pages.
- 4 anchored in `src/domain/humanAttentionRegister.ts`.
- 8 read by a rule: `AGENTS.md`, `docs/agent/rules/ARCHITECTURE_PASS.md`, `docs/agent/rules/DOC_INDEX_ROWS.md`, `docs/agent/rules/MEASURING.md`, `docs/agent/rules/NIGHTLY_UPKEEP.md`, `docs/agent/rules/ORPHAN_DOCS_AND_RETIRED_WAKE_CARDS.md`, `docs/agent/rules/OWNER_REGISTER_DIGEST.md`, `docs/agent/rules/WEEKLY_DOC_SWEEP.md`.
- 5 read by a check: `scripts/verify-poll-list.ts`, `scripts/verify-keep-off-modules.ts`, `scripts/post-git-merge.sh`, and `scripts/verify-live-docs.ts` (2 pages).
- 1 read by test `src/domain/__tests__/windowsShellUpdater.test.ts`.
- 1 listed in `docs/agent/LIVE_DOCS.txt`.
- 2 handoff pages (`job-13-qr-handoff-2026-12-16.md`, `two-device-handoff-2026-12-19.md`).

The full skipped list with each page and its tool reason is the batch run output; the tool's skip list is the reason recorded.
