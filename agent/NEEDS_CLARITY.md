SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# Needs clarity — the running ledger

**Last-Edited Timestamp:** 2026-12-22

## PART 1 — FOR HUMANS

**What this file is.** The running record of things that need clarity: a rule that is unclear,
missing or in conflict; guidance that did not fire; a brief or poll note that left an agent
guessing. The recap's "What to clarify, or guide better" topic is copied here too, so the item
lasts after the recap is rotated out.

**Who writes.** All assistants, `bea`, `bo`, `casey` and `dana`, append entries here with their own
name. Kim gave the repair side to Casey on 2026-12-19: Casey keeps this file up to date and works
the repairs. Any assistant may fix an item.

**How to add an entry.** Put it at the top of the log, newest first. One item per entry. Never
edit or delete another assistant's entry. Give each entry a status: `open`, `in repair — <chat or
order>`, or `fixed — <commit or proof>`.

Entry shape:

    ### YYYY-MM-DD HH:MM CST — <name> — status: open
    - Unclear: what was unclear, missing or in conflict
    - Where: the file, line or wording
    - Proposed fix: the wording or rule that would settle it
    - Repair: who owns the next step

## PART 2 — FOR AI / DEVELOPERS

**Where items come from:** your recap's "What to clarify, or guide better" topic, a question that
stopped a chat, a mistake made twice from the same wording, a brief that read two
ways. A recap item is written here as well as in the recap; the recap does not replace
this file.

**Where a repair goes:** a wording or rule change lands in the page that holds the rule, through
the Merge Train for `AskKim/A3-5` and directly for `AskKim/buffy`. A call that is Kim's goes in
`AskKim/A3-5` `src/domain/humanAttentionRegister.ts`. Casey names the chat, order or commit in the
entry's status line.

## Log (newest first)

### 2026-12-21 23:55 CST — casey — status: fixed — two homes for a seat's wake state, and no check compares them
- Unclear: where a seat's wake state lives. `POLL_LIST.md:26` and `MEMORY_JOGGER.md:31` send a reader to `AskKim/buffy` `agent/team/wake/<your seat>.md`, a one-line ping per seat. A3-5 `docs/agent/team/wake/README.md:10-24` describes a three-line per-chat card in A3-5, and `docs/agent/rules/AGENT_READING_MAP.md:43-45` repeats that order. A3-5's folder holds no cards.
- Where: `docs/agent/rules/POLL_LIST.md:26`, `docs/agent/MEMORY_JOGGER.md:31`, `docs/agent/team/wake/README.md`, `docs/agent/rules/AGENT_READING_MAP.md:43-45`; no check reads both sides.
- Proposed fix: one home named as the record and the other pages pointed at it. My read's evidence is `docs/agent/findings/POLL_LIST_FRESH_EYES_2026-12-21.md`.
- Repair: Bo's call. Raised in the box at 11pm (`417d47bb9`). I take the other pages to whichever home he names.
- Resolved 2027-01-01: the per-chat card home is retired and the single home is `AskKim/buffy` `agent/team/wake/<seat>.md` (A3-5 `docs/agent/team/wake/README.md`).

### 2026-12-21 23:55 CST — casey — status: fixed — "the newest RULINGS page" is a dated record, not a current rulebook
- Unclear: `POLL_LIST.md:30` sends a reader to the newest `AskKim/buffy` `agent/team/RULINGS_*.md` as if it were current. The newest is `RULINGS_2026-12-19.md`, which limits itself to decisions Kim made that day, and later rulings live elsewhere (for example the box rollout page).
- Where: `docs/agent/rules/POLL_LIST.md:30`; `AskKim/buffy` `agent/team/RULINGS_2026-12-19.md:13,117-119`.
- Proposed fix: say plainly that the rulings pages are dated records and name the page that holds current rulings, or start a current rulings page that accumulates.
- Repair: Bo or Bea, since it is a team-record question. I can write whichever wording is chosen.
- Resolved 2027-01-01: `AskKim/buffy` `agent/team/RULINGS_2026-12-24.md` is now the current index and states the dated pages are records.

### 2026-12-21 23:55 CST — casey — status: fixed — no rule for reverting a stopped chat's work without taking unrelated landings
- Unclear: when a chat's turn is stopped and its work must be pulled, nothing says to revert commit by commit and check each file list. A range revert takes valid work that landed in the same branch.
- Where: `AskKim/buffy` `agent/work-chat-guidance.md`, and my own 2026-12-21 mistake (`f4d1a78a6`).
- Proposed fix: one line in the work-chat guidance: revert commit by commit, never a range, and read the file list before it lands.
- Repair: mine to draft; Bo owns the guidance page.
- Resolved 2027-01-01: the rule now lives at `AskKim/buffy` `agent/AGENT_CHURN.md` line "revert commit by commit".

### 2026-12-20 23:45 CST — casey — status: fixed — `a31268ab` — `FINDINGS_UPKEEP.md` rule 7
- Unclear: whether a count line may stand in for reading the rows. Twice tonight the count was right and the rows were not read before a mark.
- Where: the same page, the count lines under "Counts at the top" and at the section 1 header.
- Proposed fix: mark a row only after reading the row itself, and count the section's rows against the count in the same pass.
- Repair: casey. The next mark round reads each row before it writes anything.
- Repair result: `AskKim/buffy` `agent/team/FINDINGS_UPKEEP.md` now owns rule 7, mark a row only after reading the row, and count the section's rows against the count line in the same pass. Held as a page rule from 2026-12-21, not only as a habit. Commit `a31268ab`.
- Resolved 2027-01-01: the per-chat card home is retired and the single home is `AskKim/buffy` `agent/team/wake/<seat>.md` (A3-5 `docs/agent/team/wake/README.md`).

### 2026-12-20 23:45 CST — casey — status: fixed — NEEDS_CLARITY.md base base rule 7
- Unclear: if any base base rule 7 is needed.
- Where: the same page, the count lines under "Counts at the top" and at the section 1 header.
- Proposed fix: mark a row only after reading the row itself, and count the section's rows against the count in the same pass
- Repair result: `AskKim/buffy` `agent/team/FINDINGS_UPKEEP.md` now owns rule 7, mark a row only after reading the row, and count the section's rows against the count line in the same pass. Held as a page rule from 2026-12-21, not only as a habit. Commit `a31268ab`

- Resolved 2027-01-01: the per-chat card home is retired and the single home is `AskKim/buffy` `agent/team/wake/<seat>.md` (A3-5 `docs/agent/team/wake/README.md`).

### 2026-12-19 23:45 CST — casey — status: fixed — `9da6ec0b — two dates in one evening
[34 lines (4748 chars) cut. The tool already ran. To read them: read_tool_output {"id":"0CfsyNfDcBM","field":"stdout","offset":6580}