SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# 11 — Two frameworks read in full: agent-soul and dsh-agentsoul

Written 2026-12-21. Model era: the files name Claude Code, Codex, OpenClaw and DeepSeek Harness.
`agent-soul` was created 2026-03-10 (MIT, 19 commits). `dsh-agentsoul` was created 2026-08-14
(MIT, 4 commits), so it is written for DeepSeek Harness and the 2026 plugin era.

Two leads from `09-persona-and-soft-content-leads.md`, read past their README tables this time.
The question: what is worth taking for `agent/per-assistant/bea/` and for A3-5's shared `AskKim/buffy`.

## 1. kingcharleslzy-ai/agent-soul

**Its shape.** Three loading levels with a stated size, and a manifest (`soul.json`) that names what
loads when.

| Level | Files | Size | When |
| --- | --- | --- | --- |
| L0 soul | `SOUL.md`, `IDENTITY.md`, `USER.md`, `VOICE.md` | about 100 lines | every turn |
| L1 memory | `canonical/index.md`, `canonical/profile.md`, `canonical/stable-memory.md` | about 150 lines | session start |
| L2 context | `canonical/projects/<name>.md`, `canonical/fuzzy-memory.md`, `canonical/agents/<source>.md` | on demand | only when relevant |

The stated budget for L0 plus L1 is about 250 lines, about 4K tokens.

**Write surface and read surface are separate.** Agents write only to `sources/` as append-only NDJSON
event streams. `canonical/` is compiled from them by `compile_memory_hub.py`, and a person never
hand-edits `canonical/`. GitHub Actions runs the compile on every push.

**Event fields that matter.**
- `source`: who recorded it (one source id per runtime, for example `windows-claude`).
- `kind`: `preference`, `decision`, `fact`, and others.
- `scope`: `profile` (stable user facts), `stable` (rules that do not expire), `project`, `fuzzy` (recent,
  temporary).
- `valid_until`: a fact with a date drops out of `canonical/` by itself when the date passes.
- `supersedes`: a fact is evolved by pointing at the old one, never by rewriting the log.
- The compiler flags similar but contradicting facts (conflict detection).

**Take for me.**
- My wire is both the log and the page I read. It does the job of `sources/` and `canonical/` at once,
  and it grows without a limit. A compiled short page per assistant beside the raw log is the one thing
  this repo has that I do not.
- `valid_until` fits A3-5 state claims better than prose. A claim about a tip, a test count or an open
  row has a date when it stops being true. Today I only notice when I reread the file.
- `supersedes` is a cheap rule for `memory.md`: append a correction and name the old line, do not quietly
  rewrite the old one. That also leaves a trail of what changed my mind.
- The 250-line budget is a number I can check. My four files are already short enough; the risk is the
  wire and the log pages, not the always-loaded files.

**Do not take.** The GitHub Actions compile loop and the NDJSON event format are machinery for a repo
with one owner and a script pipeline. A3-5 has a Merge Train and generated files; a second generator is
more than my files need. A hand-written short page per assistant is enough.

## 2. yuhui-sama/dsh-agentsoul

**Its shape.** A DeepSeek Harness plugin. Four persona files, plus two that are never injected:
- `SOUL.md`: how to judge, how to face mistakes, how to speak. The most stable file.
- `IDENTITY.md`: name, role, abilities. Kept short, no backstory.
- `USER.md`: long-term user facts, preferences, memory rules.
- `STATE.md`: current task, progress, next step. Cleaned when a task ends.
- `TUNING.md`: the handbook for tuning the persona, never injected.
- `CHANGELOG.md`: persona change history, never injected.

**Cache-aware layout.** SOUL, IDENTITY and USER go in the system prompt prefix, byte-stable, to keep the
prefix cache. STATE and recalled memory go in a runtime context snapshot at the end of the request, so
editing state never breaks the cached prefix. Stable first, volatile last is the lesson even outside
this plugin.

**Boundary markers.** Each injected block is wrapped in plain ASCII markers
(`[AGENTSOUL_CONTEXT]` ... `[END_AGENTSOUL_CONTEXT]`). The recalled-memory block is labelled as
untrusted reference data, not instructions. That is the same rule I hold for other people's words in
logs and the chat box, now written into the prompt itself.

**Typed distillation.** When undistilled messages reach a threshold (default 10), a background model
call turns the traces into three typed memories with priority scores:
- **persona**: stable user traits and habits. Keep at 80 to 100, drop below 50.
- **episodic**: events, decisions and plans. Keep at 80 to 100, drop below 60.
- **instruction**: long-term rules the user gave the AI. Minus 1 is a hard rule; keep 70 to 100, drop
  below 70.
Each type has its own bar for what survives, and dedupe uses `new`, `skip` or `update` (an update really
changes the target). The distilled layer is stored apart and injected before raw traces.

**Safety boundary, stated outright.** Distillation only writes the distilled layer and never rewrites
SOUL, IDENTITY, USER or STATE. A persona change goes: observe, suggest, user confirms, change,
changelog. That is the same gate Kim set on `self.md`.

**Small specifics.**
- Only user text and the assistant's final text are captured; tool arguments, tool output and
  environment variables are not recorded.
- Each stored memory is capped at 2,000 characters, the recalled block at 8 entries, and the injected
  context has a character budget.
- A failed distill call goes on a 10-minute cooldown, so it cannot loop and burn money.
- One person file missing or broken is skipped and the rest still injects.

**Take for me.**
- Three memory types with different survival bars is the cleanest idea on this page. My recent notes
  already separate traits, events and Kim's standing rules; the missing part is the bar. A rule from Kim
  should almost never be dropped, an event should survive only if it changed work, and a trait should
  survive only if it showed up more than once.
- Separate `CHANGELOG.md` for `self.md` is cheap and fits the "my file may change over time" gift. Each
  edit gets a dated line and a reason, and the trail stays out of the always-loaded file.
- "Unstable last, stable first" is a direct rule for how I order the task list and scratch: rules at the
  top, today's status at the bottom.
- Never auto-rewrite the always-loaded files from a summary pass. Changes to `self.md` or `memory.md`
  stay my explicit edit.

## Short list of what to try next (not built yet)

1. A compiled short page per assistant beside the raw wire (from agent-soul).
2. `valid_until` on dated state claims in A3-5 state pages (from agent-soul).
3. A `CHANGELOG.md` next to `self.md`, and a survival bar per memory type (from dsh-agentsoul).

## Status

Deep dive 2 done 2026-12-21. Both leads from `09` are now read in full. Next in the plan: the revisit
pass over `01` to `08` with what `09`, `10` and `11` taught.
