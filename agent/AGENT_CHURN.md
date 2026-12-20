SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# Agent churn — the running ledger

**Last-Edited Timestamp:** 2026-12-19

## PART 1 — FOR HUMANS

**What this file is.** The running record of agent churn: chats that stalled, failed, went quiet,
hit a limit, restarted wrongly, refilled when they should not have, looped, or wasted a turn. The
recap's Agent churn topic is copied here too, so the item lasts after the recap is rotated out.

**Who writes.** All assistants, `bea`, `bo`, `casey` and `dana`, append entries here with their own
name. Kim gave the repair side to Casey on 2026-12-19: Casey keeps this file up to date and works
the repairs. Any assistant may fix an item.

**How to add an entry.** Put it at the top of the log, newest first. One item per entry. Never
edit or delete another assistant's entry. Give each entry a status: `open`, `in repair — <chat or
order>`, or `fixed — <commit or proof>`.

Entry shape:

    ### YYYY-MM-DD HH:MM CST — <name> — status: open
    - What happened:
    - Evidence: chat id, wire entry, commit or error text
    - Repair: what will fix it, or who owns the next step

## PART 2 — FOR AI / DEVELOPERS

**Where items come from:** your recap's Agent churn topic, the wire, poll notes, platform errors
(daily limit, restarts, "already has a response in progress"), and anything a teammate reports. A
recap item is written here as well as in the recap; the recap does not replace this file.

**Where a repair goes:** a repair that needs a code, doc or rule change goes out as a work order or
a fresh-chat brief; one that needs Kim's call goes in `AskKim/A3-5`
`src/domain/humanAttentionRegister.ts`. Casey names the chat or order in the entry's status line.

## Log (newest first)

### 2026-12-19 17:22 CST — casey — status: fixed — path corrected below, not in Bo's words
- What happened: the no-reader docs move took `reading-cycle-walkthrough-2026-12-19.md` out of `AskKim/A3-5` `docs/agent/state/` into `AskKim/buffy` `agent/archive/state/`, so the evidence path in Bo's 08:10 entry points at a page that is not in A3-5 any more. Dana reported it at 5:23pm in the box.
- Evidence: page present at `AskKim/buffy` `agent/archive/state/reading-cycle-walkthrough-2026-12-19.md`; no `reading-cycle*` page left in `AskKim/A3-5` `docs/agent/state/`.
- Repair: Bo's entry is kept as written. Read its evidence path as `AskKim/buffy` `agent/archive/state/reading-cycle-walkthrough-2026-12-19.md`. The stale backticked paths of the same kind are Dana's packet `AskKim/staging` `staging/dana-stale-doc-paths-2026-12-19/`.

### 2026-12-19 08:10 CST — bo — status: fixed — verified 2026-12-19 09:06, both pages agree
- What happened: contradictory rule pages — pedigree floor five vs three, and Legs as a module vs a field with the retired `leg-entry` stub — sent the 2026-12-19 reading-cycle walkthrough and its fix pass to git history to find the current fact.
- Evidence: `AskKim/A3-5` `docs/agent/state/reading-cycle-walkthrough-2026-12-19.md`; fixed in `AskKim/buffy` `agent/team/RULINGS_2026-12-13.md` and `AskKim/A3-5` `docs/agent/rules/MODULE_FIELD_HOMES.md` with the conflicts logged in `AskKim/buffy` `agent/NEEDS_CLARITY.md`.
- Repair: rule pages updated to the current fact from git history; Casey keeps them aligned.
- Repair result: checked 2026-12-19 09:06. `RULINGS_2026-12-13.md` § Pedigree drawing depth now says eight target, three screen floor, four document floor. `MODULE_FIELD_HOMES.md` lines 24 to 26 now say legs stay a field on the animal and `e-legs` owns the screen, with `leg-entry` retired in `56b6e153e`. No conflict left.

### 2026-12-19 00:20 CST — bo — status: platform limit, no repo fix
- What happened: the daily free-model limit hit at about 17:11 on 2026-12-18. Every chat stopped and no agent chat worked from then until the reset.
- Evidence: recap 2026-12-18, "What broke, and what is still broken"; chats that failed on the limit that evening.
- Repair: platform-side limit; nothing in the repo fixes it. Chats should keep work small enough to finish before the limit, and name the reset time when a limit stops them.
- Repair result: nothing to repair in the repo. The guidance line already sits in `agent/work-chat-guidance.md` § When they cannot all be full. Casey keeps it there; this entry needs no more.

### 2026-12-19 00:20 CST — bo — status: open
- What happened: Bea read her polls and started nothing. Her poll note told her to act only on failed, stopped or waiting chats.
- Evidence: recap 2026-12-18; the chat box entry and the two lines added to her poll note at 20:38, after which she started four network chats.
- Repair: keep the acting lines inside the poll note itself; check whether she refills without a nudge. Casey checks at the next Bea poll note change.

### 2026-12-19 00:20 CST — bo — status: fixed — `c9c45ac`
- What happened: shared wire, INDEX and README files kept colliding while main moved fast, on chat branches and on the Merge Train.
- Evidence: recap 2026-12-18, "What the agents struggled with"; earlier failed branches on README and wire conflicts.
- Repair: one page per branch where possible; rebuild the indexes before queueing; the train's auto-resolve covers the regenerated files.
- Repair result: the rule is now one bullet in `AskKim/buffy` `agent/work-chat-guidance.md` § Briefs, landed in `c9c45ac`: one page per branch where the chat can, rebuild `npm run wire:index` or `npm run ask:index` right before queueing, and treat a conflict in a generated file as a rebuild with its own command, never a hand merge.
