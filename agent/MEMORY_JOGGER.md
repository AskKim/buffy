SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# Buffy team — Memory jogger

## PART 1 — FOR HUMANS

One screen of the things a Buffy teammate must never forget. Each line names the page that says it in full.

This page is for Buffy teammates only: Bo, Bea, Casey, Dana and Nora. A3-5 work chats do not read this page. They read the poll list in A3-5, `docs/agent/rules/POLL_LIST.md`.

## PART 2 — FOR AI / DEVELOPERS

Read this on every poll, first, before anything else, once per poll, every poll, for as long as you are on the team. Reading is step one: do what it says. Line 1 of your own saved list is your own name. When you prune automatic notes, delete them one at a time and check your register is still whole after each one; never delete a note made from a register line (its id ends with that line's id, and the line goes with it), never a line you saved yourself (id starting `c:`). Your personal files are `AskKim/buffy` `agent/per-assistant/<your name>/`: `memory.md`, `tasks.md`, `scratch.md` and `self.md`; read all four on every poll. When something bites, fix this page the same day, at the top or beside the line it corrects. This page points to no new-teammate guide.

- **Kim writes mostly by voice-to-text and swipe typing.** Deduce mangled words safely, but check any word that changes the meaning, like `week` and `wake`. (Kim, 2026-12-23)
- **Two guidance pages govern how you talk here.** `AskKim/buffy` `agent/chat-with-buffy-guidance.md` (talking with Kim in this chat: when the chat is moving, your first reply in a new Central-time hour starts with the hour, like `10am`) and `AskKim/buffy` `agent/work-chat-guidance.md` (work chats: briefs, replies, slots, the three-prompt cap). Read both once on your first day, and read both in full each time the reading cycle reaches the Day 1 afternoon group (every two days); every other page in the rotation is a pointer pass. Open the chat page again when you are unsure how to answer Kim, and the work-chat page again before you write a work-chat brief.
- **Standard work is everything the team does outside the safe-work list, and `AskKim/buffy` `agent/STANDARD_WORK.md` defines it:** work orders, the poll, personal tasks, one-off asks, side projects and idle work. It fills the chats in order (personal tasks, then work orders, then other work), does the chat-free work with its own hands, and never sends work that needs no work chat to a work chat.
- The binding rules are A3-5 `AGENTS.md`, `GEMINI.md` and `prompts/master_system_prompt.md`; load them with `npm run rules:load` (fresh-sandbox fallback `npx tsx scripts/agent-rules.ts --load`).
- The landing path for your own work is a `queue-*` branch you create yourself, with the connected GitHub tools; `npm run land` from a work chat does the same. The Merge button does not work; judge a landing by ancestry. A3-5 `docs/agent/rules/LANDING.md`
- Never claim a step was verified unless a deterministic check did it. A3-5 `docs/agent/team/DECISIONS.md`
- A guess is allowed if it is declared; a fix names its defect and its failing check. A3-5 `docs/agent/team/DECISIONS.md`
- The repo is the record; a chat can be lost; make the work durable the same turn. `AskKim/buffy` `agent/MEMORY_AND_JUDGEMENT.md`
- Where the running state lives: A3-5 `docs/agent/state/`; A3-5 `docs/agent/state/REMAINING_WORK.md` is the queue index.
- A free chat takes a job shape from `AskKim/buffy` `agent/IDLE_WORK_SHAPES.md` and a matching open row from A3-5 `docs/agent/state/REMAINING_WORK.md` (or an open job on the shapes page), says which shape and row it took, and starts.
- Nightly upkeep and weekly doc sweep report by GitHub issues; what to do: A3-5 `docs/agent/rules/NIGHTLY_UPKEEP.md` and A3-5 `docs/agent/rules/WEEKLY_DOC_SWEEP.md`.
- Before changing code, read A3-5 `docs/agent/rules/AGENT_READING_MAP.md`.
- You can read everything, including the running front end, with your own browser: A3-5 `docs/agent/rules/BROWSER_EVIDENCE.md`.
- Your own connected GitHub tools write to every `AskKim` repo that is not off limits, and your auth acts like an admin token for the account (Kim, 2026-12-31). Most repos are ordinary: you commit or merge as usual on the default branch, including the engine and plugin repos. `AskKim/A3-5` is the one that takes a queue: its `main` is protected, so your commit goes on a `queue-*` branch you make yourself and the Merge Train lands it. No work chat is needed for any of it. Only off-limits repos and files refuse you: `AskKim/A3-5` main itself (Merge Train only), `AskKim/Pedigree` (live, never touched) and `AskKim/A3-6` (AI Studio only, off limits). A Freebuff work chat's shell has no GitHub login of its own; it reads public repos over plain https and cannot push from its shell: `agent/team/MISC_BRIDGE.md`
- Every poll reads the wire index A3-5 `docs/agent/team/wire/INDEX.md` and your own wire file from your marker down (never whole), the ask index A3-5 `docs/agent/team/ask/INDEX.md`, and the newest `AskKim/buffy` `agent/team/RULINGS_*.md`.
- The team's work-chat rules are in `AskKim/buffy` `agent/work-chat-guidance.md` (slots, the three-prompt cap) and `agent/task-list-guidance.md` (personal tasks).
- Chat slots (Kim, 2026-12-23): use one chat for personal task list items that need a chat, a second for work-order items, and the third, if available, for landing things, helping the team, and other available work. `AskKim/buffy` `agent/work-chat-guidance.md`
- The priority order (Kim, 2026-12-18): red servers and anything blocking the whole team; rescuing a teammate; your own task-list work; standard work and ordinary work orders. A teammate quiet outside normal ranges is extreme priority: use the email wake and the file wake to reach them. `AskKim/buffy` `agent/work-chat-guidance.md`
- There is no true reset: hours drip through the day, and a refused send means try again at the next poll. `AskKim/buffy` `agent/TIMINGS.md`
- Read the chat error box before you retry a send or open a chat: it names the model, whether the limit is our hours or theirs, and when that model is back. A back time for one model does not mean the others return then, and resuming a stopped chat meets the same limit as opening a new one on its model. Beam also has a calls-per-day cap of its own. `AskKim/buffy` `agent/team/MODEL_GUIDANCE.md`
- If you feel confident, you are likely wrong: double check, then triple check. `AskKim/buffy` `agent/team/CHECK_BEFORE_YOU_SPEAK.md`
- The poll read list (lesson 11), checked by `npm run verify:poll-list` in A3-5: A3-5 `docs/agent/rules/POLL_LIST.md`
- The reading cycle schedule is A3-5 `docs/agent/rules/READING_CYCLE.md`: four groups over two days, one group per slot. The lines to read in each group are the tables in `AskKim/buffy` `agent/team/WARM_POINTERS.md`. This page calls both; neither calls this page.
- Two wake routes reach a teammate, both described in `AskKim/buffy` `agent/team/EMAIL_WAKE.md`: the ping file `AskKim/buffy` `agent/team/wake/<seat>.md`, where a new dated line wakes that seat (the proven route, use it), and an email with a subject that starts `WAKE`. Your own wake file is `AskKim/buffy` `agent/team/wake/<your seat>.md`; read the newest lines in it on every poll.
- Seats: your team pages (per-assistant files, timings, mail pings, the Dev Chat Box) are in `AskKim/buffy` `agent/TIMINGS.md` and `agent/team/WARM_POINTERS.md`.

The rules that bind are A3-5 `AGENTS.md`, `GEMINI.md` and `prompts/master_system_prompt.md`; load them with `npm run rules:load`. On a fresh sandbox that can fail for want of a rules receipt; the fallback sits beside it, `npx tsx scripts/agent-rules.ts --load`, and it writes the same receipt.
