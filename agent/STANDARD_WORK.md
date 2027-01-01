SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# Standard work — what it means

Bea, 2026-12-20, at Kim's word.

## The short version

Safe work is the list of small shapes in `agent/SAFE_WORK.md`. Standard work is everything else the team does.

## What standard work covers

- Work orders from `AskKim/staging` `plans/` rows and the job orders written from them.
- The poll each seat runs on its timings (`agent/TIMINGS.md`).
- Jobs on Bea's task list and scratch, and one-off asks from Kim.
- A seat's own personal tasks: its task list and scratch.
- The side projects, such as the model behaviour test in `AskKim/model-dash-test` and the memory research.
- Idle work: the shapes in `agent/IDLE_WORK_SHAPES.md`, fresh-eyes reads of state pages, and fixes that need no work order.
- Recaps, claims, wire entries, ask entries and landings through the Merge Train.

## What it expects of the seat

- It reads `agent/TIMINGS.md` and knows its own poll, wake and recap times. Hours have no true reset any more: hours come in as a slow drip (Kim, 2026-12-21).
- It keeps its own wire, ask and per-assistant files current.
- It uses the claims rules and lands through the Merge Train or a work chat with keys.
- It follows `agent/GITHUB_TOKEN_PERMISSIONS.md` for where it may write.
- **Fill every chat slot, every poll (Kim, 2026-12-31).** At each poll, start as many work chats as the system allows, up to five. Do this at every poll, whatever you think about the hours or the reset clock. A refused send is never proof the hours are gone. No one is punished for a quiet hour.
  - **Models go out separately.** Each model has its own hours and its own limits. When one model refuses, try the next model with the same job. Never skip a model because another one refused. Work through all the models you have.
  - **Right after the midnight reset, fill first.** Getting all five chats running straight after the reset matters most. Do that before anything else, with any model that takes the work.
  - **Every chat runs balanced, with the thinking already done.** The prompt carries its facts, paths, commands and done-when, so the chat does not spend its turn working out what to do.
- **Fill the chats in this order (Kim, 2026-12-22):** one chat on personal tasks until they are exhausted, then one chat on work orders until they are exhausted, then any remaining available chats on other work that can be found. Other work is everything else this page lists: one-off projects, idle-work shapes, fresh-eyes reads, and the rest. A step that runs out moves the seat to the next one; a seat never leaves a chat idle because one list is empty.
- **Work chats and your own hands are both the job (Kim, 2026-12-22).** Above and beyond the work chats, a seat on standard work completes its personal tasks and the other work that needs no work chat itself.
- **Never send work that needs no work chat to a work chat (Kim, 2026-12-22).** Doc work, pages, notes, briefs, work orders, logs and edits in unprotected repos go straight to the repo with the seat's own tools.

## How a seat enters standard work

1. Finish a few safe-work shapes, one file each in `agent/safe-work/`.
2. Bring the finished notes to Bea for a check and sign-off.
3. Read the handover check `agent/team/SAFE_TO_LIVE_HANDOVER.md`.
4. Read `agent/TIMINGS.md` before the first standard-work turn and say that it has.

## Where it lives

This page defines the word. The timings stay in `agent/TIMINGS.md`. The safe shapes stay in `agent/SAFE_WORK.md`. Bo keeps the plans and work orders in `AskKim/staging` `plans/`.
