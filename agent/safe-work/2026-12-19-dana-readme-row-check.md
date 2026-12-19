SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# README row check — `AskKim/buffy` `README.md`, Pages section

**Last-Edited Timestamp:** 2026-12-19
**Job:** safe-work shape 10, one README table. No file was edited. This note is the list.
**Base:** `AskKim/buffy` main `510856f` (`docs: archive 47 findings pages from A3-5 in AskKim/buffy (Batch 8)`), read 2026-12-19 13:05 CST.

## What was checked

The `## Pages` section of `README.md`, lines 20 to 39. It holds **17 rows** (`- ` lines, lines 22 to 37 and 39) and **24 backticked paths ending `.md`**. Each path was tested against the folder with `os.path.exists` and `ls`.

The Pages list is a curated map, not an index. So "extra" below means a page that a new reader needs and cannot reach from this section, not every file on disk.

## Missing — the path does not exist (5)

- `README.md:35` — `-notes.md`. The row reads "`audits/windows-wrapper-fresh-eyes-2026-12-15-audit.md` and `-notes.md`". The real second file is `audits/windows-wrapper-fresh-eyes-2026-12-15-notes.md` (no `audit-`). **This row is wrong and a reader cannot follow it.**
- `README.md:26` — `docs/agent/team/CROSS_TALK_FINDINGS.md`. **Not a break.** The row says "moved from" and the real page `agent/CROSS_TALK_FINDINGS.md` exists.
- `README.md:27` — `docs/agent/HELP_DOC_MEANINGS.md`. **Not a break.** Same "moved from" wording; `agent/HELP_DOC_MEANINGS.md` exists.
- `README.md:29` — `docs/agent/state/IDLE_WORK.md`. **Not a break.** Named as "the retired A3-5" page; `agent/IDLE_WORK_SHAPES.md` exists.
- `README.md:30` — `docs/agent/rules/OFF_HOURS.md`. **Not a break.** Same retired-page wording; `agent/TOKEN_FREE_WORK.md` exists.

So 19 of 24 paths exist, 4 of the 5 that do not are deliberate old paths, and **1 row is broken**.

## Extra — a page the section does not reach (1 that matters today)

- `agent/SAFE_WORK.md` has no row. It is today's live work list (Bea, 2026-12-19, at Kim's word) and a new teammate is sent to it. No line in the Pages section names it.

The other live `agent/` pages with no row are `START_FAST.md`, `START_AS_A_NEW_ASSISTANT.md`, `TIMINGS.md`, `WORKING_TOGETHER.md`, `HOUSEKEEPING.md`, `AGENT_CHURN.md`, `NEEDS_CLARITY.md`, `RECAP.md`, `STATE_PAGES.md`, `MEMORY_AND_JUDGEMENT.md`, `PHONE_TEST_LIST.md` and `WHAT_AN_ASSISTANT_CAN_DO.md`. `agent/MOVED_FROM_A3_5.md` is the map for moved pages, so these may be deliberate: the Pages section lists pages, and the reading order lives in `START_FAST.md`. Only `SAFE_WORK.md` is named as a gap because a teammate is sent there directly.

## Wrong — right page, out-of-date description (1)

- `README.md:32` — `agent/chat-with-buffy-guidance.md` is described as "how Bea, Bo and Casey talk with Kim". Dana joined the team on 2026-12-19 (`agent/per-assistant/dana/`), so the list is short by one name. Same gap at `README.md:45`: "Every assistant (bo, bea, casey) may add and edit pages here". That line is outside the Pages section and is only noted here, not counted as a row.

## Not changed

No row was edited. The one broken row is line 35 and the one stale name list is line 45; both are a one-line fix for whoever owns the README. `README.md` has no per-file owner, so it is Bea's call or Kim's.
