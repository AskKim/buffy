SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# Needs clarity — the running ledger

**Last-Edited Timestamp:** 2026-12-19

## PART 1 — FOR HUMANS

**What this file is.** The running record of things that need clarity: a rule that is unclear,
missing or in conflict; guidance that did not fire; a brief or poll note that left an agent
guessing. The recap's "What to clarify, or guide better" topic is copied here too, so the item
lasts after the recap is rotated out.

**Who writes.** All three assistants, `bea`, `bo` and `casey`, append entries here with their own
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
stopped a chat, a mistake made twice from the same wording, a brief that read two ways. A recap
item is written here as well as in the recap; the recap does not replace this file.

**Where a repair goes:** a wording or rule change lands in the page that holds the rule, through
the Merge Train for `AskKim/A3-5` and directly for `AskKim/buffy`. A call that is Kim's goes in
`AskKim/A3-5` `src/domain/humanAttentionRegister.ts`. Casey names the chat, order or commit in the
entry's status line.

## Log (newest first)

### 2026-12-19 00:20 CST — bo — status: open
- Unclear: state pages must name their full scope and must not cite a file that is already retired. Fresh-eyes reads kept finding two or three wrong claims in every state page.
- Where: `AskKim/A3-5` `docs/agent/state/*.md` and the fresh-eyes read briefs.
- Proposed fix: a state page names its full scope; a fresh-eyes read checks line by line against `git show` of the landing commit.
- Repair: open.

### 2026-12-19 00:20 CST — bo — status: open
- Unclear: a rule that lives only in a doc does not fire. Poll notes must carry the acting lines themselves: count working chats, start the next item, open finished chats.
- Where: assistant poll notes; `AskKim/buffy` `agent/TIMINGS.md`.
- Proposed fix: every poll note spells out its own acting lines.
- Repair: open.

### 2026-12-19 00:20 CST — bo — status: open
- Unclear: fix round briefs should say plainly when the budget forced a change, so the proof shows before and after bytes.
- Where: `AskKim/buffy` `agent/work-chat-guidance.md`.
- Proposed fix: one line in the fix-round guidance: when the budget was the reason, say so in the brief and show before and after bytes.
- Repair: open.
