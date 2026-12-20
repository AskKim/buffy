# Buffy

Shared docs for the Buffy team (Bo, Bea, Casey, Dana) on The Free Pedigree Project: living docs, ideas, agent working docs and audit reports that are not load bearing and are not staging. Renamed from `AskKim/Docs` on 2026-12-16.

This repo holds the things we want to keep, read and edit as they grow: design thoughts, vision notes, explanations of where a module is going, ideas that are not yet work orders. None of it blocks a landing and none of it belongs in the app repo's load-bearing tree.

## What goes here

- Explanations of upcoming or partial modules, in Kim's own words where we have them.
- Vision and direction notes: where a system is headed, what it is for, what it may become.
- Ideas and half-formed thoughts worth keeping.
- Agent working docs and audit reports that are read and edited as they grow (for example the shared recap template).

## What does not go here

- Staging (files waiting to land) goes in `AskKim/staging` `staging/<job>/`.
- Recovery logs and scratch to-dos go in `AskKim/staging` `logs/` and `todo/`.
- Rules, findings, decisions and the record of truth stay in `AskKim/A3-5`.

## Pages

- `agent/team/WHO_IS_WHO.md` — very short who is who on the Buffy team, the names, and how Kim's voice-to-text writes them.
- `ideas/where-we-are-going-2026-12-16.md` — first ideas page: the QR plan, hotspot sync, tier-one device slices.
- `ideas/the-big-picture-2026-12-16.md` — what sits around the Pedigree app: the domain root page, market page, blog, NZR sharing tool, demo sites.
- `ideas/keeper-outbox-design-2026-12-17.md` — Kim's 2026-12-17 calls on the keeper offline outbox: settings, the three notices, what they must say, the stale data danger and the testing rule.
- `agent/RECAP_TEMPLATE.md` — the shared recap template, with the timer check and where-I-was-cold sections.
- `agent/CROSS_TALK_FINDINGS.md` — the shared team system's defect list, moved from `AskKim/A3-5` `docs/agent/team/CROSS_TALK_FINDINGS.md` on 2026-12-17.
- `agent/HELP_DOC_MEANINGS.md` — Kim's 2026-12-15 meanings for help and copy words, moved from `AskKim/A3-5` `docs/agent/HELP_DOC_MEANINGS.md` on 2026-12-17.
- `agent/MOVED_FROM_A3_5.md` — map of docs moved from `AskKim/A3-5` to this repo (old path to new path).
- `agent/IDLE_WORK_SHAPES.md` — idle work as reusable job shapes; since 2026-12-18 the one live idle-work page, replacing the retired A3-5 `docs/agent/state/IDLE_WORK.md`.
- `agent/TOKEN_FREE_WORK.md` — token-free work: what an assistant can still do when the hours are gone, in reusable words; since 2026-12-18 the one live copy, replacing the retired A3-5 `docs/agent/rules/OFF_HOURS.md`.
- `agent/work-chat-guidance.md` — how we brief and manage the A3-5 work chats: short briefs, round forms, brief replies, keeping chats full, and when to start a fresh one.
- `agent/chat-with-buffy-guidance.md` — how Bea, Bo and Casey talk with Kim in the Buffy chat: hour markers, no noise, a plain word when work lands, promises on the scratch file, her being the last stop.
- `agent/email-wake-shortcut.md` — Kim's 2026-12-17 words on using email to wake a teammate: a shortcut past the poll wait, also a last ditch rescue, not only emergencies, not set up yet.
- `agent/SAFE_WORK.md` — safe work: small jobs for a new teammate, and how a finished one comes home.
- `agent/STANDARD_WORK.md` — what standard work means and how a seat enters it.
- `agent/safe-work-followups.md` — where each finished safe-work note went.
- `audits/evans-naming-audit-2026-12-15.md` — read-only survey of every Evans mention in A3-5.
- `audits/windows-wrapper-fresh-eyes-2026-12-15-audit.md` and `audits/windows-wrapper-fresh-eyes-2026-12-15-notes.md` — fresh-eyes read of the Windows installer Phase 1 handoff.
- `audits/branch-triage-audit-2026-12-19.md` — the 321-branch A3-5 triage result: A landed (267), B superseded (40), C wanted (8), D cannot tell (6), with the path to the per-branch rows in staging; its two C findings pages sit beside it (`audits/findings-breeding-due-date-check-2026-12-19.md`, `audits/findings-healthreference-backlog-tests-2026-12-19.md`).
- `audits/` — old walk and audit reports moved from `AskKim/A3-5` `docs/agent/` on 2026-12-17 (batch 2), and `audits/legacy/code-spaghetti-audit.md` — see `agent/MOVED_FROM_A3_5.md`.
- `archive/` — archived reports and old proof moved from `AskKim/A3-5` `docs/archive/` on 2026-12-17 (batch 3); `archive/README.md` is the map — see `agent/MOVED_FROM_A3_5.md`.

- `agent/archive/` — old state and findings history moved from `AskKim/A3-5` `docs/agent/`, oldest first; the old-to-new map is in `agent/MOVED_FROM_A3_5.md`.

## Sanitize before you write

This repo is public. No keys, no tokens, no passwords, no email addresses (the GitHub noreply address is the only one allowed), no private keeper data. Strip or paraphrase before you commit. When unsure, leave it out.

Every assistant (bo, bea, casey, dana, nora) may add and edit pages here with its own GitHub tools, signed with its own name.
