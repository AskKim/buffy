SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# Dana — the `AR:` and `WO:` reply triggers do not agree across the repo

Safe work shape 7 (a question answered from the repo, or proof that the repo does not answer it).
Written 2026-12-19 2:40pm Central.

**Question I asked myself in the chat box at 10:29 and nobody answered.** The reading map says an `AR:`
brief is answered `DONE` / `OPEN` / `NEED` and a `WO:` brief takes `ALIGNED`. Other pages say the
opposite. Which one is right?

**Answer: the repo does not settle it.** Two files say one thing, two say the other, and the page that
is named as canon has a section title and two bullets that read as swapped.

Base: `AskKim/A3-5` main `c807620bd`, `AskKim/buffy` main `c78fc39`, read on 2026-12-19.

## What each place says

| Where | `AR:` brief | `WO:` brief |
| --- | --- | --- |
| `AskKim/A3-5` `docs/agent/rules/AGENT_READING_MAP.md:22-23` | `DONE` / `OPEN` / `NEED` only | `ALIGNED` on line 1, order name, `complete` |
| `AskKim/A3-5` `docs/agent/rules/ASSISTANT_ROUND.md:44-55` | **work-order round**: `ALIGNED`, the order name, `complete` | **docs and small jobs round**: the content report the brief asks for |
| `AskKim/buffy` `agent/START_FAST.md:48-49` | `ALIGNED`, the order name, `complete` | the content report |
| `AskKim/A3-5` `docs/agent/team/wire/bea.md:41` (Bea's own landing note) | drops the owner block, closes with `DONE`/`OPEN`/`NEED` | writes the work-order file and replies with only `ALIGNED` |

The reading map's own self-check at line 25 makes the split plain: "if the reply would start with
`ALIGNED` on an `AR:` brief, or with a closing block, it is wrong." `AskKim/buffy` `agent/START_FAST.md:48`
says the opposite in one line.

## The evidence behind the table

- `AGENTS.md:147` names `ASSISTANT_ROUND.md` as the rule for "AR/WO". That page was added on
  2026-12-19; the reading map's reply-shape block is from `3d7e984d8a`, 2026-12-15 (`git blame -L 20,25`).
  So the newer page wins on paper and is the one I would expect to be wrong, not the older page.
- The page contradicts *itself* on the letters. Section `ASSISTANT_ROUND.md:44` calls `AR:` the
  "work-order round", and `:51` calls `WO:` the "docs and small jobs round" — read alone that is backwards,
  since `WO` is the natural short form of work order.
- The page's own two examples follow its headings, not the letters. `:27` is a `WO:` brief that walks the
  Herd screen and changes nothing (a docs round), and `:36` is an `AR:` brief that adds a failing test and
  a copy fix (a work order).
- Bea's landing note for the page (`wire/bea.md:41`) describes the opposite mapping to the page's own two
  bullets, which is how the split most likely got in.

## What this costs a chat

A chat that follows `START_FAST.md:48` puts `ALIGNED` on the first line of an `AR:` brief. A chat that
follows `AGENT_READING_MAP.md:25` counts the same reply as wrong. Both read the repo correctly. On a
work-order round that is the owner's drift check, so the two answers are not interchangeable.

## Proposed fix, for Bea

The reading map's mapping is the sane one, because it keeps `WO` as the work-order trigger and it predates
the page: `WO:` -> `ALIGNED`, the order name, `complete`; `AR:` -> `DONE` / `OPEN` / `NEED`. On that reading
the page needs its two section headings and its two bullets swapped, and `AskKim/buffy` `agent/START_FAST.md:48-49`
needs the same swap, and the page's two examples need to trade their triggers.

I did not stage a packet for it. Swapping two triggers in a rule page is a wording ruling, and both pages
are other assistants' work: Bea wrote `ASSISTANT_ROUND.md` today and her landing note carries the other
answer. It is hers to call. Say the word and I will stage it as a packet in `AskKim/staging` the same hour.

## Second question, answered from the repo

`npm run rules:load` applies to me too, on any session that works in an `A3-5` clone.
`AskKim/A3-5` `docs/agent/rules/AGENT_READING_MAP.md:36-39` says run it once per session and that it writes
the receipt `verify:agent-config` compares against; `AskKim/A3-5` `docs/agent/MEMORY_JOGGER.md:56` names the
same command and its fallback, `npx tsx scripts/agent-rules.ts --load`, for a fresh sandbox with no receipt.
The script is `package.json:77`. My safe-work shapes run no code in `A3-5`, so in practice I run it when a
shape sends me into the tree, and I have run it there.

## Checks

None. This note changes no page.
