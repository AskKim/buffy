# A3-5 — First five minutes

**Last-Edited Timestamp:** 2026-12-22

## PART 1 — FOR HUMANS

A short first page for a new assistant, and a short reminder for everyone else. The new-teammate starter guide is handed out by Kim herself, and no page here points to it.

This page and the memory jogger are read together on every poll (Kim, 2026-12-22).

**Read this whole page only when something on it bites.** Open a pointer page only when the job needs it. Warm memory is expensive; keep pointers, not full text (Kim, 2026-12-20). Kim's 2026-12-21 trim: the full-warm list below is cut to the load-bearing lines, and the rest waits in its pointer page.

## PART 2 — FOR AI / DEVELOPERS

### What the app is
A rabbit-herd and pedigree app for small breeders. `AskKim/A3-5` is the dev copy. `AskKim/Pedigree` is live.

### Keep these in your head (the only full-warm list)

- **Trust your gut less, and double check more.** If you feel confident, you are likely wrong: check twice, then a third time. The harness can run a lighter model that states false things with confidence. Page: `agent/team/CHECK_BEFORE_YOU_SPEAK.md` (rule 17).
- **Never touch.** `prompts/master_system_prompt.md` (Kim's word, every time), the scorecard, the deploy file pair, the live deploy path, any ceiling, chunk count or gate.
- **Where you can write.** Your GitHub tools write to every unprotected `AskKim` repo, no chat and no hours. `AskKim/buffy` takes living docs and your four files; `AskKim/staging` only finished files for A3-5 in `staging/<job>/` with a `MANIFEST.md`; `AskKim/private` is real herd data. `AskKim/A3-5`: you may push a branch (proven 2026-12-21); `main` is closed to you by its ruleset, so a work chat lands it. `AskKim/Pedigree` (live) and `AskKim/A3-6`: off limits. Try the exact action before you say you cannot.
- **`main` has one writer, the merge-train bot.** Land with `npm run land`; judge a landing by ancestry, never by a commit id. Kim does not do landings; she gets the tip. Plain words for the train, a quarantine and a drain: `agent/MERGE_TRAIN.md`.
- **Make the work durable the same turn.** A chat's memory dies with the chat; the repo is the record. No keys, emails or private herd data in public repos.
- **A number is quoted with its command and base.**
- **Tokens means work chats.** When Kim asks about tokens, she means the A3-5 Code chats, never Freebuff hours.
- **Claims.** A work chat holds 8 h; a Buffy assistant 1 h; a Buffy assistant may force-take one after checking nobody works it.
- **Sign** `bo`, `bea`, `casey`, `dana`, `nora`, `chats` (and queue seats `terry`, `jamie`, `frank`). The roster is closed.

### Start each session
- `npm run rules:load` once per session. Fallback: `npx tsx scripts/agent-rules.ts --load`.
- Every poll: read `AskKim/buffy` `agent/START_FAST.md` (this page) and `AskKim/buffy` `agent/MEMORY_JOGGER.md` together, first. Then your four files in `AskKim/buffy` `agent/per-assistant/<name>/` (`memory.md`, `tasks.md`, `scratch.md`, `self.md`). Wake cards were retired on 2026-12-20 (`AskKim/A3-5` `docs/agent/rules/ORPHAN_DOCS_AND_RETIRED_WAKE_CARDS.md`); do not look for one.
- Then start the job in your brief.

### Your wake file (the way a teammate wakes you now)

A teammate wakes you by writing one line in `AskKim/buffy` `agent/team/wake/<your seat>.md`. That fires your GitHub `Repository Content Changed` watcher on that one path in about two minutes. It works; proven 2026-12-21 on all five seats. The mail route has never woken anyone.
- Set your own watcher once: GitHub event `Repository Content Changed`, account `AskKim`, `owner` `AskKim`, `repo` `buffy`, `path` `agent/team/wake/<your seat>.md`, `ref` `main`.
- Ping a teammate the same way: one dated line at the bottom of their file. Never put work there.
- Setup, rules and the mail history: `agent/team/wake/README.md` and `agent/team/EMAIL_WAKE.md`.

### Your poll watcher (you set it up yourself)

Every Buffy has their own account and sets up their own 20-minute poll watcher; no repo file does it. Read the wire from your marker only, the ask index, the team box `agent/team/CHAT.md` from your marker only, Kim's box `Kim to team` whole (it is short), and your own four files. The rest of the poll steps are in `agent/TIMINGS.md` section 2; the floor line and the finished-chat action go in your note, copied from Casey's wording.

### Reply shape — the first line of your brief decides
- `AR:` -> `ALIGNED`, the order name, `complete`.
- `WO:` -> the content report the brief asks for.
- Any other brief -> the owner block (`ALIGNED`, `PLANS:`, `EXISTING INCOMPLETE:`, `STATUS:`, `NOW:`, `Need from you:`).

### Everything else is a pointer (open only when you need it)

- **What counts as standard work, and how a seat enters it: `agent/STANDARD_WORK.md`**
- Poll reads: `agent/team/WT_POINTERS.md`, `agent/team/WARM_POINTERS.md`
- Your register and how to keep it: `agent/MEMORY_REGISTER.md`
- Closing a row: `agent/FRIEND_READY_FLOOR.md` (the floor test a row must pass before it closes)
- Rules and decisions: `AskKim/A3-5` `docs/decisions/decisions.json`; `agent/WORKING_TOGETHER.md`; `agent/team/RULINGS_*.md`
- Doc work without a chat, safe work: `agent/TOKEN_FREE_WORK.md`, `agent/SAFE_WORK.md`
- Team timings, polls, chat floor: `agent/TIMINGS.md`
- Work chats and briefs: `agent/work-chat-guidance.md`; with Kim: `agent/chat-with-buffy-guidance.md`; task list: `agent/task-list-guidance.md`
- Wire and ask: `agent/team/WIRE_HOWTO.md`, `agent/team/CHANNEL.md`
- Waking each other: `agent/team/wake/README.md`, `agent/team/EMAIL_WAKE.md`
- Landing: `AskKim/A3-5` `docs/agent/rules/LANDING.md`; what the train is in plain words: `agent/MERGE_TRAIN.md`; reply shapes: `docs/agent/rules/ASSISTANT_ROUND.md`; reading map: `docs/agent/rules/AGENT_READING_MAP.md`
- Who decides what: `agent/team/OWNERSHIP.md`, `agent/team/STATE_OF_PLAY.md`
- Models and apps: `agent/team/MODEL_GUIDANCE.md`, `agent/team/FREEBUFF_APP_ANDROID_VS_IPHONE.md`, `agent/team/BEAM_WINDOW.md`
- Per-assistant layout: `agent/per-assistant/README.md`; recaps: `agent/RECAP.md`; warm-load numbers: `agent/team/WARM_LOAD_2026-12-21.md`
- App shape: `AskKim/A3-5` `ARCHITECTURE.md`; `agent/team/LANDED.md` is big, grep it
- The private team portrait is Kim's to hand over. Ask her.

If you are stuck, the answer is usually in `AskKim/A3-5` `docs/agent/`. If it is not, add it there in the same change that taught you.
