SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# Counting the house — Markdown pages in `AskKim/buffy`

**Last-Edited Timestamp:** 2026-12-19
**Job:** safe-work shape 15, one folder count from commands I ran.
**Base:** `AskKim/buffy` main `8ed0742` (`chore: remove temporary Batch 9 state sync workflow`), tracked files only, read 2026-12-19 13:22 CST.

## The number

**349 tracked `.md` pages** at `8ed0742`.

Counted with:

    git ls-files '*.md' | wc -l

by top folder:

    git ls-files '*.md' | awk -F/ 'NF==1{print "(root)"} NF>1{print $1}' | sort | uniq -c | sort -rn

| Folder | Pages |
| --- | ---: |
| `agent/` | 262 |
| `archive/` | 25 |
| `audits/` | 20 |
| `specs/` | 15 |
| repo root | 10 |
| `plans/` | 9 |
| `ideas/` | 4 |
| `fixtures/` | 4 |
| **Total** | **349** |

## Inside `agent/` (262)

    git ls-files 'agent/*/*' | awk -F/ 'NF>2{print $2}' | sort | uniq -c | sort -rn

| Folder under `agent/` | Pages |
| --- | ---: |
| `archive/` | 198 |
| `per-assistant/` | 24 |
| `team/` | 10 |
| `how-i-am-treated/` | 5 |
| `safe-work/` | 4 |
| `team-portraits/` | 2 |
| `memory-map/` | 2 |
| top level of `agent/` | 17 |

Inside `agent/archive/` (198):

    git ls-files 'agent/archive/*' | awk -F/ 'NF>3{print $3} NF==3{print "(files)"}' | sort | uniq -c | sort -rn

- `state/` 100
- `findings/` 97
- 1 loose file at `agent/archive/` top level

## What the numbers say

- About three pages in five in this repo are the archived history under `agent/archive/` (198 of 349). The archive is the warehouse, not the reading list.
- The live working docs are small: 17 at the top of `agent/` and 10 in `agent/team/`.
- `agent/safe-work/` has 4 pages at this commit: Bea's list plus the three finished notes from Dana (shapes 1, 8, 3). A fifth, the shape 10 README check, was landing on top of `8ed0742` while this count ran, so a later count will show 5. The number is true at this base only.
- Duplicate file names exist only where a folder repeats by design: `README.md` in several folders, and `memory.md`, `scratch.md`, `self.md`, `tasks.md` once per teammate in `agent/per-assistant/`. No stray copy was found.

## How to get the same number

Run the commands above on the same commit (`git checkout 8ed0742`). On a later `main` the total will be higher, because the Batch 9 archive work is still landing.
