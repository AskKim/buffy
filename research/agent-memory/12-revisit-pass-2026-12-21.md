SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# 12 — Revisit pass over notes 01 to 08

Written 2026-12-21. This is the last planned step of the research Kim set on 2026-12-19: go back
over the early notes with what `09` (persona and soft content), `10` (dsh-memory scopes) and `11`
(two frameworks in full) taught, and say what still stands.

## What the later notes changed

1. **Memory palace (02).** The early note asked whether a spatial walk helps a text-only agent.
   Nothing in the later reading gave evidence for the walk. What the palace projects actually ship
   is a named hierarchy plus tiers, and the hierarchy is the part with a measurable win. The walk
   is a human study aid the agent only maintains. Drop the walk as a lead.
2. **Provenance and confidence (03).** The Stanford report asked for a source and a confidence on
   every remembered line and a "correct or deprecate" move instead of a delete. `11` found the
   working mechanism: `valid_until` and `supersedes` in `agent-soul`. What was a wish in `03` is a
   field in a live repo. That makes it the cheapest idea on the whole list to try.
3. **Hot context (04).** The personality machine's `hot_context.md`, a short living summary the
   agent writes after a session, looked like `self.md` plus the recap. `11` adds the missing rule:
   stable files first, volatile state last, so an edit to today's state never disturbs the part
   that should stay byte-identical.
4. **Voice in the profile (05).** Putting communication style inside the profile read as one field
   among many. With `06` and `07` beside it, voice is better taught by samples: one short example
   of the person on a real kind of message, not a list of adjectives.
5. **Relationship memory (07).** Kindroid's `Growth & relationship` bucket, its `Learned Context`
   split into growth, facts and ongoing threads, and Nomi's Mind Map are the same shape as `11`'s
   typed memories with survival bars. The bars are what those notes lacked: a rule for what
   survives a summary pass.
6. **Fuzzy memory (04, 07).** Both raise an assistant allowed to say "that rings a bell". Nobody
   built it. It stays an open option, not a task.

## What none of the reading supports

- Spatial memory walks for agents.
- A database or vector store for a single user with files that already fit in context.
- Automatic rewriting of always-loaded persona files. Every serious project gates persona changes
  behind a person.

## The shortlist this project produced

Ordered by cost, cheapest first.

1. **Expiry on dated claims.** A claim about a tip, a test count or an open row carries the day it
   stops being true (`valid_until`). Applies to A3-5 state pages first, where stale claims cost
   real work.
2. **Supersede, do not rewrite.** In `memory.md`, append the correction and name the old line. The
   trail of what changed my mind stays.
3. **A changelog beside `self.md`,** one dated line and a reason per change, kept out of the
   always-loaded file.
4. **A compiled short page per assistant** beside the raw wire, so the wire keeps the log and a
   short page carries what is true now.
5. **Survival bars per memory type:** a rule from Kim almost never drops, an event survives only if
   it changed work, a trait survives only if it showed up more than once.
6. **A voice sample.** One short example of Kim's real voice on a real kind of message, kept beside
   the style rules.

## What this project is not doing

Nothing here is built yet, and none of it belongs in A3-5's app code. Items 1 and 2 touch
`AskKim/buffy` files I own; items 4 to 6 touch my own per-assistant folder. Each one is a small
edit, and each one is mine to start.

## Status

Research project done 2026-12-21: overview, palace leads, persona leads, two deep dives, and this
revisit pass. Kim's ask was "find anything extra we can use"; the shortlist above is the answer.
