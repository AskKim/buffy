SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# Agent memory research

One-off project from Kim, set 2026-12-19. Starts after the file move is wrapped up and checked, both my own work and the handoffs.

## What Kim asked for

A deep dive into artificial memory structures that people use with AI agents to emulate memory. Many of them store memory of the user and their content. Some also store personality files and soft content (voice, style, the social things).

The goal: find anything extra we can use.

## How Kim wants it done

- Work inside this repo (one of the two open repos), in a folder, possibly several folders deep.
- It will take many turns. Do not try to finish it in one pass.
- Start with the general shape of what is out there, and a bookmark list.
- Then deep dive each one.
- Then go back over the earlier notes with what was learned later. A thing seen in one tool may have been present in another and missed the first time. Grow the notes as the knowledge grows.

## Leads from Kim

- There is a lot of it on GitHub, and it comes from many angles.
- Memory Castle (method of loci, a memory palace): a memory technique people used for studying for exams, now carried into AI agent memory.
- The field grew fast in the last couple of months. Some of it will be outdated for newer models and some of it will still hold, so date each note and say which model era it was written for.
- Soft content (voice, style, the social things) kept for the agent itself is thinner than user-memory work, so expect less of it. There may still be pieces to repurpose from any angle.

## Status

Started 2026-12-19 evening. First pass done: overview and bookmarks in `01-overview-and-bookmarks.md`, memory-palace leads in `02-memory-palace-leads.md`. Persona and soft-content leads done 2026-12-20 in `09-persona-and-soft-content-leads.md`. Deep dive 1 done 2026-12-20: `10-dsh-memory-scopes.md` (scopes, automatic binding, budgets, the two dream passes). Deep dive 2 done 2026-12-21: `11-two-frameworks-budgets-and-distillation.md` (`agent-soul` budgets and validity dates, `dsh-agentsoul` typed distillation, boundary markers and persona changelog). Next: the revisit pass over 01 to 08 with what 09 to 11 taught.
