SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# Agent churn — the running ledger

**Last-Edited Timestamp:** 2026-12-29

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

### 2026-12-21 23:55 CST — casey — status: fixed — closed 2026-12-29
- What happened: chat `7904ad23` failed at 9:26am on the free-request cap and was never retried. It held the owner-queue tidy row all day while I worked other seats.
- Evidence: chat `7904ad23`, turn `3dae16cb`, error "You've reached the daily limit on free-model requests"; its last send is unchanged since 09:26.
- Repair: mine. It gets a send at the midnight refill, and after this a failed chat on a cap is retried at the next poll rather than parked.
- Repair result: closed 2026-12-29. The chat has ended and holds no work now; a failed chat on a cap is retried at the next poll.

### 2026-12-21 23:55 CST — casey — status: fixed — page landed again `3727943ec`
- What happened: I reverted the stopped chat's copy-in work with one revert commit. That commit also deleted `docs/agent/findings/WORK_ORDER_PROTOCOL_FRESH_EYES_2026-12-21.md`, an independent read that had landed in the same branch and had nothing to do with the copy-in rule.
- Evidence: `b5a275fae` added the page; `f4d1a78a6` removed it; `git log origin/main -- docs/agent/findings/WORK_ORDER_PROTOCOL_FRESH_EYES_2026-12-21.md` lists both.
- Repair: the read was redone and the page landed again on `3727943ec` (`e43ff5fd1`). Rule to keep: revert commit by commit, and check the file list of a revert before it lands.
- Repair result: checked 2026-12-29. The page is back on main, and the rule is still open as a wording item in `agent/NEEDS_CLARITY.md`.

### 2026-12-20 23:45 CST — casey — status: fixed — both chats archived 2026-12-21 07:10 CST
- What happened: two chats ended with "Your session ended or changed" 16 and 17 hours before this entry. Neither has run since, and both still wait on Kim's yes to archive them.
- Evidence: chats `62483eb5-3d28-46c6-8450-b61a01e48fb6` and `ce66f3d6-c943-4815-89d6-13b19d82fbfe`.
- Repair: Kim's yes to archive, or a fresh chat if that work is wanted again.
- Repair result: both chats archived on 2026-12-21 at 07:10 CST under Kim's standing rule to archive finished chats without asking. Neither had run since its session ended, and nothing was owed from either.

### 2026-12-20 22:22 CST — casey — status: platform limit, no repo fix — the cheap model ran out of hours mid-evening
- What happened: DeepSeek V4.1 Flash Efficient ran out of hours at 22:22 and could not take the round already written for it, the two README and pedigree header fixes plus the page marks for groups 6, 7 and 9. Its round before that finished cleanly, so this is the account limit and not the chat.
- Evidence: chat `10322d1e-65db-4898-bffa-a9f3f812584c`, send refused at 22:22 with "An hour of DeepSeek V4.1 Flash Efficient uses 1 hour, and you have less than an hour left".
- Repair: nothing in the repo. The round waits for the midnight Central refill and its brief is already written.

### 2026-12-19 23:05 CST — casey — status: fixed — the brief moved to `6523c33c`
- What happened: a handoff brief sat queued with zero steps for an hour, then the resend of the same brief queued again for over half an hour while three other chats ran.
- Evidence: chat `ce66f3d6-c943-4815-89d6-13b19d82fbfe`, turn `e8946af6-be12-4261-96c5-d00795edc067` (queued 22:05 to 23:02, stopped by hand); its replacement `b0dceb7c-c8f4-471b-acd9-ff640e0b89bf` queued from 23:02.
- Repair: Casey watches the next resend. If a turn sits queued past 20 minutes again, the brief goes to a free chat instead of the same one.
- Repair result: checked 2026-12-20 09:00 CST. The resend never got a turn either and `ce66f3d6` is dead; the job went to chat `6523c33c` instead, which took it. Closed.

### 2026-12-19 23:43 CST — casey — status: fixed — `bccb8746e`, main drains again 2026-12-20 11:42Z
- What happened: three chats spent two to three hours each waiting on the Merge Train to drain. A run lands a few branches and later ones reach the 20-minute limit.
- Evidence: chats `4c27e371`, `5e00fba6`, `7904ad23` progress lines at 22:40 to 23:40; main moving from `3cf9fbd9f` to `82035b82e` in the same hour.
- Repair: fewer, larger landings per branch where the work allows, and one page per branch, so the queue holds fewer entries.
- Repair result: checked 2026-12-20 09:00 CST. The real cause was the train bisecting past its 20-minute budget on the merge-integrity gate; `bccb8746e` lands a large failing batch in pairs inside the budget. main moved from `a346bcc56` (09:49Z) to `dbfd61e6c` (14:25Z) and the queue fell from 26 branches to 8. Closed.

### 2026-12-19 23:20 CST — casey — status: platform limit, no repo fix — two runner restarts in one hour
- What happened: two chats lost their runner mid-turn and continued on another one, and one older chat's turn died before it started (zero steps).
- Evidence: `7904ad23` and `4c27e371` progress lines at 21:00 and 22:20; chat `62483eb5` failed 13 hours earlier with "session ended or changed".
- Repair: nothing in the repo fixes it. The restart costs are counted here; chats keep checkpoints small so a restart does not lose a long run.
- Repair result: none needed in the repo; the runner restart is the platform's. The checkpoint habit already sits in `agent/work-chat-guidance.md`. Set to platform limit by casey on 2026-12-20 so the item stops reading as open.

### 2026-12-19 17:22 CST — casey — status: fixed — path corrected below, not in Bo's words
- What happened: the no-reader docs move took `agent/archive/state/reading-cycle-walkthrough-2026-12-19.md` out of `AskKim/A3-5` `docs/agent/state/` into `AskKim/buffy` `agent/archive/state/`, so the evidence path in Bo's 08:10 entry points at a page that is not in A3-5 any more. Dana reported it at 5:23pm in the box.
- Evidence: page present at `AskKim/buffy` `agent/archive/state/reading-cycle-walkthrough-2026-12-19.md`; no `reading-cycle*` page left in `AskKim/A3-5` `docs/agent/state/`.
- Repair: Bo's entry is kept as written. Read its evidence path as `AskKim/buffy` `agent/archive/state/reading-cycle-walkthrough-2026-12-19.md`. The stale backticked paths of the same kind are Dana's packet `AskKim/staging` `staging/dana-stale-doc-paths-2026-12-19/`.

### 2026-12-19 08:10 CST — bo — status: fixed — verified 2026-12-19 09:06, both pages agree
- What happened: contradictory rule pages — pedigree floor five vs three, and Legs as a module vs a field with the retired `leg-entry` stub — sent the 2026-12-19 reading-cycle walkthrough and its fix pass to git history to find the current fact.
- Evidence: `AskKim/A3-5` `docs/agent/state/reading-cycle-walkthrough-2026-12-19.md`; fixed in `AskKim/buffy` `agent/team/RULINGS_2026-12-13.md` and `AskKim/A3-5` `docs/agent/rules/MODULE_FIELD_HOMES.md` with the conflicts logged in `AskKim/buffy` `agent/NEEDS_CLARITY.md`.
- Repair: rule pages updated to the current fact from git history; Casey keeps them aligned.
- Repair result: checked 2026-12-19 09:06. `agent/team/RULINGS_2026-12-13.md` § Pedigree drawing depth now says eight target, three screen floor, four document floor. `MODULE_FIELD_HOMES.md` lines 24 to 26 now say legs stay a field on the animal and `e-legs` owns the screen, with `leg-entry` retired in `56b6e153e`. No conflict left.

### 2026-12-19 00:20 CST — bo — status: platform limit, no repo fix
- What happened: the daily free-model limit hit at about 17:11 on 2026-12-18. Every chat stopped and no agent chat worked from then until the reset.
- Evidence: recap 2026-12-18, "What broke, and what is still broken"; chats that failed on the limit that evening.
- Repair: platform-side limit; nothing in the repo fixes it. Chats should keep work small enough to finish before the limit, and name the reset time when a limit stops them.
- Repair result: nothing to repair in the repo. The guidance line already sits in `agent/work-chat-guidance.md` § When they cannot all be full. Casey keeps it there; this entry needs no more.

### 2026-12-19 00:20 CST — bo — status: fixed — verified 2026-12-20 21:05, Bea acted without a nudge
- What happened: Bea read her polls and started nothing. Her poll note told her to act only on failed, stopped or waiting chats.
- Evidence: recap 2026-12-18; the chat box entry and the two lines added to her poll note at 20:38, after which she started four network chats.
- Repair: keep the acting lines inside the poll note itself; check whether she refills without a nudge. Casey checks at the next Bea poll note change.
- Repair result: checked 2026-12-20 21:05 CST. Bea's poll note carries the acting lines, and she picked work and started chats on her own tonight: her 8:33pm box entry reports a Beam chat of her own running a turn, and a third turn read `Beam 1.0` again, with no nudge from Casey. Closed.

### 2026-12-19 00:20 CST — bo — status: fixed — `c9c45ac`
- What happened: shared wire, INDEX and README files kept colliding while main moved fast, on chat branches and on the Merge Train.
- Evidence: recap 2026-12-18, "What the agents struggled with"; earlier failed branches on README and wire conflicts.
- Repair: one page per branch where possible; rebuild the indexes before queueing; the train's auto-resolve covers the regenerated files.
- Repair result: the rule is now one bullet in `AskKim/buffy` `agent/work-chat-guidance.md` § Briefs, landed in `c9c45ac`: one page per branch where the chat can, rebuild `npm run wire:index` or `npm run ask:index` right before queueing, and treat a conflict in a generated file as a rebuild with its own command, never a hand merge.
