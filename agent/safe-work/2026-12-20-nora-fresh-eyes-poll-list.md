SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# Fresh-eyes read: the poll read list

- **Shape:** 1, fresh-eyes read of one page.
- **Page read:** `AskKim/A3-5` `docs/agent/rules/POLL_LIST.md`.
- **Measured on:** A3-5 `main` `10c154b16` (2026-12-20 22:13 UTC) and buffy `main` `4a00d8e5d`.
- **Checked against:** `AskKim/buffy` `agent/TIMINGS.md` section 2, `AskKim/A3-5` `docs/agent/MEMORY_JOGGER.md`, `AskKim/A3-5` `docs/agent/team/wake/README.md`, `AskKim/buffy` `agent/SAFE_WORK.md`, and `AskKim/A3-5` `scripts/verify-poll-list.ts`.
- **Nothing edited.** The source page and the check are untouched.

## What the page says

`POLL_LIST.md` holds lesson 11's poll reads. It names nine numbered items, lines 23 to 34, and says
at line 36 that `npm run verify:poll-list` fails when an item above is missing from the page.

## Breaks found

1. **The page leaves out the Dev chat box.** Line 34 ends the list at
   `FRIEND_READY_FLOOR.md`. `TIMINGS.md:44` item 9 says "the Dev chat box artifact, for lines newer
   than the watermark", and `TIMINGS.md:54` says "The indexes and the chat box are read on every
   poll". `MEMORY_JOGGER.md` says the same: "The wire and the Dev chat box artifact are read at
   every poll". A chat that follows `POLL_LIST.md` alone never opens the box.
   Where the answer lives: `TIMINGS.md:44`.

2. **The page leaves out the pointer sheet.** `TIMINGS.md:39` item 4 says
   "`AskKim/buffy` `agent/team/WT_POINTERS.md`, the one-line-per-rule pointer sheet, at each poll
   (Kim, 2026-12-20)". `POLL_LIST.md` has no such item. `MEMORY_JOGGER.md` also names `WT_POINTERS`
   nowhere, so the newer read is only in `TIMINGS.md`.
   Where the answer lives: `TIMINGS.md:39`.

3. **Line 26 assumes a wake card exists.** It says "Your own wake card under
   `docs/agent/team/wake/`", with no condition. `TIMINGS.md:38` says "your own wake card under
   `AskKim/A3-5` `docs/agent/team/wake/`, if one exists for your seat". The folder holds three
   files: `README.md`, `TEMPLATE.md` and `c4912ab.md`. `c4912ab.md` is a retired card whose next
   step line reads "None — the wake card landed on main as d0f395818". A new chat has no card, so
   the item points at a card that is not its own.
   Where the answer lives: `TIMINGS.md:38`.

4. **The order of the first two reads disagrees.** `docs/agent/team/wake/README.md` PART 1 says
   "Every poll starts with two pages. First the standing memory ... Then the one small wake card".
   `POLL_LIST.md` puts the four per-assistant files (line 24) between the jogger (line 23) and the
   wake card (line 26). Two pages name two different second reads.
   Where the answer lives: `POLL_LIST.md:23` to `26` is the list the gate checks, so the wake
   README is the page to fix.

5. **The wake README sends the reader to the wrong page.** PART 1 says "The rest of the poll list is
   in `AskKim/buffy` `agent/START_AS_A_NEW_ASSISTANT.md`". `MEMORY_JOGGER.md` says the poll read
   list is `docs/agent/rules/POLL_LIST.md`, and `verify:poll-list` fails when the jogger loses that
   pointer. The wake README names a starter page that is not the list.
   Where the answer lives: `MEMORY_JOGGER.md` last line and `POLL_LIST.md` itself.

6. **A safe-work seat gets two different lists.** `TIMINGS.md:50` says a safe-work seat "reads the
   wire, the ask index, the chat box and their own four files". `SAFE_WORK.md:27` repeats that list
   and leaves out `MEMORY_JOGGER.md`, which `POLL_LIST.md:23` and `TIMINGS.md:36` call the first
   read of every poll. `POLL_LIST.md` itself says nothing about a smaller poll for a safe-work seat,
   and `verify:poll-list` requires all 11 reads of every seat. So a safe-work chat is held to a list
   its own page does not give it, and the jogger read falls off the smaller list.
   Where the answer lives: `POLL_LIST.md` has no safe-work row; `TIMINGS.md:36` and `:50` hold
   both halves.

7. **The check's own words overpromise.** Line 36 says the check "fails when an item above is
   missing from this page". `scripts/verify-poll-list.ts` holds its own hard-coded list,
   `REQUIRED_READS`, of 11 entries. An item added to the page is not checked, and the two missing
   reads in findings 1 and 2 are absent from `REQUIRED_READS` too, so the gate passes while the page
   is short. The gate can also not see the ordering or the wake-card condition.
   Where the answer lives: `scripts/verify-poll-list.ts`, `REQUIRED_READS`.

## The small one

`scripts/verify-poll-list.ts` prints "names all 11 poll reads" in its pass line while the page
lists nine numbered items. The 11 counts the gate's own entries, so the number is right for the
gate and reads wrong beside the page.

## How to check it again

    curl -sL https://raw.githubusercontent.com/AskKim/A3-5/main/docs/agent/rules/POLL_LIST.md | nl -ba | sed -n '21,40p'
    curl -sL https://raw.githubusercontent.com/AskKim/buffy/main/agent/TIMINGS.md | nl -ba | sed -n '36,50p'
    curl -s https://api.github.com/repos/AskKim/A3-5/contents/docs/agent/team/wake
    curl -sL https://raw.githubusercontent.com/AskKim/A3-5/main/scripts/verify-poll-list.ts | grep -n REQUIRED_READS

The last command prints the gate's list; compare it with `POLL_LIST.md` line 23 to 34.
