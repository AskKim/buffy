SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# Open-rows census — the queue page says there is no queue

**Last-Edited Timestamp:** 2026-12-19
**Job:** safe-work shape 6, open-rows census of the page the repo names as the queue, `AskKim/A3-5` `docs/agent/state/REMAINING_WORK.md`. No page was edited.
**Base:** `AskKim/A3-5` main `704ea492e`, `AskKim/staging` main `05cf7a4`, read 2026-12-19 15:45 CST.

## The finding in one line

`docs/agent/state/REMAINING_WORK.md` on main `704ea492e` says the queue is empty — "**0 open plan files, 0 open rows (0 `[DONE]`, 0 `[OWNER]`), 0 claimed, 0 quiet** of 0 plan files in the folder" — while the real ledger, `AskKim/staging` `plans/` on `05cf7a4`, holds **17 plan files with 82 open rows**. The page still names `docs/plans/*.yaml` as the ledger; that folder now holds only a `README.md`, a `claims/` folder and `suggestions-backlog.md`.

## How it happened

- `eb603cd61` (2026-12-19 19:13 UTC, "chore(plans): move 17 open plans out of A3-5") moved the plans and regenerated this page with no plan folder to read, so every generated count went to 0.
- `352d7a26a` (later the same day, "docs(plans): close the plans move with the staging note") added the staging note to four files: `docs/agent/rules/WORK_ORDER_PROTOCOL.md`, `docs/plans/README.md`, `docs/agent/team/wire/bo.md` and the wire index. It did **not** touch `docs/agent/state/REMAINING_WORK.md`.
- So the one page that answers "what is actually left" is the one page the move left behind. Its sections 1-3 are generated and say the queue is empty. Its section 8 still carries the 2026-12-12 survey of eleven plans and 38 open rows, taken on tree `59e871cb`, which is the only census a reader finds on the page.
- The page never uses the word "staging" (checked: `grep -n -i staging docs/agent/state/REMAINING_WORK.md` finds no line), so a reader on this page has no path to the plans at all.

## The census, per plan

Read from `AskKim/staging` `plans/*.yaml` at `05cf7a4`. Markers counted with `grep -o '\[TODO\]'`, `'\[DONE\]'`, `'\[OWNER\]'`, `'\[WIP\]'` on each file.

| Plan file (staging) | `[TODO]` open | `[DONE]` | `[OWNER]` | Target release |
| --- | --- | --- | --- | --- |
| `workorder-after-tag-tidy.yaml` | 29 | 0 | 0 | none stated (every row waits on the V3 tag) |
| `workorder-network-gain-loss-1.yaml` | 2 | 51 | 0 | `v0.1.0-alpha.3` |
| `workorder-test-signals-and-fixtures.yaml` | 2 | 25 | 0 | `v0.1.0-alpha.3` |
| `workorder-browser-libs-audit-size-and-c4.yaml` | 2 | 8 | 1 | `v0.1.0-alpha.3` |
| `workorder-spaghetti-shape-residuals.yaml` | 4 | 3 | 0 | `v0.1.0-alpha.3` |
| `workorder-mvp-transfer-importers-and-photos.yaml` | 3 | 0 | 0 | `v0.1.0-alpha.3` |
| `workorder-windows-installer.yaml` | 6 | 10 | 1 | none stated |
| `workorder-agent-struggle-ledger.yaml` | 1 | 9 | 0 | `v0.1.0-alpha.3` |
| `workorder-android-sign-in-return.yaml` | 1 | 6 | 0 | none stated |
| `workorder-durable-backup-now-1.yaml` | 1 | 2 | 0 | `v0.1.0-alpha.3` |
| `workorder-unreachable-screens.yaml` | 1 | 8 | 0 | `v0.1.0-alpha.3` |
| `handoff-v4-engine-extraction.yaml` | 9 | 1 | 0 | `v0.1.0-alpha.4 or later` |
| `handoff-v4-post-extraction-launch-readiness.yaml` | 9 | 6 | 8 | `v0.1.0-alpha.4 or later` |
| `handoff-v4-barrel-and-import-cleanup.yaml` | 7 | 2 | 0 | `v0.1.0-alpha.4 or later` |
| `handoff-opfs-sahpool-hardening.yaml` | 3 | 3 | 0 | `v0.1.0-alpha.4 or later` |
| `handoff-v4-boot-lock-shims-and-cutover.yaml` | 1 | 5 | 2 | `v0.1.0-alpha.4 or later` |
| `handoff-v4-package-shell-and-gate-split.yaml` | 1 | 7 | 0 | `v0.1.0-alpha.4 or later` |
| **17 files** | **82** | **146** | **12** | |

Totals: **82 open `[TODO]` rows, 146 `[DONE]`, 12 `[OWNER]` (waiting on Kim), 0 `[WIP]`, 0 claims.** No plan file carries a `claimed_by:` line, and `docs/plans/claims/` holds only its `README.md`, so the "0 claimed, 0 quiet" half of the page is still true. `grep -ho '\[\(TODO\|WIP\|DONE\|OWNER\)\]' plans/*.yaml` gives the same totals: 82 `[TODO]`, 146 `[DONE]`, 12 `[OWNER]`.

## By area and by gate

| Area | Files | Open rows | Done | Owner |
| --- | --- | --- | --- | --- |
| `workorder-*` (run-sized slices) | 11 | 52 | 122 | 2 |
| `handoff-*` (campaigns) | 6 | 30 | 24 | 10 |

| Gate (from `target_release:`) | Files | Open rows |
| --- | --- | --- |
| `v0.1.0-alpha.3` (can start now unless a row's own blocker says otherwise) | 8 | 16 |
| `v0.1.0-alpha.4 or later` (post-release) | 6 | 30 |
| No `target_release:` (after-tag tidy and two older slices) | 3 | 36 |

The biggest single block is `workorder-after-tag-tidy.yaml` with 29 open rows and nothing done: 26 of them are Phase A and Phase B rows and 3 are gate or first-after-tag rows, and every one waits on the V3 tag. The second biggest block is the three post-release handoffs at 30 rows, `handoff-v4-engine-extraction` and `handoff-v4-post-extraction-launch-readiness` alone.

## Two smaller breaks on the same page

1. **How to take work is half wrong.** The page says "claim it with `npm run plans:claim -- claim --plan <plan> --mine <label>`" and "the plan file wins". The command still works, because `scripts/lib/plans-root.ts` resolves `PLANS_ROOT`, then `../staging/plans`, then `docs/plans`, so a checkout with a staging sibling reads the right folder. But a reader of this page is never told the plans are in staging, so the command looks like it reads an empty folder.
2. **A row points at a moved path.** `workorder-after-tag-tidy.yaml` carries `DOC-REACHABILITY-1`, whose row asks to link "the five `docs/plans/v4-engine-prep-set-*-of-5-*.md` plans from the REMAINING_WORK caveat". Those five files are now in `AskKim/staging` `plans/`, so the row as written points at a path in A3-5 that no longer exists. It is a stale row in the plan, not on this page.

## What the fix needs

Regenerating the page is one command with a staging sibling present:

```bash
# in an A3-5 checkout with AskKim/staging cloned beside it, or:
PLANS_ROOT=/path/to/staging/plans npm run plans:index -- --write
npm run plans:index -- --check   # verify:remaining-work must pass after it
```

That is an A3-5 landing, and I have no keys. It is small enough for a packet if Bea wants one. Two things make it more than a regeneration:
- The page's own prose in PART 1 still says `docs/plans/*.yaml` is the ledger. Fixing only the generated block leaves the prose pointing at an empty folder.
- Section 8's 2026-12-12 survey is the only census on the page, and this file is now the newer one. Either the survey line says it is history, or this table is the page's census.

**Nothing edited. This file is the record.**
