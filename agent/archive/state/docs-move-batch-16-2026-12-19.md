SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# State — docs move batch 16, 2026-12-19

**Last-Edited Timestamp:** 2026-12-19

**Job:** Next no-reader state-page move out of `AskKim/A3-5` `docs/agent/state/` into `AskKim/buffy` `agent/archive/state/`.
**Tool:** `scripts/move-no-reader-docs.ts` (`move-no-reader-docs.ts`), run with `--limit 50 --date 2026-12-19`.
**Counts:** 50 moved, 72 skipped (all protected, 0 unknown).

## Skipped pages and reasons

- 50 already in AskKim/buffy map (Batch 14 and 15 targets already exist in buffy).
- 4 anchored in `src/domain/humanAttentionRegister.ts`.
- 1 read by test `src/domain/__tests__/windowsShellUpdater.test.ts`.
- 8 read by a rule: 1 each in `AGENTS.md`, `docs/agent/rules/ARCHITECTURE_PASS.md`, `docs/agent/rules/DOC_INDEX_ROWS.md`, `docs/agent/rules/MEASURING.md`, `docs/agent/rules/NIGHTLY_UPKEEP.md`, `docs/agent/rules/ORPHAN_DOCS_AND_RETIRED_WAKE_CARDS.md`, `docs/agent/rules/OWNER_REGISTER_DIGEST.md`, `docs/agent/rules/WEEKLY_DOC_SWEEP.md`.
- 4 read by a check: `scripts/verify-poll-list.ts`, `scripts/verify-live-docs.ts`, `scripts/verify-keep-off-modules.ts`, `scripts/post-git-merge.sh`.
- 1 listed in `docs/agent/LIVE_DOCS.txt`.
- 1 handoff page (`job-13-qr-handoff-2026-12-16.md`).
- 3 changed in the last hour and look live (`readiness-base-audit-2026-12-15.md`, `tag-at-a-glance-2026-12-16.md`, `findings-needs-2026-12-18.md`).

The full skipped list with each page and its tool reason is the batch run output; the tool's skip list is the reason recorded.
