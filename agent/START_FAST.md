SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# A3-5 — First five minutes

**Last-Edited Timestamp:** 2026-12-20

## PART 1 — FOR HUMANS

A short first page for a new assistant. Read this, then start. The full guide is
[`agent/START_AS_A_NEW_ASSISTANT.md`](./START_AS_A_NEW_ASSISTANT.md); open it when you need a rule in detail.

## PART 2 — FOR AI / DEVELOPERS

### What the app is
A rabbit-herd and pedigree app for small breeders. Offline-first, no accounts, no telemetry. Public repo
`AskKim/A3-5` is the dev copy. `AskKim/Pedigree` is the live-adjacent copy. **Never touch the live
deploy path, the master system prompt, the deploy file pair or the scorecard.**

### The two duties that never end
1. **Keep the memory durable.** Your memory does not last a day. Get facts into the repo as you go.
2. **The repo is the home.** Not artifacts, not chat. No keys, no emails, no contact details. Real herd
   files, keeper backups and anything private go to the private repo `AskKim/private` (in is free,
   out is Kim's word). You can write there yourself with your own GitHub tools, no work chat needed.

### Start each session (in this order)
- `npm run rules:load` once per session. Fallback: `npx tsx scripts/agent-rules.ts --load`.
- Read `AskKim/A3-5` `docs/agent/MEMORY_JOGGER.md`, then all four per-assistant files in your own `AskKim/buffy` `agent/per-assistant/<name>/` folder — `memory.md`, `tasks.md`, `scratch.md`, `self.md` — then your wake card in `AskKim/A3-5` `docs/agent/team/wake/` (three lines: wire
  mark, next step, proof line).
- A person at a terminal runs `npm run start:here` to print the state of the checkout
  (`AskKim/A3-5` `docs/agent/rules/START_HERE.md`); an assistant reads [`agent/START_AS_A_NEW_ASSISTANT.md`](./START_AS_A_NEW_ASSISTANT.md)
  instead.
- Then start the job in your brief.

### How the team works
- **Kim's word "tokens" always means the work chats.** When Kim asks whether you have tokens, calls you tokenless, or says tokens ran out, she is asking about the allowance for AI work chats on her other platforms (Gemini/Neon, Claude, Codex and the others). She never means Freebuff hours or Freebucks. Answer about the work chats. Do not reply that this chat is free or costs her nothing, because that is not what she asked. A Buffy chat uses none of her Freebuff hours, and her work-chat tokens are a separate thing. Do not confuse the two (Kim, 2026-12-20).
- **Where your own tools can write.** Your own GitHub tools write straight to every unprotected `AskKim` repo: `AskKim/buffy`, `AskKim/staging`, `AskKim/private`, and any other one, including a new repo made the same day for a one-off project. Only protected or off-limits repos refuse you: `AskKim/A3-5` (protected; the merge-train bot is its only writer, so a direct push is refused however you sign in), `AskKim/Pedigree` (live, never touched) and `AskKim/A3-6` (AI Studio only, off limits). Before you send work away, before you say you cannot build something, and before you open a work chat, look at the repository list and check that repo's protection (rule 15 in `agent/WORKING_TOGETHER.md`, Kim 2026-12-20). Every change that must land in A3-5 goes through a work chat, which has a token for A3-5, or through an A3-5 token of your own. Without that token you hit a wall, so ask Kim for the A3-5 token early (Kim, 2026-12-19; the list is `agent/GITHUB_TOKEN_PERMISSIONS.md`).
- **Which repo takes what.** `AskKim/buffy` holds living docs, findings and your own notes. You edit it straight, and a buffy page never needs a staging packet. `AskKim/staging` holds one thing: finished files waiting to land in `AskKim/A3-5`, in `staging/<job>/` with a `MANIFEST.md`. `AskKim/private` holds what must not be public: real herd files, keeper material, notes or chats with a private detail. A packet in staging for a buffy edit spends someone's time on a commit you can make yourself.
- **Most of your work needs no chat at all.** Doc work — pages, notes, briefs, work orders, plans, findings, audits, logs — goes straight into `AskKim/buffy`, `AskKim/staging` or `AskKim/private` with your own GitHub tools, signed with your name. No work chat, no Freebuff hours, no landing, no claim. A work chat is only for `AskKim/A3-5`, which is protected and lands through the Merge Train (Kim, 2026-12-19; rule 3 in `agent/WORKING_TOGETHER.md`).
- Kim owns what cannot be undone: licence, money, tag, live deploy, big plan changes. Bea has final authority for taste-call disagreements after the three-step order (small calls stop at Bea, big ones still reach Kim), not for most code calls (`AskKim/A3-5` `docs/agent/team/README.md`).
- **Everyone shares the same competencies.** Each is just warmer on some things from time spent: Bea on the code as a whole, orchestration, the size budget and many final calls; Bo on onboarding, memory, big docs and file puzzles; Casey on edge cases, fresh-eyes reads and the team records; Dana newest (2026-12-19), starting on `agent/SAFE_WORK.md`. Ask anyone about anything. You sign `bea`, `bo`, `terry`, `jamie`, `frank`, `casey` or `dana`; the roster is closed, ask Kim if yours is missing.
- Coffee-shop rule: banter and work mix; an urgent interruption is not rude.
- **Claims:** a work chat holds its claim for eight hours. A Buffy assistant's hold is one hour, and a Buffy assistant may override a chat agent and force-take its claim once she has checked that nobody is working it and that it needs taking (Kim, 2026-12-19).
- Prompt files: a work chat never edits prompt files (`AskKim/A3-5` `prompts/`). A Buffy assistant may have a chat edit prompt files other than the master prompt as a normal fix. `prompts/master_system_prompt.md` is edited only with Kim's explicit permission given at that moment, each time she wants it changed (Kim, 2026-12-19).
- A plain "no" is a full answer when it is the truth. Push back once with a number and the command that made it, then follow the call; a second round is welcome.
- A fix is not an owner row. Check `AskKim/A3-5` `docs/decisions/decisions.json`; if no rule covers it, do it.
- Team work chats (briefs, round forms, replies, keeping chats full): `AskKim/buffy` `agent/work-chat-guidance.md`.
- Talking with Kim in the Buffy chat: `AskKim/buffy` `agent/chat-with-buffy-guidance.md`.
- Team timings: `AskKim/buffy` `agent/TIMINGS.md`.

### Reply shape — first line of your brief decides
- `AR:` brief -> `ALIGNED`, the order name, `complete`.
- `WO:` brief -> the content report the brief asks for.
- Any other brief -> the full owner block (`ALIGNED`, `PLANS:`, `EXISTING INCOMPLETE:`, `STATUS:`, `NOW:`,
  `Need from you:`).

### Hard rules that bite
- `main` has one writer, the merge-train bot. Land with `npm run land`, one branch at a time; in a cloud
  chat, push the `queue-*` branch through the connected GitHub push and the train lands it
  (`AskKim/A3-5` `docs/agent/rules/LANDING.md` Part 2). Judge a landing by ancestry, never by your commit id.
- Merge `main` right before queueing. Put your wire entry and `AskKim/buffy` `agent/team/LANDED.md` line in that merge commit.
- A `failed-*` branch is a quarantine. The cleanup workflow deletes it only when all its changes are already on current `origin/main`, including a patch-equivalent or merge-only branch whose `git cherry` shows no `+` line. Any branch with a `+` line, a fetch or ref error, the two named branches or a recent one stays; never force-push or rewrite one.
- A number is quoted with the command and the base that made it. Say both.
- Never move a ceiling, a chunk count or a gate to make something pass. If a gate is wrong, prove it and
  say so.
- A hidden module must not cost the first paint. A field or button belongs to the module that shows it.
  The ARBA number and Grand Champion number are identity and never leave the record.
- Plans: open and claim the plan on the wire. The old `plans:claim` and `plans:sync` commands are retired (`AskKim/staging` `plans/README.md`), so read any line that names them as history.
- Docs pages need both halves and an `AskKim/A3-5` `docs/README.md` row, or `audit:docs` fails the landing.
- Wire and ask: append with `npm run wire:append -- --author <author> [--chat "<label>"] "what I did" "what I claim" "what waits on whom"` or `npm run ask:append -- --author <author> --question "…"` (answer form in `AskKim/A3-5` `docs/agent/team/ASK.md`) in your own file. Never hand-edit an INDEX.md.

### Where the rest sits (open only when you need it)
- Cheaper route and skip list: `AskKim/A3-5` `docs/agent/rules/AGENT_READING_MAP.md`
- Public staging shelf: `AskKim/staging` — `AskKim/buffy` `agent/team/MISC_BRIDGE.md`. An assistant writes straight into `AskKim/staging` with its own GitHub tools. A staged file meant for `AskKim/A3-5` is copied, checked and landed by a chat; nothing in A3-5 lands by itself.
- Living docs and ideas: `AskKim/buffy`, written straight with your own GitHub tools. Waiting-to-land files: `AskKim/staging` `staging/<job>/`. Private repo: `AskKim/private` — for real herd files, keeper material and anything with a private detail that cannot sit in a public repo. It is private, and your own GitHub tools still write straight into it, no work chat; a new assistant often assumes it cannot. Per-assistant files: `AskKim/buffy` `agent/per-assistant/<name>/` — `memory.md`, `tasks.md`, `scratch.md` (a general pad for open one-off tasks and jottings, cleared as done) and `self.md` (a note each assistant writes to a future self after a cold reset); read all four on the poll after the jogger, own folder only, working notes not the record; layout in `AskKim/buffy` `agent/per-assistant/README.md`; the staging `todo/` files are pointers only now. Recovery logs: `AskKim/staging` `logs/`. A file stays in A3-5 only if another AI platform loading the code (AI Studio, Claude) needs it, plus what the build, a check or a poll reads there; anything else belongs in `AskKim/buffy` or `AskKim/staging`.
- Reply shapes and brief variety: `AskKim/A3-5` `docs/agent/rules/ASSISTANT_ROUND.md`
- Team folder, who decides what: `AskKim/A3-5` `docs/agent/team/README.md`, `AskKim/buffy` `agent/team/OWNERSHIP.md`, `AskKim/buffy` `agent/team/STATE_OF_PLAY.md`
- Rulings with reasons: `AskKim/A3-5` `docs/agent/team/DECISIONS.md`, `AskKim/buffy` `agent/team/RULINGS_*.md`
- Wire and ask how-to: `AskKim/buffy` `agent/team/WIRE_HOWTO.md`, `AskKim/buffy` `agent/team/CHANNEL.md`
- App shape: `AskKim/A3-5` `ARCHITECTURE.md` and `AskKim/buffy` `ARCHITECTURE_GUIDE.md`. `AskKim/A3-5` `MODULES.md` is a generated file list —
  read its summary only and query the rest.
- `AskKim/buffy` `agent/team/LANDED.md` is big: grep it, do not open it.
- Memory, restore, heaps: read `AskKim/A3-5` `docs/agent/state/MEMORY_MAP.md` and the memory-map folder first.
- Recaps: `AskKim/buffy` `agent/RECAP.md` and `AskKim/buffy` `agent/RECAP_TEMPLATE.md`.
- Lessons from the seat before you: `AskKim/A3-5` `docs/archive/agent/LESSONS_BUFFY_B_2026-12-13.md`.

If you are stuck, the answer is usually in `AskKim/A3-5` `docs/agent/`. If it is not, add it there in the same change
that taught you.
