SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# Dead links and missing paths — the live pages of `agent/team/`

- **Shape:** 4, dead link and missing path sweep of one folder.
- **Folder swept:** `AskKim/buffy` `agent/team/`, 21 pages.
- **Measured on:** buffy `main` `7629ef0`, A3-5 `main` `8525bc1`, staging `main` `6b5a2e2` (2026-12-20 16:45 CST).
- **Nothing edited.** This note is the list.

## Scope and method

Two sets, on each of the 21 `agent/team/*.md` pages:

- every Markdown link `[text](target)`, resolved from the file's own folder;
- every backticked path starting `docs/`, `scripts/`, `src/` or `prompts/`, resolved against the
  repo root of `AskKim/buffy`, then `AskKim/A3-5`, then `AskKim/staging`.

Placeholders and globs (`<name>`, `*.md`) were left out. The script is `work/logs/links.mjs`;
one run prints the counts below.

## Result in one line

The 21 live pages hold **0 broken Markdown links** and **222 backticked paths that resolve in no
repo**. 214 of the 222 are history: they sit in `LANDED.md` (a landing log) and in the records and
snapshots that name a path on purpose. **8 are real**, and 7 of them are on one page the poll reads,
`agent/team/STATE_OF_PLAY.md`.

## A. Real breaks on a live page (8)

Each left side is the file and line, each right side is where the page really is now.

`agent/team/STATE_OF_PLAY.md`:

- `:32` — `docs/plans/workorder-mvp-transfer-importers-and-photos.yaml` → `AskKim/staging` `plans/workorder-mvp-transfer-importers-and-photos.yaml`
- `:33` — `docs/specs/ALPHA_TO_BETA_SPEC.md` → `AskKim/buffy` `specs/ALPHA_TO_BETA_SPEC.md`
- `:50` — `docs/agent/state/EVANS_XPEDX_FORMAT.md` → `AskKim/buffy` `agent/archive/state/EVANS_XPEDX_FORMAT.md`
- `:57` — `docs/agent/state/EVANS_XPEDX_FORMAT.md` → `AskKim/buffy` `agent/archive/state/EVANS_XPEDX_FORMAT.md`
- `:78` — `docs/agent/state/tag-gates-at-tip-2026-12-16.md` → `AskKim/buffy` `agent/archive/state/tag-gates-at-tip-2026-12-16.md`
- `:78` — `docs/agent/state/coverage-weak-spots-2026-12-17.md` → `AskKim/buffy` `agent/archive/state/coverage-weak-spots-2026-12-17.md`

`agent/team/RULINGS_2026-12-13.md`:

- `:52` — `docs/agent/state/FRIEND_READY_FLOOR.md` → `AskKim/buffy` `agent/FRIEND_READY_FLOOR.md`

`agent/team/no-reader-docs-plan.md`:

- `:15` — `docs/specs/` → `AskKim/buffy` `specs/`

Seven of the eight are the same failure: a page moved out of A3-5 `docs/` and the prose did not follow.
Line 32 of `STATE_OF_PLAY.md` is a little different: the work-order yaml now lives in staging, so the
A3-5 prefix is wrong as well as the folder.

## B. Counted, not broken: history and records (214)

These are correct as written and should stay. Listed so the next sweep does not count them again.

- `agent/team/LANDED.md` — 201 hits over the whole page. It is a log of landings; each path is where
  the thing lived on the day it landed. Its first section says so. Leave every path alone.
- `agent/team/RULINGS_2026-12-19.md` — 9 hits, lines 24 to 32. The ruling orders those files deleted
  (`adminPlanRunSummary.ts`, the seven plan scripts, `docs/plans/README.md`, `docs/plans/claims/`)
  and the deletion has happened. A ruling that names a removed file is a record, not a link.
- `agent/team/RULINGS_2026-12-13.md:49` — 1 hit. The same line says `scripts/verify-storage-stress.ts`
  "do not exist in `AskKim/A3-5` `scripts/` or `package.json`". The ruling names the gap on purpose.
- `agent/team/BOX_PRUNE_2026-12-20_1400.md:26` — 2 hits (`src/engine/storage/sqliteOpfsVfsAdapter.ts`,
  `src/engine/storage/README.md`). The page is a snapshot of the chat box at 1400. The adapter was
  renamed or removed since; the snapshot is still true of 1400.

## C. What to do with it

The eight in A are one small edit to three pages, and every one of them is read on a poll. One line per
hit, prefix and folder corrected, nothing else touched. `STATE_OF_PLAY.md` also gains a sentence: the
paths it lists are in two repos now, so it should say which prefix each one carries. If the team would
rather own that edit, drop this note and say so.

## D. One count for the next person

One command, run on the three commits above:

    node work/logs/links.mjs agent/team

It prints `pages=21`, `markdown links tested=4 broken=0`, and `backticked paths tested=654
broken=222`. A later sweep re-runs it and gets the same numbers until a page changes.
