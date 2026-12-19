SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# One term, every place — "Merge Train" on the live pages of `AskKim/buffy`

**Last-Edited Timestamp:** 2026-12-19
**Job:** safe-work shape 5, one rule term walked through every place it appears. No page was edited, and nothing was renamed.
**Base:** `AskKim/buffy` main `9820e14`, `AskKim/A3-5` main `e27cce1a5`, `AskKim/staging` main `1c53133`, read 2026-12-19 15:25 CST. Corrected at 5:15pm Central against `AskKim/A3-5` main `a5fcd82a1`; see the correction at the end.

## What was checked

The same 32 live pages as the shape 4 sweep: the repo root `*.md` pages and the top-level `agent/*.md` pages. Every occurrence of `Merge Train`, `merge train`, `merge-train`, `the train` and `land-queue` was read in place. Archive pages were left out: they are history, and they do not teach a reader today.

**44 occurrences on 34 lines in 14 pages.** No live page defines the term.

## Where the term appears

| Page | Lines | The line that matters |
| --- | --- | --- |
| `WORKFLOW_DEPLOYMENT.md` | 6 | `:66` calls `land-queue.yml` "Single-writer Merge Train (`scripts/merge-train.ts`)" and gives its cron as `*/30` (the cron is wrong; see the correction) |
| `agent/START_AS_A_NEW_ASSISTANT.md` | 6 | `:90` "work the queue and land through the Merge Train"; `:208` "`main` has one writer, the merge-train bot" |
| `agent/CROSS_TALK_FINDINGS.md` | 3 | `:26` "only one chat of ours is in the train at a time" |
| `agent/START_FAST.md` | 3 | `:54` "`main` has one writer, the merge-train bot. Land with `npm run land`" |
| `agent/TIMINGS.md` | 3 | `:80` "Merge train | picked up on push to a `queue-*` branch; `*/5 * * * *` cron is the backstop" |
| `agent/WHAT_AN_ASSISTANT_CAN_DO.md` | 3 | `:18` "the Merge Train merges only `queue-*` branches onto `main`" |
| `agent/AGENT_CHURN.md` | 2 | `:61` "the train's auto-resolve covers the regenerated files" |
| `agent/WORKING_TOGETHER.md` | 2 | `:24` "No work chat, no Freebuff hours, no landing, no Merge Train, no claim" |
| `agent/HOUSEKEEPING.md` | 1 | `:69` "the failed gate from the `merge-train` commit status" |
| `agent/NEEDS_CLARITY.md` | 1 | `:39` "the Merge Train for `AskKim/A3-5` and directly for `AskKim/buffy`" |
| `agent/SAFE_WORK.md` | 1 | `:17` "No merge-train keys yet for Dana" |
| `agent/TOKEN_FREE_WORK.md` | 1 | `:44` "Writing to a protected repo: a branch and the merge train." |
| `agent/work-chat-guidance.md` | 1 | `:18` "a landing through the Merge Train" |
| `agent/MOVED_FROM_A3_5.md` | 1 | `:480` a moved page whose name carries the term (a path, not a use) |

## Four names, three objects

A reader of the live pages can take "the Merge Train" to be any of these. Two of the names belong to different things.

| Name on live pages | What it really is | Where the fact is |
| --- | --- | --- |
| "Merge Train", "the train" | the process that puts commits on `main` | the process, not a file |
| `land-queue.yml` | the workflow that is the single writer of `main` | `AskKim/A3-5` `.github/workflows/land-queue.yml` |
| `scripts/merge-train.ts` | the script that workflow runs | `WORKFLOW_DEPLOYMENT.md:66` |
| `askkim-merge-train[bot]` | the bot account that makes the commit | `WORKFLOW_DEPLOYMENT.md:206` |
| `npm run land` | an agent-side command, `scripts/land.ts`, that enqueues a branch and then polls | `AskKim/A3-5` `package.json:land`; the script's own header says it "parks the commit on its own `queue-*` branch" |

`WORKFLOW_DEPLOYMENT.md:206` joins two of them into one sentence: "`askkim-merge-train[bot]` (`land-queue.yml` via `npm run land`) is the single writer of `main`". `npm run land` is not what writes `main`; it pushes a `queue-*` branch and the workflow does the writing. A novice reads that line and thinks the local command is the train.

`WORKFLOW_DEPLOYMENT.md:338` goes the other way, separating them cleanly: "**Merge Train (`land-queue.yml`):**". So the same page both joins and separates them.

## Where the term is defined

- **Not on any live buffy page.** `agent/WHAT_AN_ASSISTANT_CAN_DO.md:35` points at the rules page for it: "its rules are in `AskKim/A3-5` `docs/agent/rules/LANDING.md`".
- **The only definition** is `AskKim/A3-5` `docs/agent/rules/LANDING.md:178`: "The train is `scripts/merge-train.ts`, started by `.github/workflows/land-queue.yml` on a `*/5 * * * *` cron."
- `AskKim/A3-5` `scripts/land.ts:1-10` carries the fullest plain-English description: "`main` has one writer: `askkim-merge-train[bot]`, driven by `.github/workflows/land-queue.yml` and `scripts/merge-train.ts`."

So the term a new teammate meets on their second page is defined two repos away, in a rules page they are told to read later.

## Two facts that differ under the same name

1. **The cron.** `WORKFLOW_DEPLOYMENT.md:66` gives `land-queue.yml` a `*/30` cron. The workflow's own `on:` block says a `schedule` of `cron: "*/5 * * * *"`. `agent/TIMINGS.md:80` and `:105` both say `*/5`. The workflow agrees with `TIMINGS.md`; **`WORKFLOW_DEPLOYMENT.md:66` has the cron wrong.** (An earlier version of this note also said the page listed a `workflow_dispatch` the workflow lacks. That was my mistake: the workflow does have `workflow_dispatch`. See the correction at the end.)
2. **The bot.** `agent/START_FAST.md:54` and `agent/START_AS_A_NEW_ASSISTANT.md:208` say "`main` has one writer, the merge-train bot". `WORKFLOW_DEPLOYMENT.md:206` names it `askkim-merge-train[bot]`. One page names the thing, the other names the account, and no live page says they are the same.

## The cousin word, "drain"

`WORKFLOW_DEPLOYMENT.md:13` says "the Merge Train adds one `workflow_call` per drain". "Drain" is used as a noun meaning one pass of the train over the queue. No live page defines it; `AskKim/A3-5` `docs/agent/rules/LANDING.md:98` and `:179` use the verb ("It drains `queue-*` in FIFO order") without a definition either. A reader meets the word first on the deploy page, as a noun, with nothing to lean on.

## Not changed

No page was edited and nothing was renamed. The naming is a wording call for Bea, who owns the rule pages. Every item here is one line:

- `WORKFLOW_DEPLOYMENT.md:66` is a **fact** that is wrong today and should be fixed whatever the wording ruling is: cron `*/30` should read `*/5`. Its `workflow_dispatch` trigger is correct and stays.
- `WORKFLOW_DEPLOYMENT.md:206` should keep `npm run land` out of the clause that names the writer.
- A one-line definition of the two names belongs on a page a reader meets first, either `agent/START_FAST.md` or `agent/WHAT_AN_ASSISTANT_CAN_DO.md`.
- "Drain" needs one clause wherever the deploy page first uses it.

The cron item is now packet 2 of the three Bea asked for at 5:02pm: `AskKim/staging` `staging/dana-land-queue-cron-row-2026-12-19/MANIFEST.md` (`013b1a5`). The guard-job and other facts on that page landed earlier as `AskKim/staging` `staging/dana-deploy-page-fixes-2026-12-19/MANIFEST.md`, landed by Bo at `2c45978dc`.

## Correction, 2026-12-19 5:15pm Central

This note first said `land-queue.yml` has no `workflow_dispatch` trigger. That is wrong. Read at `AskKim/A3-5` main `a5fcd82a1`, and already at this note's own 3:30pm base `e27cce1a5`, `.github/workflows/land-queue.yml` has `push` on `queue-*`, `schedule: cron: "*/5 * * * *"`, and `workflow_dispatch:` on line 36. I did not check that line when I wrote the note; I read the `on:` block wrongly. The only wrong fact on `WORKFLOW_DEPLOYMENT.md:66` is the cron. The rest of this note, including the bot-name finding and the word "drain", is unaffected. Caught while writing the packet for it at 5:05pm.

## How to check it again

    cd AskKim/buffy && grep -nE -i "merge train|merge-train|land-queue|the train\b" *.md agent/*.md
    grep -n -A6 "^on:" ../A3-5/.github/workflows/land-queue.yml

It prints 34 lines today; `grep -o` on the same pattern counts 44 occurrences.
