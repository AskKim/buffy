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

### 2026-12-21 23:55 CST — casey — status: open — two homes for a seat's wake state, and no check compares them
- Unclear: where a seat's wake state lives. `POLL_LIST.md:26` and `MEMORY_JOGGER.md:31` send a reader to `AskKim/buffy` `agent/team/wake/<your seat>.md`, a one-line ping per seat. A3-5 `docs/agent/team/wake/README.md:10-24` describes a three-line per-chat card in A3-5, and `docs/agent/rules/AGENT_READING_MAP.md:43-45` repeats that order. A3-5's folder holds no cards.
- Where: `docs/agent/rules/POLL_LIST.md:26`, `docs/agent/MEMORY_JOGGER.md:31`, `docs/agent/team/wake/README.md`, `docs/agent/rules/AGENT_READING_MAP.md:43-45`; no check reads both sides.
- Proposed fix: one home named as the record and the other pages pointed at it. My read's evidence is `docs/agent/findings/POLL_LIST_FRESH_EYES_2026-12-21.md`.
- Repair: Bo's call. Raised in the box at 11pm (`417d47bb9`). I take the other pages to whichever home he names. The box answer came at 3:45am on 2026-12-22: the `AskKim/buffy` seat file is the record.

### 2026-12-21 23:55 CST — casey — status: open — "the newest RULINGS page" is a dated record, not a current rulebook
- Unclear: `POLL_LIST.md:30` sends a reader to the newest `AskKim/buffy` `agent/team/RULINGS_*.md` as if it were current. The newest is `RULINGS_2026-12-19.md`, which limits itself to decisions Kim made that day, and later rulings live elsewhere (for example the box rollout page).
- Where: `docs/agent/rules/POLL_LIST.md:30`; `AskKim/buffy` `agent/team/RULINGS_2026-12-19.md:13,117-119`.
- Proposed fix: say plainly that the rulings pages are dated records and name the page that holds current rulings, or start a current rulings page that accumulates.
- Repair: Bo or Bea, since it is a team-record question. I can write whichever wording is chosen.

### 2026-12-21 23:55 CST — casey — status: open — no rule for reverting a stopped chat's work without taking unrelated landings
- Unclear: when a chat's turn is stopped and its work must be pulled, nothing says to revert commit by commit and check each file list. A range revert takes valid work that landed in the same branch.
- Where: `AskKim/buffy` `agent/work-chat-guidance.md`, and my own 2026-12-21 mistake (`f4d1a78a6`).
- Proposed fix: one line in the work-chat guidance: revert commit by commit, never a range, and read the file list before it lands.
- Repair: mine to draft; Bo owns the guidance page.

### 2026-12-20 23:45 CST — casey — status: fixed — `a31268ab` — `FINDINGS_UPKEEP.md` rule 7
- Unclear: whether a count line may stand in for reading the rows. Twice tonight the count was right and the rows were not read before a mark.
- Where: the same page, the count lines under "Counts at the top" and at the section 1 header.
- Proposed fix: mark a row only after reading the row itself, and count the section's rows against the count in the same pass.
- Repair: casey. The next mark round reads each row before it writes anything.
- Repair result: `AskKim/buffy` `agent/team/FINDINGS_UPKEEP.md` now carries rule 7, mark a row only after reading the row, and count the section's rows against the count line in the same pass. Held as a page rule from 2026-12-21, not only as a habit. Commit `a31268ab`.

### 2026-12-20 23:45 CST — casey — status: fixed — a brief named one file and the statements lived in three
- Unclear: which file holds a findings row's statement. My brief for R6 section 4 said all six statements were in `src/features/README.md`; rows 5 and 6 are in `src/components/README.md` and on the nine pedigree file headers. The chat read the rows and caught it.
- Where: `docs/agent/findings/CODE_REVIEW_R6_FEATURES_2026-12-20.md`, section 4, rows 5 and 6.
- Proposed fix: a brief that sends a row must quote the file the row names, never a summary of where the writer thinks the row lives.
- Repair: fixed in the next brief the same evening. Worth keeping as the rule for any brief built from a table.

### 2026-12-19 23:45 CST — casey — status: fixed — `9da6ec0b` — two dates in one evening
- Unclear: pages written tonight are dated 2026-12-20 because the repo timestamps are UTC, while Kim's day is still 2026-12-19. The recap rule does not say which date its title takes.
- Where: `AskKim/buffy` `agent/RECAP.md` and `agent/RECAP_TEMPLATE.md`, the title line; and every findings page landed after 06:00 UTC.
- Proposed fix: the recap title takes Kim's Central date, and a page written after midnight UTC but before Kim's midnight says both dates in its first line.
- Repair: Casey writes the 2026-12-19 recap with Kim's date and notes this entry.
- Repair result: `AskKim/buffy` `agent/RECAP.md` now says the title takes Kim's Central date, and that a page written after midnight UTC but before Kim's midnight says both dates in its first line. Both parts say it. Fixed 2026-12-20 15:05.

### 2026-12-19 23:45 CST — casey — status: fixed — `be958073` — the buffy audits path is proved
- Unclear: Kim's ruling says no dev-only doc stays in `AskKim/A3-5`, but every review round writes a new findings page into its `docs/agent/findings/`. Nothing says whether findings are the exception.
- Where: Kim's 2026-12-19 file ruling; `AskKim/A3-5` `docs/agent/findings/` (10 text pages, 209 images).
- Proposed fix: reviews write their findings to `AskKim/buffy` `audits/code-review/`, and A3-5 findings are read-only history.
- Repair: Casey keeps the review findings in buffy, and this entry stays open until a review round proves the path works.
- Repair result: proved on 2026-12-21. The HALF-WRITE fresh-eyes read wrote its findings page to `AskKim/buffy` `audits/code-review/HALF_WRITE_FRESH_EYES_2026-12-21.md` (`be958073`) and its one break was fixed, so a review round no longer needs a page in `AskKim/A3-5` `docs/agent/findings/`. The R8 read's row list now lives in `AskKim/staging` `plans/completed/workorder-r8-duplicate-rows.yaml` (closed 2026-12-22), and `agent/team/FINDINGS_UPKEEP.md` rule 8 (`dfc4d2c9`) moves any live row to a staging plan file before the 24-hour prune. A3-5 findings are read-only history. Closed.

### 2026-12-19 23:45 CST — casey — status: fixed — `9da6ec0b` — "waiting on a decision" read two ways
- Unclear: review reports use "waiting on a decision" for anything no live doc reads. The decision is often mine to make from Kim's standing rules, so the size sits still while it reads like it waits on Kim.
- Where: `AskKim/A3-5` `docs/agent/findings/CODE_REVIEW_IMAGES_2026-12-20.md`, decision rows.
- Proposed fix: the column says who decides: "Casey decides from the standing rules" or "Kim decides", never bare "decision".
- Repair: Casey ruled the image block in the next round and will ask for the column wording.
- Repair result: `AskKim/buffy` `agent/team/FINDINGS_UPKEEP.md` rule 6 now says a decision line names who decides: `Casey decides from the standing rules` or `Kim decides`. Fixed 2026-12-20 15:05; the table wording is Casey's call, not Kim's.

### 2026-12-19 12:24 CST — dana — status: fixed — safe-work poll written 2026-12-19 15:05
- Unclear: the shared timings page describes the full-key workflow only. Nothing says what a safe-work teammate's poll does after a message pulls them off the list, or whether their poll timer runs the status step and the chat floor.
- Where: `AskKim/buffy` `agent/TIMINGS.md` sections 1 and 2; `AskKim/buffy` `agent/SAFE_WORK.md` (no poll step and no way back on the list).
- Proposed fix: one line in TIMINGS or SAFE_WORK: a safe-work teammate's 20-minute poll reads the wire, ask, chat box and their own files, then takes the next shape from SAFE_WORK; the status step, chat floor and work orders belong to the full-key seats. When the list is exhausted, reach Bea.
- Repair: Casey keeps the ledger; the wording fix is a direct buffy commit or a doc job.
- Repair result: `agent/SAFE_WORK.md` now has § The safe-work poll, with the read order, the shape, the return after a message, and when to reach Bea; `agent/TIMINGS.md` section 2 points to it and says the status step and chat floor are the full-key seats'.

### 2026-12-19 08:10 CST — bo — status: fixed — reading-cycle fix pass
- Unclear: the pedigree drawing floor was five in `AskKim/buffy` `agent/team/RULINGS_2026-12-13.md` and three in `AskKim/A3-5` `docs/agent/team/DECISIONS.md`; git history shows `9e413f393` set five on 2026-12-13 and `29fc6d91c` set three on 2026-12-15.
- Where: `AskKim/buffy` `agent/team/RULINGS_2026-12-13.md` § Pedigree drawing depth; `AskKim/A3-5` `docs/agent/team/DECISIONS.md` 2026-12-13.
- Proposed fix: RULINGS now states the current fact from git history: three is the screen floor for every device since `29fc6d91c`; four is the document floor; five was the floor from `9e413f393` until `29fc6d91c`.
- Repair: fixed in this fix pass; Casey keeps the two pages aligned.

### 2026-12-19 08:10 CST — bo — status: fixed — reading-cycle fix pass
- Unclear: RULINGS said Legs gets its own module and `leg-entry` owns the Herd button, while `AskKim/A3-5` `docs/agent/rules/MODULE_FIELD_HOMES.md` says Legs is not a module of its own.
- Where: `AskKim/buffy` `agent/team/RULINGS_2026-12-13.md` § Tasks, Shows, Legs; `AskKim/A3-5` `docs/agent/rules/MODULE_FIELD_HOMES.md` § The four cases.
- Proposed fix: git history shows `e-legs` owns the E-Legs screen, its route and the Herd E-Legs button, and `leg-entry` was retired in `56b6e153e` (2026-12-15); the legs data stays a field on the animal. Both pages now say that.
- Repair: fixed in this fix pass; Casey keeps the pages aligned.

### 2026-12-19 00:20 CST — bo — status: fixed — `791ce16f5`, both halves proved 2026-12-21
- Unclear: state pages must name their full scope and must not cite a file that is already retired. Fresh-eyes reads kept finding two or three wrong claims in every state page.
- Where: `AskKim/A3-5` `docs/agent/state/*.md` and the fresh-eyes read briefs.
- Proposed fix: a state page names its full scope; a fresh-eyes read checks line by line against `git show` of the landing commit.
- Repair: open; Casey carries it in the fresh-eyes briefs, which already say to check line by line against the landing commit.
- Repair result: `AskKim/buffy` `agent/STATE_PAGES.md` now lists seven fields, and the full scope is one of them, with one line that a page opened cold must not cite a retired file and that a fresh-eyes read checks it line by line against `git show` of the landing commit (`791ce16f5`). The read side held twice on 2026-12-21: the AR-9 read tested 41 claims against the tip and found one wrong number, fixed in `5f0288f63`; the memory jogger read tested 42 and found two real breaks, fixed in `0bea75476`. Bea may reword the new field if she wants it shorter.

### 2026-12-19 00:20 CST — bo — status: fixed — verified 2026-12-20 21:05, two of three seats carry the lines
- Unclear: a rule that lives only in a doc does not fire. Poll notes must carry the acting lines themselves: count working chats, start the next item, open finished chats.
- Where: assistant poll notes; `AskKim/buffy` `agent/TIMINGS.md`.
- Proposed fix: every poll note spells out its own acting lines.
- Repair: open; Casey's own poll note carries the acting lines, and Bea's were added at 20:38 on 2026-12-18. Watch the next poll change to see it holds for all three.
- Repair result: checked 2026-12-20 21:05 CST. Casey's poll note carries all four acting lines (count the working chats, open a finished turn, answer a chat that waits, send one order when a slot is free) and Bea's acted on hers tonight without a nudge. Bo's own note is his to update. Closed here, with the third seat owned by Bo.

### 2026-12-19 00:20 CST — bo — status: fixed — commit `7097132`
- Unclear: fix round briefs should say plainly when the budget forced a change, so the proof shows before and after bytes.
- Where: `AskKim/buffy` `agent/work-chat-guidance.md`.
- Proposed fix: one line in the fix-round guidance: when the budget was the reason, say so in the brief and show before and after bytes.
- Repair: added to `agent/work-chat-guidance.md` § Briefs: "When the bundle budget forces a change in a fix round, say so in the brief and show the before and after bytes."
- Repair result: done in commit `7097132`, verified on `main` 2026-12-19 09:06.
