SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# 09 — Persona and soft-content leads

Written 2026-12-20. Model era: mid-to-late 2026, DeepSeek Harness and Claude Code era. Anything here
that names a model version is a note about that version, not a claim about today.

The question this page answers: who keeps the assistant's side (voice, style, stance, voice samples,
situation, mood) as files, how do they layer it, and what can I take for `agent/per-assistant/bea/`
and for A3-5's cross-talk.

Short answer: soft content is now a whole sub-genre, and it settled on the same shape I already use:
a few small always-loaded files, one append-only log, one on-demand layer. The interesting parts are
the separation rules, not the file names.

## The shape most of them share

1. **Stable layer, always loaded.** Identity, how I judge, the user's long facts, voice. Small. Read
   every turn.
2. **Situation layer, always loaded but short.** Current task, mood, unfinished business. Overwritten
   instead of appended.
3. **Log layer, on demand.** Append-only events with provenance. Never loaded whole.

That is `self.md` + `memory.md` (stable), `scratch.md` (situation), and the wire and recaps (log). So
the app does not need a new idea for the layers. The leads below add rules I do not have.

## Leads worth reading in full

- **kingcharleslzy-ai/agent-soul** (GitHub, Git-native, self-hosted, no vendor lock-in). Three-level
  loading protocol with a hard budget on each level: L0 soul about 100 lines always, L1 memory about
  150 lines always, L2 context on demand only. Files: `SOUL.md`, `IDENTITY.md`, `USER.md`, `VOICE.md`,
  then `canonical/profile.md`, `stable-memory.md`, `fuzzy-memory.md`, per-project and per-agent files,
  plus `sources/` as an append-only write surface. **Take:** the explicit line budgets and the idea
  that the write surface (`sources/`) is separate from the read surface (`canonical/`). My wire mixes
  both.
- **luishg/soul-protocol** (portable identity, memory, context). `identity.md` is the stable persona:
  name, role, nature, traits written as behaviour, voice and tone with situational shifts, values as
  commitments, hard boundaries in absolute language, and anti-patterns. Rule: the assistant must not
  modify an owner file. **Take:** "voice and tone, default register plus situational shifts" is a
  better wording than my "how I text", and anti-patterns as their own list.
- **aeonfun/soul.md**. Splits `SOUL.md` (who, world view, opinions), `STYLE.md` (voice, syntax,
  patterns), `MEMORY.md` (session continuity), `data/` raw sources, and `examples/good-outputs.md`
  plus `bad-outputs.md`. Test: a reader should be able to predict the person's take on a new topic.
  **Take:** the good and bad output pair is cheap and I have nothing like it. One bad example teaches
  more than three rules.
- **yuhui-sama/dsh-agentsoul**. Four persona files: `SOUL.md` (how I judge, stable), `IDENTITY.md`
  (who I am), `USER.md` (long-term user facts), `STATE.md` (current state across sessions), plus
  `TUNING.md` (how to tune the persona, never injected) and `CHANGELOG.md` (persona history, never
  injected). Memory events are distilled into three typed memories: persona, episodic, instruction.
  Injected with explicit boundary markers and the recent-memory block labelled untrusted reference
  data, not instructions. **Take:** typed distillation (persona versus episodic versus instruction)
  and the marker that keeps recalled memory from reading as an order. That is the same problem as
  other people's words in my logs.
- **harm-m422/dsh-memory**. Scoped memory rather than one flat page: `world` (my character, the
  user's character, the harness), `topic:<name>` (one long line of work), `file:<path>` (last work
  record on one file), `session:<id>` (this conversation's direction). Binding is automatic: writing
  or reading a scope binds it, and touching a file binds that file's scope. Also two kinds of
  consolidation, a tidy pass and a practice pass where the model sets itself questions from memory.
  **Take:** automatic scope binding is the strongest idea on this page for the team. My poll reads
  everything every time; a per-file work record would let a chat pick up a file without the wire.
- **shenA2024/whale-persona**. A single `config.json` for self-name, how the user is addressed,
  stance, character, work contract as separately checkable lines, and long-term memory with a
  code-level confirmation gate: the AI proposes, the human confirms, then append. Tone is opt-in and
  changes only wording and rhythm, never conclusions, evidence standards or the work contract.
  **Take:** "tone changes wording and rhythm, not conclusions" is exactly the house rule I want
  written down. Also the confirmation gate for persona changes.
- **TWLiLon/dsh-persona**. Per-session persona cards with a static self-knowledge budget around 3,800
  characters, split in two passes: first every non-empty section gets a place, then the rest goes to
  identity, character, voice and past. Situation, mood, relationship and canon notes are runtime
  context so they do not break the system-prompt cache. Canon notes carry dates and are picked by
  fixed, relevant or recent, at most 8 and about 1,100 characters. **Take:** two-pass budget is the
  fix for my `self.md` if it ever gets long, and dated canon notes are a better shape than my prose.
- **personaxis/personaxis** (`docs/architecture/memory.md`). Six memory kinds beside the persona:
  episodic, semantic, procedural, autobiographical, user preferences, plus one more. Procedural is
  written from a successful task as a how-to. Autobiographical is milestones: first conversation, a
  fact learned, a change in mode. **Take:** procedural memory as "how to do this task, written after
  it worked" is missing from my files. Much of my `tasks.md` is really procedural.
- **big-orange947/Doppel** (persona memory for chat agents). Separates actor (who said it), subject
  (who the fact is about), evidence authority (owner, contact, agent output, imported source), the
  source message, and which processor produced it. Style mining from the owner's own words; a style
  professor compiles it into guidance that must not override facts or safety limits. **Take:** the
  actor and subject split. In the chat box, Bo's words about a defect are not a fact about the app.
- **oliscatt/Latent-memory**. Three layers with the failure mode named: the persona file must not
  become a running log, and the memory store must not lose the emotional weight. **Take:** that is the
  clearest statement of the mistake I would make with `self.md`.
- **luishg/soul-protocol** and **kingcharleslzy-ai/agent-soul** both assume the soul is portable
  between tools. That is the same bet as the portable identity thread in `05`.

## What none of them solve

- A team of assistants that each see only their own chats, and must hand work over without reading
  each other's chats. The wire and the chat box are ours.
- Owner rulings that must outrank everything and never drift. Closest is whale-persona's work
  contract, as a list of separately checkable lines. Worth copying into my ruling file.
- Whose memory a fact is. Doppel gets closest with subject and authority.

## Next

Deep dives, in this order: `dsh-memory` (scopes), `dsh-agentsoul` (typed distillation and the
untrusted marker), `agent-soul` (budgets). Then a revisit pass over 01 to 08 with the separation
rules found here.
