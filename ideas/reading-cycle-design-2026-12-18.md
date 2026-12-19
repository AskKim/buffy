# Reading cycle — first draft, 2026-12-18

What Kim asked for on 2026-12-18: sort the pages into two kinds, one that an assistant reads for content (warm read) and one that it only needs to be aware of, then split the warm reading into two blocks a day over a three or four day cycle. A new page slots into a block. From there the memory jogger and the new team starter get their update.

Status: decided 2026-12-19 by Bo on Kim's word (see Decisions at the end). The building chat lands the rule page, jogger line, starter, timings row and check. The block times sit in the shared timings page (`AskKim/buffy` `agent/TIMINGS.md`).

## The two kinds of memory

- Warm read: read the page top to bottom. These are the pages that shape a decision on an ordinary day: the rules that bind, reply shapes, landing, memory, ownership, team state, lessons, the jogger and the start page.
- Awareness check: confirm the page is there and has not changed in a way that touches you, without reading the whole page. These are the state pages, findings pages, reports, and reference rules read only when a task touches them.

Sizes are bytes on main `46672c14d`, for one rough guide to block weight. About 40 KB reads in a few minutes.

## Warm-read blocks

Four days, two blocks a day: one in the morning slot after the 07:00 start-page recheck, one in the afternoon slot after the 13:00 poll (Central). Every warm page is read once per cycle. Paths below name the A3-5 copy; pages moved to `AskKim/buffy` on 2026-12-18 are read there. The rule page lists the current path of every page.

### Day 1 morning — the core
- `docs/agent/MEMORY_JOGGER.md` (7 KB)
- `docs/agent/rules/START_FAST.md` (6 KB)
- `docs/agent/rules/START_AS_A_NEW_ASSISTANT.md` (20 KB)
- `docs/agent/rules/WORKING_TOGETHER.md` (6 KB)

### Day 1 afternoon — how a brief and a reply work
- `docs/agent/rules/AGENT_READING_MAP.md` (8.5 KB)
- `docs/agent/rules/ASSISTANT_ROUND.md` (3.7 KB)
- `docs/agent/rules/WORK_ORDER_PROTOCOL.md` (16 KB)
- `docs/agent/rules/PLAN_LIFECYCLE.md` (7 KB)
- `AskKim/buffy` `agent/IDLE_WORK_SHAPES.md`

### Day 2 morning — changes and landing
- `docs/agent/rules/LANDING.md` (31 KB)
- `docs/agent/rules/HOUSEKEEPING.md` (6 KB)
- `docs/agent/team/HANDS_OFF.md` (2 KB)
- `docs/agent/rules/RECAP.md` (3 KB)

### Day 2 afternoon — who decides and where we stand
- `docs/agent/team/DECISIONS.md` (20 KB)
- `docs/agent/team/RULINGS_2026-12-13.md` (9 KB)
- `docs/agent/team/OWNERSHIP.md` (2 KB)
- `docs/agent/team/STATE_OF_PLAY.md` (8 KB)

### Day 3 morning — proof and measuring
- `docs/agent/rules/MEASURING.md` (14 KB)
- `docs/agent/rules/DOC_CLAIMS.md` (6 KB)
- `docs/agent/rules/DOC_INDEX_ROWS.md` (4 KB)
- `docs/agent/rules/MEMORY_AND_JUDGEMENT.md` (4 KB)

### Day 3 afternoon — the team channels and bridges
- `docs/agent/team/README.md` (8 KB)
- `docs/agent/team/CHANNEL.md` (12.5 KB)
- `docs/agent/team/MISC_BRIDGE.md` (11 KB)
- `docs/agent/team/ASK.md` (2.4 KB)
- `docs/agent/team/WIRE_HOWTO.md` (5 KB)
- `AskKim/buffy` `agent/work-chat-guidance.md` and `agent/chat-with-buffy-guidance.md`

### Day 4 morning — the job rules
- `docs/agent/rules/SHAPES_AND_WORDS.md` (6 KB)
- `docs/agent/rules/RULE_DETAILS.md` (10 KB)
- `docs/agent/rules/WORKER_UPDATE.md` (4 KB)
- `docs/agent/rules/NIGHTLY_UPKEEP.md` (2.4 KB)
- `docs/agent/rules/WEEKLY_DOC_SWEEP.md` (2.8 KB)
- `docs/agent/rules/ORPHAN_DOCS_AND_RETIRED_WAKE_CARDS.md` (3.5 KB)
- `docs/agent/rules/OWNER_REGISTER_DIGEST.md` (4 KB)

### Day 4 afternoon — the role and the lessons
- `docs/archive/agent/LESSONS_BUFFY_B_2026-12-13.md` (9 KB)
- `docs/agent/rules/WHAT_AN_ASSISTANT_CAN_DO.md` (3 KB)
- `docs/agent/rules/START_HERE.md` (3.3 KB)
- `docs/agent/rules/PLATFORM_SHELLS.md` (3.2 KB)
- `docs/agent/rules/HIDE_MODULE.md` (6.7 KB)
- `docs/agent/rules/MODULE_FIELD_HOMES.md` (6.5 KB)
- `docs/agent/rules/MODULES_AND_OVERLAPS.md` (9.3 KB)

## On-demand pages (read only when the task touches them)

These are rules, but each one is for a particular kind of job. They stay out of the cycle so it never becomes a pile of forced reading:

`COVERAGE.md`, `SWEEP_RULED_OUT_AND_PHASES.md`, `ARCHITECTURE_PASS.md`, `FULL_SWEEP_RUNBOOK.md`, `OLD_DEVICE_AND_BROWSER_FLOOR.md`, `BROWSER_EVIDENCE.md`, `SILENT_CATCH_REASONS.md`, `PLATFORM_RULES_FINDINGS.md`, `FRIEND_TEST_KIT.md`, `REFACTOR_PLAN_WORKSPACE_STORE.md`, `ENGINE_REPO_SETUP.md`, `ENGINE_DIGEST.md`, `LIVE_HOSTING_AND_TOPOLOGY.md`, `IOS_STORAGE_ROUTING.md`, `PEDIGREE_FROM_BACKUP.md`, `PEDIGREE_EXPRESS_PLAN.md`, `AI_STUDIO_FAST_BOOT.md`, `ALPHA_3_RELEASE_READINESS.md`, `OFFLINE_DEEP_LINKS.md`, `FRIEND_READY_FLOOR.md` (kept on the closing-a-row step, as now), the work-order files in `docs/plans/`, and `docs/agent/state/REMAINING_WORK.md`.

## Awareness check

A short daily pass, not a read:
- Check the newest state and findings rows in `docs/agent/README.md` and `docs/README.md`, and read only the pages that touch your current work.
- Check the newest entries in `docs/agent/team/STATE_OF_PLAY.md` and `docs/agent/team/RULINGS_*.md` (these also get the warm read).
- Recall the page exists; the pointer stays in `MEMORY_JOGGER.md` or the start page.

State pages (369) and findings pages (204) stay awareness only. They are not in the cycle.

## Missed blocks and new pages

- A block is a slot in a queue, not a calendar alarm. If a chat is deep in work, or Kim is away for a whole day, the next free block takes the oldest unread group. Nothing is skipped and nothing jumps ahead.
- Two blocks a day is the target, not a cap that forces a read in a bad moment.
- A newly created warm page joins the group that fits its topic; its name goes into that group on the day it lands.
- A chat working only one order still reads its group, because the rules cover every kind of chat.

## What changes when this lands

1. A new rule page `docs/agent/rules/READING_CYCLE.md` holds the eight groups and the queue rule.
2. `MEMORY_JOGGER.md` gets one line naming the cycle page and the two block times, and drops any line that repeats it.
3. The new team starter leads each group with its own name, so a fresh assistant starts at Day 1 morning.
4. The shared timings page names the two blocks in its reading-cycle row.
5. Snapshots of page paths and sizes in the rule page are checked by one small script, so a moved or renamed page fails the check.

## Decisions (2026-12-19)

Kim gave Bo the calls on 2026-12-19, in her words: "none of that really matters to me except the end goal. that's not really a decision that I need to make. you know better than I do how your memory works ... don't hesitate to make these calls, I've got your back." Bo decided:

- **It goes ahead:** one shared cycle for the whole team, the same order for every seat. A fresh assistant starts at Day 1 morning.
- **Block times:** two slots a day in Central time: the morning slot right after the 07:00 start-page recheck, and the afternoon slot right after the 13:00 poll. A slot is a queue position, never a calendar alarm: a chat deep in work takes the next slot, oldest unread group first, and evening work hours carry no reading block.
- **Heavy blocks rebalanced:** `BROWSER_EVIDENCE.md` moves to the on-demand list, because it is read only for a screen-check task. `MEMORY_AND_JUDGEMENT.md` moves from Day 2 afternoon to Day 3 morning. Day 2 afternoon is then about 39 KB and Day 3 morning about 28 KB; nothing else moves.
- **Paths:** sizes above are from the old main and are a rough guide only; the rule page names each page's current path and a check confirms every path exists.
