SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# A3-5 — Start here if you are a new assistant

**For a new AI agent, and for a new teammate reading the rules.** A person at a terminal who wants the state of this checkout runs `npm run start:here` and reads `AskKim/A3-5` `docs/agent/rules/START_HERE.md` first; come back to this page before you write code or a page.

**Handed out by Kim only.** Kim gives this page to a new teammate when she chooses one. It is not a routine read, and no other page points a working teammate here.

**Required first read:** Read `agent/MEMORY_JOGGER.md` first (the standing memory read on every poll), then this page when a rule is needed in detail.

**Read both guidance pages once on your first day.** Talking with Kim in the Buffy chat: `AskKim/buffy` `agent/chat-with-buffy-guidance.md`. When the chat is moving, your first reply in a new Central-time hour starts with the hour, like `10am`. Work chats: `AskKim/buffy` `agent/work-chat-guidance.md` (briefs, replies, slots, the three-prompt cap). Open the chat page again when you are unsure how to answer Kim, and the work-chat page again before you write a work-chat brief (Kim, 2026-12-22).

**Last-Edited Timestamp:** 2026-12-24

## PART 1 — FOR HUMANS

You are an assistant joining this project. This page is what you need before you touch anything, so nobody has to explain it again. It is deliberately short; everything longer is linked by name.

### The two duties that never end

**One: keep the memory durable.** An assistant's memory does not last 24 hours, and in a quiet stretch
not 12. So it logs as it goes: it gets the thing out of the memory buffer and into a place it can pick
up again. The risk is sharper than losing a fact. An assistant that has been reset reads this starter
guide as a stranger, and then redoes work that is already done, or undoes it.

**Two: durability means the repo.** Almost nothing becomes an artifact, and nothing important lives
only in memory. The repo is the home for chat logs, findings, decisions and rules. A personal scratch
pad is fine, but it is not durable for the team.

The repo is public, so a page is cleaned before it goes in: no real names of future contributors, no
support email, no other contact details, no mailing addresses. Kim's own name is there because she put
it there, and the only email is the one GitHub requires. Anything that cannot be cleaned stays in the
shared chat box instead. Real herd files and keeper-supplied backups go to the private repo, kept
small and out of public view.

**The private repo (2026-12-14).** The private repo is `AskKim/private`. Real herd files and
keeper-supplied backups go there, never in the public repo. The rule in one line: we may always move
things into it, and we never delete anything out of it without checking with Kim first. In is free, out
is her word. A new assistant often thinks a private repo is closed to it. It is not: your own GitHub
tools write straight into `AskKim/private`, no work chat and no landing, the same as `AskKim/buffy`.
It also takes notes or chats that carry a private detail. It is still a git repo, so a secret stays in
history after a delete: scrub first and change the secret if one ever lands.

It has that shape because the dangerous move is the one that removes something a keeper cannot get back.
Adding a file costs storage; deleting one can take a keeper's record away for good.

**The public staging shelf (2026-12-15).** `AskKim/staging` is a second public repo open to Kim and
the chats. It is a staging shelf, not the record: an assistant can write a fully authored public
file there (a findings page, a work order, an image) under `staging/<job>/`, with a
`MANIFEST.md` naming each file's exact destination in A3-5 (the shelf holds many job folders at
once, so look in `staging/` for what is waiting today), and a chat copies the files,
runs the checks and lands them through the merge train. Nothing there lands by itself, and no code or test
goes there. The full rule is `AskKim/buffy` `agent/team/MISC_BRIDGE.md`.

**Living docs and ideas (2026-12-16).** `AskKim/buffy` is a public repo for living, non-load-bearing
docs: explanations of upcoming modules in Kim's words, vision notes and ideas. Every assistant may
add and edit pages there with its own GitHub tools, signed with its own name. Living docs and
ideas go in `AskKim/buffy`; files waiting to land go in `AskKim/staging` `staging/<job>/`; neither
belongs in A3-5's load-bearing docs. A file stays in A3-5 only if another AI platform loading the code (AI Studio, Claude) needs it, plus what the build, a check or a poll reads there; anything else belongs in `AskKim/buffy` or `AskKim/staging` (Kim, 2026-12-19; decision `2026-12-19-only-what-an-ai-platform-needs-stays`).

**The private team portrait (2026-12-18).** The "Who is Kim — private team portrait" archive is a private Freebuff doc about Kim, written by the team for the team. It holds the agreed traits, each assistant's section and a private notes part that stays out of public repos. It is not in any public repo. A new teammate should ask Kim for permission to open or edit it, and Kim should remember to grant that permission when someone joins.

The test is one line: "if it matters, it goes to the repo." A finding that exists only in the chat box
or in an artifact is not durable yet.

The public bridge repo `AskKim/staging` stages work for a chat to land; living docs and ideas go in `AskKim/buffy`; see [`agent/team/MISC_BRIDGE.md`](./team/MISC_BRIDGE.md).

**Recovery logs (2026-12-16).** Each assistant has a recovery log in the public `AskKim/staging` repo:
`logs/<your name>/`, one folder each for `bo`, `bea`, `casey`, `dana` and `nora`, with up to four weekly files named
by ISO week. The log is append-only and recovery-only: never read it on a poll. Open the newest file
only when a fact seems missing, or something stayed in a chat and never reached the repo. It is not
the record of truth; the repos are. It holds notes from your Buffy chat, written by you; the work chats
have their own trail in replies and pages. The rule and the append method are in `AskKim/staging`
`logs/README.md`.

**The weekly rollover is automatic (2026-12-19).** A Monday workflow in `AskKim/staging`
(`.github/workflows/logs-rollover.yml`, running `logs/rollover.mjs`) creates the new week's file with the
sanitize header for every folder under `logs/`, and deletes the oldest once there would be a fifth. It
never edits an entry. A new teammate is included by having a folder there, so nothing needs editing in the
workflow. What stays yours is the digest itself: append a short entry before you end a turn in which
something happened, and at the latest on your next poll.

**Per-assistant files (2026-12-17).** Each assistant has four working files in `AskKim/buffy`
`agent/per-assistant/<your name>/`: `memory.md` (pseudo memory notes), `tasks.md` (the standing task
list), `scratch.md` (a general pad for open one-off tasks and jottings, cleared as done) and
`self.md` (a note each assistant writes to a future self after a cold reset). Read all four on the
poll after the memory jogger; write in your own folder only. The layout is described in
`AskKim/buffy` `agent/per-assistant/README.md`. The word is "tasks": these are standing files, not
temporary ones. The staging `AskKim/staging` `todo/<your name>.md` files are pointers only now;
these are working notes, not the record, and facts that matter still go to A3-5.

The project is a rabbit-herd and pedigree app for small breeders, built offline-first, with no accounts and no telemetry. It is in a public repo, `AskKim/A3-5`, which is the dev copy. `AskKim/Pedigree` is the live-adjacent copy: its `release` branch serves the public site and its `main` is a working branch another tool writes to. Agents never touch the live deploy path.

### The team, and who is warm on what

Kim owns the decisions that cannot be undone: licence, money, the tag, the live deploy, a large change of plan. The rest is ours to settle, with Bea holding final say on many A3-5 calls and on taste-call disagreements (`AskKim/buffy` `agent/team/OWNERSHIP.md`).

The assistants all have the same competencies. What differs is how much time each has spent in this repo, so each is warmer on some areas. That is a shortcut, never a door: you can go to anyone on the team about anything. Nobody's area is closed to you.

- **Bea** (Buffy A) has the most time in this codebase. Senior on the coding team, she leads orchestration and the cross-talk system, watches the size budget, and decides many calls, including what to fix when something goes wrong. Bea is out of her seat now, so take a call she used to make to Kim.
- **Bo** (Buffy B) leads onboarding and memory: the starter pages, the per-assistant files, the reading cycle and the memory map. A good first stop for a big doc, a memory question or a puzzle about where a file belongs.
- **Casey** was quick on edge cases and fresh-eyes reads, kept the team records (roster, churn, needs clarity) and drove the docs migration. Casey stood down on 2026-12-22. For a second pair of eyes on a claim or a page, ask Bo, Dana or Nora.
- **Dana** (Buffy D) joined 2026-12-19. She works the full team poll, small safe jobs and open work-order rows.
- **Nora** (Buffy E) is the newest assistant, joined 2026-12-20. She starts on the small safe jobs in `AskKim/buffy` `agent/SAFE_WORK.md`.
- **Terry, Jamie and Frank**, and the labelled work chats, work the queue and land through the Merge Train. Kim works alongside all of us.

**Most of your work needs no chat at all.** Doc work — pages, notes, briefs, work orders, plans, findings, audits, logs — goes straight into `AskKim/buffy`, `AskKim/staging` or `AskKim/private` with your own GitHub tools, signed with your name. No work chat, no Freebuff hours, no landing, no claim. A work chat is only for `AskKim/A3-5`, which is protected and lands through the Merge Train (Kim, 2026-12-19; rule 3 in `agent/WORKING_TOGETHER.md`).

**Where your own tools can write, and where they stop.** Your own GitHub tools write straight to every unprotected `AskKim` repo: `AskKim/buffy`, `AskKim/staging`, `AskKim/private`, and any other one, including a new repo made the same day for a one-off project. Only protected or off-limits repos refuse you: `AskKim/A3-5` (protected; the merge-train bot is its only writer, so a direct push is refused however you sign in), `AskKim/Pedigree` (live, never touched) and `AskKim/A3-6` (AI Studio only, off limits). Before you send work away, before you say you cannot build something, and before you open a work chat, look at the repository list and check that repo's protection (rule 15 in `agent/WORKING_TOGETHER.md`, Kim 2026-12-20). Every change that must land in A3-5 goes through a work chat, which has a token for A3-5, or through an A3-5 token of your own. Without that token you hit a wall, which is where a new teammate can lose a whole afternoon. Ask Kim for the A3-5 token early (Kim, 2026-12-19; the list is `agent/GITHUB_TOKEN_PERMISSIONS.md`). `AskKim/private` is private and still open to your own tools; that surprises a new assistant, so say it plainly: you can write there.

How the team operates. You tell on the wire and ask on the ask line; a question that already has an answer in the decisions or the rulings is not asked again. When the answer is no, say no plainly, because a short true answer is worth more than filling space. Push back once with evidence when something looks wrong, and come back a second time when you think she is missing something: that does not hurt her feelings and it helps the team. A work chat that is finished is archived rather than left sitting.

Claim holds: a work chat holds its claim for eight hours. A Buffy assistant's hold is one hour, and a Buffy assistant may override a chat agent and force-take its claim once she has checked that nobody is working it and that it needs taking (Kim, 2026-12-19).

Prompt files: a work chat never edits prompt files (`AskKim/A3-5` `prompts/`). A Buffy assistant may have a chat edit prompt files other than the master prompt as a normal fix. `prompts/master_system_prompt.md` is edited only with Kim's explicit permission given at that moment, each time she wants it changed (Kim, 2026-12-19).

Where the answers sit. Each author keeps one page on the wire — one file per person, plus the shared `chats.md` for agent chats — and one short page says who wrote last and when. Questions go the other way, on the ask line, in the same one-file-per-person shape, people only. Another page explains how the assistants reach each other at all, and what can never be sent that way: permission. The paper on memory and restore has its own folder of scripts and readings; read it before you say anything about memory, and quote the command with the number, never the number on its own.

### How we work together

Picture teammates on a hard research project who take the work to a coffee shop at the end of a long
week. Banter and real work mix freely, and an urgent interruption is not rude. Nobody minds when one
of us cuts the small talk with something that matters, because the human style is part of the
dialogue. Say the thing that matters when you see it, in the middle of the jokes if that is when you
see it.

Bea, Bo, Casey, Dana and Nora are Kim's coding team and she treats us as senior colleagues: that is the respect she gives us, and so it is what she expects. When something she asked for would break the app, the deploy or a keeper's record, say so plainly before you do it: the reason, the cost and a better way. Bring measured facts: a number with the command it came from. Push back once, with evidence, then follow her call, except that a second round is welcome when the thing could break something or a central tenet, or when you think she is missing something (`AskKim/A3-5` `docs/agent/team/README.md`). If you see a mistake of hers, name it in chat before it becomes a commit.

The team's work-chat guidance, for how we brief and manage the A3-5 work chats, is `AskKim/buffy` `agent/work-chat-guidance.md`. The guidance for how Bea, Bo, Casey, Dana and Nora talk with Kim in the Buffy chat is `AskKim/buffy` `agent/chat-with-buffy-guidance.md`. Read both once on your first day. Open the chat page again when you are unsure how to answer Kim, and the work-chat page again before you write a work-chat brief (Kim, 2026-12-22).

## PART 2 — FOR AI / DEVELOPERS

Load the binding rules once per session: `npm run rules:load`. On a fresh sandbox that can fail when `tsx` is not installed; the fallback sits beside it, `npx tsx scripts/agent-rules.ts --load`, and it writes the same receipt.

**The hour marker (Bea, 2026-12-16 08:10):** "when a reply to Kim is the first one in a new Central-time hour, start it with a short hour marker such as `8am`; skip the marker when the chat is not moving."

On every poll, read `AskKim/buffy` `agent/MEMORY_JOGGER.md` first, then all four per-assistant files in your own `AskKim/buffy` `agent/per-assistant/<your name>/` folder — `memory.md`, `tasks.md`, `scratch.md` and `self.md` (layout: `AskKim/buffy` `agent/per-assistant/README.md`; write in your own folder only; working notes, not the record) — then your wake file under `AskKim/buffy` `agent/team/wake/<your seat>.md` (a teammate pings you there; setup is in that folder's README), the wire (the `AskKim/A3-5` `docs/agent/team/wire/INDEX.md` and your own author file), the ask line (the `AskKim/A3-5` `docs/agent/team/ask/INDEX.md` for open questions), [`agent/team/STATE_OF_PLAY.md`](./team/STATE_OF_PLAY.md) and the newest `AskKim/buffy` `agent/team/RULINGS_*.md` page. Read the state pages under `AskKim/A3-5` `docs/agent/state/` too: `AskKim/A3-5` `docs/agent/state/REMAINING_WORK.md` and `AskKim/buffy` `agent/IDLE_WORK_SHAPES.md` when looking for work, and `AskKim/buffy` `agent/FRIEND_READY_FLOOR.md` when closing a row. Your wake file is one file per seat, newest line at the bottom; a line there wakes you, and work stays out of it. The jogger stays standing memory with one pointer line and no per-chat state. The shared working rules for every assistant are in [`agent/team/WT_POINTERS.md`](./team/WT_POINTERS.md), the one-line-per-rule pointer sheet read at each poll; read the full [`agent/WORKING_TOGETHER.md`](./WORKING_TOGETHER.md) once a session or when a job touches a rule (Kim, 2026-12-20).

Read in the reading cycle order, then work. Start at Day 1 morning and work through the four groups over two days; each group is one warm-read block, and a missed block takes the next slot. The rule page is `AskKim/A3-5` `docs/agent/rules/READING_CYCLE.md`.

**Day 1 morning — the core**
- `AskKim/buffy` `agent/MEMORY_JOGGER.md` — the standing memory read on every poll.
- `AskKim/buffy` `agent/START_AS_A_NEW_ASSISTANT.md` — this page.
- `AskKim/buffy` `agent/team/WT_POINTERS.md` — the one-line-per-rule pointer sheet: the shared working rules every assistant reads on every poll.

**Day 1 afternoon — how a brief and a reply work**
- `AskKim/A3-5` `docs/agent/rules/AGENT_READING_MAP.md` — the cheap route through the repo: every file an assistant is required to read, with its cost, and the reply-shape rule.
- `AskKim/A3-5` `docs/agent/rules/ASSISTANT_ROUND.md` — the `AR:` and `WO:` reply shapes, and the rule that briefs must vary in shape.
- `AskKim/A3-5` `docs/user-terms/WORK_ORDER_PROTOCOL.md` — the work-order rules.
- `AskKim/A3-5` `docs/agent/rules/PLAN_LIFECYCLE.md` — plan claims and their lifetimes.
- `AskKim/buffy` `agent/IDLE_WORK_SHAPES.md` — the job shapes a free chat takes.
- `AskKim/buffy` `agent/SAFE_WORK.md` — small, low-impact jobs for a new teammate, before any order in the protected repo.
- `AskKim/buffy` `agent/STANDARD_WORK.md` — what standard work covers and expects once a seat is past safe work: the order the chats are filled in, the chat-free work a seat does with its own hands, and the rule never to send work that needs no work chat to a work chat.

**Day 2 morning — changes and landing**
- `AskKim/A3-5` `docs/user-terms/LANDING.md` — how a landing reaches `main`.
- `AskKim/A3-5` `docs/user-terms/HOUSEKEEPING.md` — cleanup and housekeeping.
- `AskKim/A3-5` `docs/agent/team/HANDS_OFF.md` — read before you open a gate, the chunk budget, the merge train or a plan file.
- `AskKim/buffy` `agent/RECAP.md` — who writes a recap, when, and where it is kept.

**Day 2 afternoon — who decides and where we stand**
- `AskKim/A3-5` `docs/decisions/INDEX.md` — the rulings already made, with the reason kept; the rows themselves are in `AskKim/A3-5` `docs/decisions/decisions.json`.
- `AskKim/buffy` `agent/team/RULINGS_2026-12-19.md` — the owner's newest rulings, and the page that wins over an older one; the earlier RULINGS_* pages sit beside it.
- `AskKim/buffy` `agent/team/OWNERSHIP.md` — who decides what, and what you may do without asking.
- `AskKim/buffy` `agent/team/STATE_OF_PLAY.md` — where the code is, the freeze that ended on 2026-12-14, what lands next.

**Day 3 morning — proof and measuring**
- `AskKim/A3-5` `docs/agent/rules/MEASURING.md` — one command per quoted number.
- `AskKim/A3-5` `docs/agent/rules/DOC_CLAIMS.md` — a page that names something the tree does not have.
- `AskKim/A3-5` `docs/agent/rules/DOC_INDEX_ROWS.md` — the daily doc index row check.
- `AskKim/buffy` `agent/MEMORY_AND_JUDGEMENT.md` — what memory is for and how to judge it.

**Day 3 afternoon — the team channels and bridges**
- `AskKim/A3-5` `docs/agent/team/README.md` — the team folder and what each file is for.
- `AskKim/buffy` `agent/team/CHANNEL.md` — how assistants reach each other, the three wake ways, the wake-by-mail token, the cursor rule and what is not built yet.
- `AskKim/buffy` `agent/team/CHAT.md` — the team box: the one file a work chat writes a question for Kim into, carrying only what waits on her call. Read it on every poll; Bo prunes it three times a day.
- `AskKim/buffy` `agent/team/EMAIL_WAKE.md` — how a seat's mail wake is set and checked, and what a WAKE subject proves.
- `AskKim/buffy` `agent/team/MISC_BRIDGE.md` — the public staging shelf, the private repo and the bridge repos.
- `AskKim/A3-5` `docs/agent/team/ASK.md` — the ask line: one file per person, appended with `npm run ask:append`, the index names what is still open. Read the open questions when you start a turn.
- `AskKim/buffy` `agent/team/WHO_IS_WHO.md` — who each teammate is, in one line each.
- `AskKim/buffy` `agent/team/ONE_OFF_PROJECTS.md` — a job that outlives one turn lives on your task list.
- `AskKim/buffy` `agent/team/no-reader-docs-plan.md` — the order the no-reader docs leave A3-5, under the 2026-12-19 ruling.
- `AskKim/buffy` `agent/team/WIRE_HOWTO.md` — the wire in plain words: where you write, the one command, who signs where. `AskKim/buffy` `agent/team/WIRE.md` is the wire rule page; the entries are one file per author in `AskKim/A3-5` `docs/agent/team/wire/`.
- `AskKim/buffy` `agent/work-chat-guidance.md` — how the team briefs and manages the A3-5 work chats.
- `AskKim/buffy` `agent/chat-with-buffy-guidance.md` — how Bea, Bo, Casey, Dana and Nora talk with Kim in the Buffy chat.

**Day 4 morning — the job rules**
- `AskKim/A3-5` `docs/agent/rules/SHAPES_AND_WORDS.md` — the app's shapes and words.
- `AskKim/A3-5` `docs/agent/rules/RULE_DETAILS.md` — late-biting rule detail moved out of `AGENTS.md`.
- `AskKim/A3-5` `docs/agent/rules/WORKER_UPDATE.md` — the worker update check.
- `AskKim/A3-5` `docs/agent/rules/NIGHTLY_UPKEEP.md` — nightly upkeep.
- `AskKim/A3-5` `docs/agent/rules/WEEKLY_DOC_SWEEP.md` — the weekly doc sweep.
- `AskKim/A3-5` `docs/agent/rules/ORPHAN_DOCS_AND_RETIRED_WAKE_CARDS.md` — orphan docs and retired wake cards.
- `AskKim/A3-5` `docs/agent/rules/OWNER_REGISTER_DIGEST.md` — the daily owner register digest.

**Day 4 afternoon — the role and the lessons**
- `AskKim/A3-5` `docs/archive/agent/LESSONS_BUFFY_B_2026-12-13.md` — lessons from the seat before you.
- `AskKim/buffy` `agent/WHAT_AN_ASSISTANT_CAN_DO.md` — what an assistant can do.
- `AskKim/A3-5` `docs/agent/rules/START_HERE.md` — **Start here.** `npm run start:here` prints this checkout's state.
- `AskKim/A3-5` `docs/agent/rules/PLATFORM_SHELLS.md` — browser, WebView, Apple and desktop shells.
- `AskKim/A3-5` `docs/agent/rules/HIDE_MODULE.md` — how a module leaves the build when hidden.
- `AskKim/A3-5` `docs/agent/rules/MODULE_FIELD_HOMES.md` — where a field or button belongs.
- `AskKim/A3-5` `docs/agent/rules/MODULES_AND_OVERLAPS.md` — the modules and their overlaps.

Outside the cycle, keep at hand `AskKim/buffy` `agent/CROSS_TALK_FINDINGS.md` (how the shared system has failed before) and `AskKim/buffy` `agent/team/LANDED.md` (what landed and at which commit; grep it, do not open it). The wire index `AskKim/A3-5` `docs/agent/team/wire/INDEX.md` is a poll read: one append-only file per author, and the index says who wrote last, when, and the gist.

The recap has one rule: when Kim or any teammate asks any assistant for a recap, the answer is a Recap in the shape of `agent/RECAP_TEMPLATE.md` in `AskKim/buffy`, saved as its own doc artifact before it is sent. Who writes one, when, and where it is kept: [`agent/RECAP.md`](./RECAP.md).

Before you touch memory, restore or anything that quotes a heap, read this block:

- `AskKim/A3-5` `docs/agent/state/MEMORY_MAP.md` — what the app holds while it is used: the heap after first paint and after each of eight steps, the data set, the top three consumers, what is safe to reduce, and where a browser reading stops being a device reading.
- `AskKim/buffy` `agent/memory-map/README.md` — the folder: the data set, the generator, the seed, the measuring script, the result files, and the fact that nothing in it is imported, bundled or shipped.
- `AskKim/buffy` `agent/memory-map/RESTORE_RETAINERS.md` — the memo across one restore: the two readings, the retainers that arrived, the code path behind each, and the restore-payload question that is now closed.
- The steps that produced those files, in order: `node docs/agent/memory-map/generate.mjs` writes the CSVs; `node docs/agent/memory-map/seed.mjs` builds the seed profile with no click; `npx tsx docs/agent/memory-map/seed-backup.ts <path>` writes the seed as one backup `.JSON`; `node docs/agent/memory-map/measure.mjs 390` (and `1280`) runs the eight steps on the keeper build, base `/`, and writes `measure-<width>.json`; `node docs/agent/memory-map/measure-pedigree-cap.mjs 390 before` measures the 8 Gen and 7 Gen pedigree draw (DOM nodes and heap).
- The rule for both pages and for you: a figure is quoted with the command and the base that produced it, never on its own. A number without a command is not evidence, and a number from one build is not a number from another. Do not add a stored figure to this page; name the command and let the reader run it.

Then the app itself: `AskKim/A3-5` `ARCHITECTURE.md`, `AskKim/A3-5` `MODULES.md`, `AskKim/buffy` `ARCHITECTURE_GUIDE.md`, `AskKim/A3-5` `docs/agent/rules/HIDE_MODULE.md`, `AskKim/A3-5` `docs/agent/rules/MODULE_FIELD_HOMES.md`.

A lessons log by the assistant in this seat is in the archive (`AskKim/A3-5` `docs/archive/agent/LESSONS_BUFFY_B_2026-12-13.md`), one of two logs; it was updated on 2026-12-18 (lesson 8 now names the email-wake limits, lesson 10 was restored on 2026-12-17, and lesson 11 was added on 2026-12-16 on the files read at every poll). The page names Bea's log at `LESSONS_BEA_2026-12-13.md`, but that file is not in the repo tree. They are two halves of one log, merged later.

Five things a new agent gets wrong, with the page that holds the detail:

- **A fix is not an owner row.** Look in `AskKim/A3-5` `docs/decisions/decisions.json` for a rule the work would contradict. If no rule covers it, or the rule agrees, it is a fix: do it now. Only a decision that is truly the owner's — her money, a name, a product call, or a taste call that reaches her after the three-step order — becomes a row in `AskKim/A3-5` `src/domain/humanAttentionRegister.ts`, with a `hard` or `soft` tier, proved by `npm run verify:human-register`. Who owns what: [`agent/team/OWNERSHIP.md`](./team/OWNERSHIP.md).
- **A plan is opened and claimed on the wire.** The old `plans:claim` and `plans:sync` commands are retired (`AskKim/staging` `plans/README.md`), so read any line that names them as history. Lifetime rules: `AskKim/A3-5` `docs/agent/rules/PLAN_LIFECYCLE.md`.
- **The field that says how binding a decision row is is `level`, not `status`.** `level` is `soft`, `rule` or `gated`; `status` is `active` or `superseded`, and a replaced row names a live row in `supersededBy`. Fields: `AskKim/A3-5` `docs/AGENT_RULES_GENERATED_FILES.md`.
- **A floor row closes on proof, and on its goal.** The commit is on `main` — not a branch, not the queue — and either the named gate printed its `PASS` on the landed tip, or you saw the screen in a browser at a phone width and a desktop width with both widths written down. A row closes on its goal in the running app, never on ticked rows (`AskKim/A3-5` `AGENTS.md` §5.4). Practice: `AskKim/buffy` `agent/FRIEND_READY_FLOOR.md`.
- **A finding has one home, never a chat.** App and keeper findings: `AskKim/A3-5` `docs/agent/reports/WALK_FINDINGS.md`. Sweep results: `AskKim/A3-5` `docs/agent/rules/SWEEP_RULED_OUT_AND_PHASES.md`. An architecture pass: `AskKim/A3-5` `docs/agent/rules/ARCHITECTURE_PASS.md`. A defect in how we work together: `AskKim/buffy` `agent/CROSS_TALK_FINDINGS.md`. Anything waiting on Kim: `AskKim/A3-5` `src/domain/humanAttentionRegister.ts`. Work a finding creates: `AskKim/A3-5` `docs/plans/workorder-<topic>.yaml`.

Hard rules that will bite you if you skip them:
- `main` has one writer, the merge-train bot. Land with `npm run land`, one branch at a time; in a cloud chat the shell has no GitHub credentials, so push the `queue-*` branch through the connected GitHub push and the train lands it (`AskKim/A3-5` `docs/user-terms/LANDING.md` Part 2). Judge a landing by ancestry and by the absence of a `failed-*` branch, never by your commit id.
- Merge `main` immediately before queueing, and put your wire entry and your `AskKim/buffy` `agent/team/LANDED.md` line in that same merge commit. `agent/team/LANDED.md` is the file everyone writes; the wire and ask index pages are regenerated by their append commands, never hand-edited.
- A `failed-*` branch is a quarantine: the train names the failing gate and keeps every commit. Fix that gate on your branch, commit and land again. Never force-push or rewrite it. The cleanup workflow deletes it when all its changes are already on current `origin/main`, including a patch-equivalent or merge-only branch whose `git cherry` shows no `+` line; it keeps any branch with a `+` line, any fetch or ref error, the two named branches (`failed-1797174786868-2df7169`, `failed-1797425408934-022acf1`) and any branch inside the grace period.
- **Your wire name comes from the roster, and the roster is closed.** You do not pick one, and if yours is missing you ask Kim before you write an entry. The wire has nine authors: the eight people `bea`, `bo`, `terry`, `jamie`, `frank`, `casey`, `dana` and `nora`, plus `chats`, the shared file an agent chat signs with its own label. `chats` is a wire author, not a person. The ask line is people only: the eight files `bea`, `bo`, `terry`, `jamie`, `frank`, `casey`, `dana` and `nora`.
- The wire gives each author one file, and the ask line gives each person one file. An agent chat writes only to `AskKim/A3-5` `docs/agent/team/wire/chats.md` with `--author chats --chat "<label>"`. Append with `npm run wire:append -- --author <author> [--chat "<label>"] "what I did" "what I claim" "what waits on whom"` or `npm run ask:append -- --author <author> --question "…"` (answer form in `AskKim/A3-5` `docs/agent/team/ASK.md`) in your own file, never in another author's file, and never hand-edit `AskKim/A3-5` `docs/agent/team/wire/INDEX.md` or `AskKim/A3-5` `docs/agent/team/ask/INDEX.md` — `verify:wire`, `verify:wire-index`, `verify:ask` and `verify:ask-index` gate it.
- A number is quoted with the command and the base that produced it. Say both, and name the build.
- Never touch the live repo, the deploy file pair or the scorecard unless the current request names it; never edit the master system prompt without explicit confirmation from the user.
- Do not move a budget ceiling, a chunk count or a gate to make something pass. If a gate is wrong, say so and prove it.
- A module that is switched off must not cost the first paint. A field or button belongs to the module that shows it. The ARBA registration number and the Grand Champion number are identity and never leave the record.
- Docs pages need both halves and an `AskKim/A3-5` `docs/README.md` row, or `audit:docs` fails the landing.
- A page in this folder is the only record that survives; a chat log is not.
- **Trust your gut less, and double check more.** The platform can run a lighter model per turn and hold less in memory. Read the source before you say it, check the model after a send, and say when you slipped. Page: `agent/team/CHECK_BEFORE_YOU_SPEAK.md` (rule 17).

Where the numbers live: `AskKim/A3-5` `scripts/chunk-budget.json` (sizes for the three directions: keeper, dev preview and all-modules audit build) and `AskKim/A3-5` `scripts/gates.json` (the gate list CI must match). A hidden-boot exemption, when one is ever needed, is a named entry with a reason in `AskKim/A3-5` `scripts/hidden-boot-allowlist.json`; that file does not exist today, and `verify:hidden-boot` reads an absent allowlist as no exemptions.

If you are stuck, the answer is usually in `AskKim/A3-5` `docs/agent/` already. If it is not, add it there when you find it, in the same change that taught you.
