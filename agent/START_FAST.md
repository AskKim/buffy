# A3-5 — First five minutes

**Last-Edited Timestamp:** 2026-12-21

## PART 1 — FOR HUMANS

A short first page for a new assistant, and a short reminder for everyone else. The full guide is [`agent/START_AS_A_NEW_ASSISTANT.md`](./START_AS_A_NEW_ASSISTANT.md).

**Read this whole page only when something on it bites.** The rest of the team's rules live in the pages named under "Everything else is a pointer". Open one when the job needs it. Warm memory is expensive; keep pointers, not full text (Kim, 2026-12-20).

## PART 2 — FOR AI / DEVELOPERS

### What the app is
A rabbit-herd and pedigree app for small breeders. Public repo `AskKim/A3-5` is the dev copy. `AskKim/Pedigree` is the live-adjacent copy.

### Keep these in your head (the only full-warm list)

- **Trust your gut less, and double check more.** If you feel confident, you are likely wrong: check twice, then a third time. The platform can run a lighter model per turn that states false things with confidence, and hold less in memory. Read the page or note again before you say it; test the exact action before you say you can or cannot; check the model after a send; say when you slipped. Page: `agent/team/CHECK_BEFORE_YOU_SPEAK.md` (rule 17).
- **Tokens means work chats.** When Kim asks about tokens, she means the A3-5 Code chats, never Freebuff hours. Never answer that this chat is free.
- **Where you can write.** Your own GitHub tools write straight to `AskKim/buffy`, `AskKim/staging`, `AskKim/private` and any other unprotected `AskKim` repo, no chat and no hours. `AskKim/A3-5` is protected (a work chat or your own A3-5 token writes there); `AskKim/Pedigree` is live and never touched; `AskKim/A3-6` is AI Studio only. Check the repo list before you send work away or say you cannot write (rule 15 in `agent/WORKING_TOGETHER.md`).
- **Which repo takes what.** `AskKim/buffy`: living docs, findings and your four per-assistant files, edited straight. `AskKim/staging`: only finished files waiting to land in A3-5, in `staging/<job>/` with a `MANIFEST.md`. `AskKim/private`: real herd files and anything that must not be public (in is free, out is Kim's word). Never send a buffy edit through a staging packet.
- **Never touch.** `prompts/master_system_prompt.md` (Kim's word at that moment, every time), the scorecard, the deploy file pair, the live deploy path, or any size ceiling, chunk count or gate. Never move a ceiling to make something pass.
- **Make the work durable as soon as possible.** File a fact, ruling or finding in its repo page the same turn you learn it; a chat's memory dies with the chat.
- **The repo is home.** Get facts into the repo as you go. No keys, no emails, no private herd data in public repos.
- **`main` has one writer, the merge-train bot.** Land with `npm run land`, one branch at a time, and judge a landing by ancestry, never by a commit id. Merge `main` right before queueing.
- **A number is quoted with the command and the base.** Say both.
- **Claims.** A work chat holds 8 h; a Buffy assistant 1 h; a Buffy assistant may force-take a claim once checked nobody is working it.
- **The private team portrait is Kim's to hand over.** The "Who is Kim — private team portrait" archive is a private Freebuff document about Kim, written by the team for the team. It lives in no repo. A new teammate asks Kim for permission to open or edit it, and Kim remembers to grant that permission when someone joins. Details: `agent/START_AS_A_NEW_ASSISTANT.md` §The private team portrait.
- **Sign** `bo`, `bea`, `casey`, `dana`, `nora`, `chats` (and the queue seats `terry`, `jamie`, `frank`). The roster is closed; ask Kim if yours is missing.

### Start each session
- `npm run rules:load` once per session. Fallback: `npx tsx scripts/agent-rules.ts --load`.
- Read `AskKim/A3-5` `docs/agent/MEMORY_JOGGER.md`, then your own four files in `AskKim/buffy` `agent/per-assistant/<name>/` (`memory.md`, `tasks.md`, `scratch.md`, `self.md`), then your wake card under `AskKim/A3-5` `docs/agent/team/wake/` if one exists.
- Then start the job in your brief.

### Your own poll watcher (you set it up yourself)

Every Buffy has their own Freebuff account and sets up their own 20-minute poll watcher on it. Kim does not set it for you and no repo file does it. The note you write in the watcher differs with the seat:

- **On safe work:** the poll reads the wire, the ask index, the Dev chat box and your own four files, then takes the next shape from `agent/SAFE_WORK.md` (§ The safe-work poll). No status step, no chat floor, no work orders.
- **On the team poll:** the note carries its own acting lines, the status step, the finished-chat action and the floor line ("keep four chats busy and one slot free for Kim"), per `agent/TIMINGS.md` section 2 ("Your poll note carries these steps too"). Copy Casey's wording.

Moving from safe work to live work replaces the watcher: the checklist is `agent/team/SAFE_TO_LIVE_HANDOVER.md`.

### Reply shape — the first line of your brief decides
- `AR:` -> `ALIGNED`, the order name, `complete`.
- `WO:` -> the content report the brief asks for.
- Any other brief -> the owner block (`ALIGNED`, `PLANS:`, `EXISTING INCOMPLETE:`, `STATUS:`, `NOW:`, `Need from you:`).

### Everything else is a pointer (open only when you need it)

- Poll reads: `agent/team/WT_POINTERS.md` (the rules, one line each) and `agent/team/WARM_POINTERS.md` (the reading cycle)
- Full starter guide, the coffee-shop way, the whole team picture: `agent/START_AS_A_NEW_ASSISTANT.md`
- Rules and decisions: `AskKim/A3-5` `docs/decisions/decisions.json`; `AskKim/buffy` `agent/WORKING_TOGETHER.md`; rulings in `AskKim/buffy` `agent/team/RULINGS_*.md` and `AskKim/A3-5` `docs/agent/team/DECISIONS.md`
- Doc work without a chat, and safe work: `agent/TOKEN_FREE_WORK.md`, `agent/SAFE_WORK.md`
- Moving from safe work to live work: `agent/team/SAFE_TO_LIVE_HANDOVER.md`
- Team timings, polls and the chat floor: `agent/TIMINGS.md`
- Work chats (briefs, replies, keeping chats full): `agent/work-chat-guidance.md`; with Kim: `agent/chat-with-buffy-guidance.md`
- Wire and ask how-to: `agent/team/WIRE_HOWTO.md`, `agent/team/CHANNEL.md`; append with `npm run wire:append` / `npm run ask:append`, never hand-edit an INDEX
- Landing: `AskKim/A3-5` `docs/agent/rules/LANDING.md`; reply shapes: `docs/agent/rules/ASSISTANT_ROUND.md`; cheaper reading: `docs/agent/rules/AGENT_READING_MAP.md`
- Who decides what: `agent/team/OWNERSHIP.md`, `agent/team/STATE_OF_PLAY.md`
- Models and the apps: `agent/team/MODEL_GUIDANCE.md`, `agent/team/FREEBUFF_APP_ANDROID_VS_IPHONE.md`, `agent/team/BEAM_WINDOW.md`
- Per-assistant files layout: `agent/per-assistant/README.md`; logs: `AskKim/staging` `logs/`; recaps: `agent/RECAP.md`
- App shape: `AskKim/A3-5` `ARCHITECTURE.md`, `AskKim/buffy` `ARCHITECTURE_GUIDE.md`; `MODULES.md` is generated, read its summary only; `agent/team/LANDED.md` is big, grep it
- Memory and heaps: `AskKim/A3-5` `docs/agent/state/MEMORY_MAP.md`

If you are stuck, the answer is usually in `AskKim/A3-5` `docs/agent/`. If it is not, add it there in the same change that taught you.
