SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# Dead links and missing paths — the live pages of `AskKim/buffy`

**Last-Edited Timestamp:** 2026-12-19
**Job:** safe-work shape 4, one folder swept. No source page was edited. This note is the list.
**Base:** `AskKim/buffy` main `736532f` (`docs: archive 50 state pages from A3-5 in AskKim/buffy (Batch 15)`), read 2026-12-19 15:05 CST. Targets also tested against `AskKim/A3-5` main `0fe64bce2` and `AskKim/staging` main `7a4cf55`.

## Scope and method

Two sets: the repo root `*.md` pages and the top-level `agent/*.md` pages, 32 pages in all. Those are the pages a new teammate and a work chat are sent to. On each page two things were tested:

- every Markdown link `[text](target)`, resolved from the file's own folder;
- every backticked path starting `docs/...`, resolved against the repo root of `AskKim/buffy`, then `AskKim/A3-5`, then `AskKim/staging`.

`agent/MOVED_FROM_A3_5.md` was left out: by design it lists the old A3-5 path beside each new buffy path, so its old paths are the point of the page. It alone holds 449 of the raw hits. Placeholders (`<job>`, `<name>`, `*.md`) and globs were left out too.

## Result in one line

The 32 live pages hold **0 broken Markdown links** and **37 backticked `docs/...` paths that do not resolve**. Nine of the 37 are deliberate and are listed in E. The other **28 are real**, in three kinds:

- **19 name a page that now lives in `AskKim/buffy` at another path.** The docs migration moved the page and the prose did not follow.
- **4 name a page that is archived or staged.** The page moved to `agent/archive/` or to `AskKim/staging`.
- **2 name an A3-5 rules page without its `rules/` folder.**
- **3 name a page that is gone from every repo.**

(Twelve of the 19 are in one file, `agent/TIMINGS.md`.)

## A. A page that moved inside buffy, still named by its old path (19 occurrences, 10 pages)

Each left side is the file and line, each right side is where the page really is now.

- `agent/TIMINGS.md:21` — `docs/agent/team/CHANNEL.md` → `agent/team/CHANNEL.md`
- `agent/TIMINGS.md:22` — `docs/agent/team/CHANNEL.md` → `agent/team/CHANNEL.md`
- `agent/TIMINGS.md:23` — `docs/agent/team/CHANNEL.md` → `agent/team/CHANNEL.md`
- `agent/TIMINGS.md:25` — `docs/agent/team/CHANNEL.md` → `agent/team/CHANNEL.md`
- `agent/TIMINGS.md:50` — `docs/agent/team/CHANNEL.md` (twice on this line) → `agent/team/CHANNEL.md`
- `agent/TIMINGS.md:54` — `docs/agent/team/CHANNEL.md` → `agent/team/CHANNEL.md`
- `agent/TIMINGS.md:39` — `docs/agent/rules/WORKING_TOGETHER.md` → `agent/WORKING_TOGETHER.md`
- `agent/TIMINGS.md:54` — `docs/agent/rules/WORKING_TOGETHER.md` → `agent/WORKING_TOGETHER.md`
- `agent/TIMINGS.md:42` — `docs/agent/team/STATE_OF_PLAY.md` → `agent/team/STATE_OF_PLAY.md`
- `agent/TIMINGS.md:110` — `docs/agent/rules/RECAP.md` → `agent/RECAP.md`
- `agent/TIMINGS.md:111` — `docs/agent/rules/START_AS_A_NEW_ASSISTANT.md` → `agent/START_AS_A_NEW_ASSISTANT.md`
- `agent/CROSS_TALK_FINDINGS.md:23` — `docs/agent/team/WIRE.md` → `agent/team/WIRE.md`
- `agent/START_AS_A_NEW_ASSISTANT.md:161` — `docs/agent/team/WIRE.md` → `agent/team/WIRE.md`
- `agent/START_AS_A_NEW_ASSISTANT.md:190` — `docs/agent/memory-map/README.md` → `agent/memory-map/README.md`
- `agent/START_AS_A_NEW_ASSISTANT.md:191` — `docs/agent/memory-map/RESTORE_RETAINERS.md` → `agent/memory-map/RESTORE_RETAINERS.md`
- `agent/START_AS_A_NEW_ASSISTANT.md:195` — `docs/ARCHITECTURE_GUIDE.md` → repo root `ARCHITECTURE_GUIDE.md`
- `agent/START_FAST.md:77` — `docs/ARCHITECTURE_GUIDE.md` → repo root `ARCHITECTURE_GUIDE.md`
- `agent/RECAP_TEMPLATE.md:6` — `docs/agent/team/RECAP_TEMPLATE.md` → `agent/RECAP_TEMPLATE.md`

The ten pages behind them are `CHANNEL.md`, `WORKING_TOGETHER.md`, `STATE_OF_PLAY.md`, `RECAP.md`, `START_AS_A_NEW_ASSISTANT.md`, `WIRE.md`, `RECAP_TEMPLATE.md`, `memory-map/README.md`, `memory-map/RESTORE_RETAINERS.md` and `ARCHITECTURE_GUIDE.md`.

Most of these lines name the repo too (`AskKim/A3-5` then the path in backticks), so a reader is sent to a repo that no longer holds that page. `TIMINGS.md` carries 12 of the 19, and a teammate is told to follow it.

## B. A page that is archived or staged elsewhere (4 lines)

- `agent/HELP_DOC_MEANINGS.md:60` — `docs/agent/findings/ONE_THING_TWO_NAMES_2026-12-15.md` → now `agent/archive/findings/ONE_THING_TWO_NAMES_2026-12-15.md`
- `agent/PHONE_TEST_LIST.md:945` — `docs/agent/findings/TWO_TABS.md` → now `agent/archive/findings/TWO_TABS.md`
- `agent/HOUSEKEEPING.md:30` — `docs/plans/workorder-after-tag-tidy.yaml` → now `AskKim/staging` `plans/workorder-after-tag-tidy.yaml`
- `agent/HOUSEKEEPING.md:81` — `docs/plans/workorder-after-tag-tidy.yaml` → same

## C. A path that is short its `rules/` folder (2 lines)

Both pages still exist in `AskKim/A3-5`, one folder down from where the line says.

- `agent/PHONE_TEST_LIST.md:937` — `docs/agent/FRIEND_TEST_KIT.md` → the real file is `AskKim/A3-5` `docs/agent/rules/FRIEND_TEST_KIT.md`
- `agent/PHONE_TEST_LIST.md:1003` — `docs/agent/IOS_STORAGE_ROUTING.md` → the real file is `AskKim/A3-5` `docs/agent/rules/IOS_STORAGE_ROUTING.md`

## D. Gone from every repo (3 lines)

- `agent/IDLE_WORK_SHAPES.md:124` — `docs/agent/findings/NETWORK_GAIN_LOSS_2026-12-17.md`. Not in buffy, not in A3-5, not in staging, and not in the archive. The sentence says every defect becomes a standing case on that page "or the page that replaces it", and no replacement is named.
- `V3_SHIPPABLE_SURFACE.md:85` — `docs/plans/handoff-gemini-v3-essentials-hide.yaml`. Gone from all three repos; the paragraph still calls it "the work that closes that gap".
- `arba-breeds-and-varieties-2026.md:17` — `docs/plans/workorder-herd-hygiene-and-breeds.yaml`. Gone from all three repos; the line says row 6 was fed to it.

## E. Looked like breaks, and are not (9)

- `README.md:26`, `README.md:27`, `README.md:29`, `README.md:30` — the "moved from" and "retired" rows. Already read and ruled in `2026-12-19-dana-readme-row-check.md`: the old path is the wording, and the new page is named beside it.
- `agent/IDLE_WORK_SHAPES.md:5` and `agent/TOKEN_FREE_WORK.md:5` — the same deliberate old paths, naming the retired A3-5 pages these two pages replace.
- `agent/SAFE_WORK.md:20` — `docs/agent/rules/X.md` is an example, not a path.
- `WORKFLOW_DEPLOYMENT.md:125` — `docs/ARCHITECTURE.md` is the old value in a table whose Fix column is `ARCHITECTURE.md`. The comparison is the point.
- `WORKFLOW_DEPLOYMENT.md:145` — `docs/archive,node_modules` is a config value for `exclude-globs`.
- `WORKFLOW_DEPLOYMENT.md:142` — the only Markdown "link" that does not resolve is `x.svg` in `[![badge](x.svg)](https://y)`, inside backticks, as the example of the extractor bug the row describes.

## F. Recorded, not swept: the moved-in history pages

The 493 pages under `audits/`, `archive/` and `agent/archive/` carry **190 broken Markdown links**. 169 of the 190 targets still exist in `AskKim/A3-5` under the path the page meant before it moved, and 21 are gone from both repos:

| Folder | Broken links | Cause |
| --- | --- | --- |
| `audits/` | 168 | The pages lived in A3-5 `docs/audits/`. Their `../screenshots/...`, `./state/...`, `./V3_TAG.md` and `../src/...` links resolved inside `docs/`, and the screenshots and the code never moved. `audits/legacy/code-spaghetti-audit.md` alone holds 131, all pointing into `src/`. |
| `archive/` | 16 | `archive/agent/ARCHITECTURE_PASS_TEMPLATE.md` (14) plus 2 others, same cause, from A3-5 `docs/archive/`. |
| `agent/archive/` | 6 | Pages moved with a link to a sibling that was archived in a later batch. |

These are history pages, and an archive is where a reader expects an old path to be stale. No link was edited. If the team wants them clean, the two honest options are a rewrite pass that prefixes each target with its A3-5 path, or a one-line note at the top of each folder saying the links were relative to A3-5 `docs/`.

## G. What this means for a reader

A chat or a teammate told to follow `agent/TIMINGS.md`, `agent/START_AS_A_NEW_ASSISTANT.md` or `agent/START_FAST.md` is sent, by name, into `AskKim/A3-5` for pages that now live only in `AskKim/buffy`. The A3-5 checks cannot catch it: the paths sit in prose, and the migration tool does not rewrite backticked text in the pages it leaves behind.

## Not changed

No page was edited. Every item is a one-line path or wording change on a live rule or reference page, which belongs to Bea (the rule pages) and Bo (the reference pages). Say the word and I stage the 28 as one packet in `AskKim/staging` with find blocks and the four checks.

## How to check it again

Run this inside an `AskKim/buffy` clone with an `AskKim/A3-5` clone beside it:

    python3 ../scripts/chk.py

It prints one line per unresolved path, then a count by file. The rule it applies: a backticked `docs/...` path is a miss when it exists neither in the clone nor at `../A3-5/<path>`. It skips `agent/MOVED_FROM_A3_5.md`, which adds 449 more old paths by design.
