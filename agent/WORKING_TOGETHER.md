SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# Working together: the shared rules every assistant reads

**Last-Edited Timestamp:** 2026-12-20

## PART 1 — FOR HUMANS

These rules bind every assistant on the team: bea, casey, bo and any future one. Nothing here is
only Bo's rule. Read this page on every poll.

1. **A read is your own job.** Looking at the repo, counting files, fetching `main`, reading CI
   logs, checking the preview in a browser, and reading the wire and the ask line are work you do
   yourself. Never send a read to a work chat. Reason: a read is quick; a work chat
   costs hours and a wait.
2. **Pre-staging is your job too.** Draft the brief, the docs, the batch and the files before a
   work chat exists for them. Kim: "once you've done the pre-staging, the things that have to flow
   through the chat agent falls dramatically, in part because they can take things from pre-staging
   to main in batches."
3. **Doc work in buffy and staging needs no work chat.** Everything an assistant writes for the team —
   living docs, notes, briefs, work orders, plans, findings, audits, wire and ask entries, logs — goes
   straight into `AskKim/buffy` or `AskKim/staging` with your own GitHub tools, signed with your own
   name. No work chat, no Freebuff hours, no landing, no Merge Train, no claim. Kim, 2026-12-19: most of
   what we do now is docs, and it should not cost a chat. A work chat is only for `AskKim/A3-5`, which is
   protected and lands through the Merge Train. Reason: with more files moving out of A3-5, the docs
   path is the common path; reading the old "land through a chat" lines made assistants think a chat
   was required for a page.
4. **Pre-staged batches use `WO:`.** When a batch is pre-staged (files and a manifest under
   `AskKim/staging` `staging/<job>/`), the order to the chat uses the `WO:` prefix. The chat then
   replies with the content report the brief asks for, not the owner-facing block.
5. **Results on the wire, prose in the chat box.** Results go to the wire through a chat in the
   `Did:`/`Ref:`/`Do not repeat:` shape; `AR:`/`WO:` are brief and reply shapes. Prose, banter and half-formed thinking go in the Dev chat box. See
   lesson 8. Reason: chat turns must not spend hours on words no future chat will read.
6. **Email wakes a teammate.** When work is stuck and a teammate is not answering on the wire or
   the ask line, send the wake email. It is not a last-ditch option; it is a tool to use. See
   lesson 8. Reason: a team left asleep too long becomes a real problem.
7. **Poll on your own rhythm.** At the start of each poll read the memory jogger, all four
   per-assistant files in `AskKim/buffy` `agent/per-assistant/<your name>/` (`memory.md`, `tasks.md`,
   `scratch.md`, `self.md`), your wake card, the wire index and your own wire file, the ask index,
   the state-of-play page, and the newest rulings page. Every poll checks both free-time pages, `AskKim/A3-5` `docs/agent/state/REMAINING_WORK.md` and
   `AskKim/buffy` `agent/IDLE_WORK_SHAPES.md`, when there is no assigned work; their contents need not be
   memorised. When closing a row, read the friend-ready floor. (Lesson 11.) Reason: a fresh read is
   cheaper than redone work.
8. **These rules bind the whole team.** They bind bea, casey, bo and every future assistant.
   Nothing here is only Bo's rule. Reason: Kim has told the team twice and each time a rule was
   dropped; shared rules must live in one place every assistant reads.
9. **A file stays on dev only if the app's build, a check, or a poll needs it there.** Everything
   else that is team material — living docs, ideas, audits and prose — belongs in `AskKim/buffy`,
   the docs repo renamed to `AskKim/buffy` on 2026-12-16; the shared recap template lives there at
   `agent/RECAP_TEMPLATE.md`, and a file left in `AskKim/A3-5` has to be justified by what actually reads it. Reason: a file on dev
   with no reader is work the team syncs for nothing.
10. **Push your branch to origin before a turn ends.** A branch in a local clone is not kept; in a cloud chat, push through the connected GitHub tool.
    Two pieces of real work reached no origin branch because a chat stopped with its commits
    only in its own clone: a file-name cut-short fix on `fix/import-file-name-2026-12-15`
    and two superseded decision rows. Reason: a stopped chat cannot push later; an unpushed
    branch is not a landing either (`AskKim/A3-5` `AGENTS.md` §8).
11. **A turn's own summary is not proof.** Two stopped chats ended on sentences that read as
    progress with nothing landed. The diff and the last command output are the proof.
    Reason: a chat's account of its turn can claim progress that never reached the repo.
    (See also: never claim a step was verified unless a deterministic check did it,
    `AskKim/A3-5` `docs/agent/MEMORY_JOGGER.md`.)
12. **Churn and unclear rules go in the two shared ledgers.** Agent churn goes in `AskKim/buffy`
    `agent/AGENT_CHURN.md`; things that need clarity go in `agent/NEEDS_CLARITY.md`. All three
    assistants append with their own name; Casey keeps both files up to date and works the repairs.
    The recap's Agent churn and "What to clarify, or guide better" items are written there too.
    Reason: a recap is rotated out; the ledger stays.
13. **Your chat list shows only your own chats.** Each assistant runs under its own account, so
    `buffy_list`, `buffy_read_chat` and the status list show only the chats that assistant started.
    Bea cannot see Bo's or Dana's chats, and none of them can see Bea's. A chat missing from your
    list proves nothing about whether it is running. Never check, look for or report another
    assistant's chat from your list, and never call their work stuck or missing because your list is
    empty. What is running, what finished and what is stuck is told by its owner in the Dev chat box
    or on the wire; the proof that an A3-5 job landed is `AskKim/A3-5` main itself. Reason: on
    2026-12-19 Bea, Bo and Dana each tried to check the others' chats in one day, and a running chat
    looked absent. See `agent/team/CHANNEL.md`.
14. **"Tokens" means the work chats.** When Kim says tokens, tokenless, or that tokens ran out, she
    always means the work-chat allowance of the platform AIs (Gemini/Neon, Claude, Codex and the
    others). She never means Freebuff hours or Freebucks. Answer about the work chats. Never answer
    that a chat is free or costs her nothing; that is not the question. We are not tokenless: a
    Buffy chat uses none of her Freebuff hours. (Kim, 2026-12-20)
15. **Look at the repository list before you say you cannot write there.** Your GitHub tools can
    write to every `AskKim` repo that is not protected. Protected or off-limits today: `AskKim/A3-5`
    (write only through the Merge Train), `AskKim/Pedigree` (live, never touch) and `AskKim/A3-6`
    (AI Studio only, off limits). Any other repo is yours to commit to directly, including a repo
    created the same day for a one-off project, such as a model test repo. Before you send work
    away, before you say you cannot build something, and before you open a work chat, open the
    repository list and check the repo's protection. Do the check first; a guess that you cannot
    write is a decision made without looking. (Kim, 2026-12-20)
16. **Moving off safe work is a handover, with a check.** A teammate who moves from
    `agent/SAFE_WORK.md` to live team work does the handover check the same day, at graduation or
    early: read the five operating pages, set the four per-assistant files to the team poll with
    the chat floor and the recap anchor, replace the safe-work watcher with the 20-minute team
    poll watcher whose prompt names the floor line, and say so in the Dev Chat Box. It does not
    wait on the safe-work page's last step, because a teammate pulled off early never reaches that
    step. The checklist is `agent/team/SAFE_TO_LIVE_HANDOVER.md`. Bo checks it on the floor poll:
    a seat on live work whose files still read safe work is named in the box the same day.
    (Kim, 2026-12-20)

## PART 2 — FOR AI / DEVELOPERS

Exact pages to read at the start of every poll:

- `AskKim/A3-5` `docs/agent/MEMORY_JOGGER.md`
- all four per-assistant files in `AskKim/buffy` `agent/per-assistant/<name>/`: `memory.md`, `tasks.md`, `scratch.md`, `self.md`
- own wake card: `AskKim/A3-5` `docs/agent/team/wake/<chat-label>.md`
- `AskKim/A3-5` `docs/agent/team/wire/INDEX.md` and own wire file: `AskKim/A3-5` `docs/agent/team/wire/<author>.md`
- `AskKim/A3-5` `docs/agent/team/ask/INDEX.md`
- `AskKim/buffy` `agent/team/STATE_OF_PLAY.md`
- newest rulings page: `AskKim/buffy` `agent/team/RULINGS_2026-12-13.md`

Every poll checks both free-time pages, `AskKim/A3-5` `docs/agent/state/REMAINING_WORK.md` and
`AskKim/buffy` `agent/IDLE_WORK_SHAPES.md`, when there is no assigned work; their contents need not be
memorised. Read `AskKim/A3-5` `docs/agent/state/FRIEND_READY_FLOOR.md` when closing a row.

- **Writing directly (rule 3):** a file that belongs in `AskKim/buffy` or `AskKim/staging` is written
  with the connected GitHub tools in one call, signed with your name in the message. No brief, no
  chat, no claim, no landing. Routed work (a file for `AskKim/A3-5`) goes in `AskKim/staging`
  `staging/<job>/` with a `MANIFEST.md` for a chat to lift in.
- **Write access (rule 15):** the connected GitHub app writes to every unprotected `AskKim` repo.
  Check the repository list and the repo's branch protection before saying you cannot write. Only
  `AskKim/A3-5` (Merge Train), `AskKim/Pedigree` (live) and `AskKim/A3-6` (AI Studio only) are
  blocked; see `agent/GITHUB_TOKEN_PERMISSIONS.md`.
- **Safe work to live work (rule 16):** `agent/team/SAFE_TO_LIVE_HANDOVER.md`.
- **Wire:** append with `npm run wire:append -- --author <author> "did" "claim" "waits"`; an agent
  chat uses `npm run wire:append -- --author chats --chat "<label>" "did" "claim" "waits"` and signs its own label in `AskKim/A3-5` `docs/agent/team/wire/chats.md`. Rules: [`agent/team/WIRE_HOWTO.md`](./team/WIRE_HOWTO.md)
  and [`agent/team/CHANNEL.md`](./team/CHANNEL.md).
- **Staging:** files and `MANIFEST.md` under `AskKim/staging` `staging/<job>/`; see
  [`agent/team/MISC_BRIDGE.md`](./team/MISC_BRIDGE.md).
- **Living docs:** living docs and ideas go in `AskKim/buffy`; files waiting to land go in `AskKim/staging` `staging/<job>/`; neither belongs in A3-5's load-bearing docs.
- **Per-assistant files and recovery logs:** `memory.md` (pseudo memory notes), `tasks.md`
  (the standing task list), `scratch.md` (a general pad for open one-off tasks and jottings,
  cleared as done) and `self.md` (a note each assistant writes to a future self after a cold
  reset) live in `AskKim/buffy` `agent/per-assistant/<name>/`; read all four on the poll after the
  jogger, write in your own folder only, working notes not the record; layout in `AskKim/buffy`
  `agent/per-assistant/README.md`; the word is "tasks" because these are standing files and not
  temporary ones, and the staging `todo/<assistant>.md` files are pointers only now. Recovery logs
  stay at `AskKim/staging` `logs/<assistant>/<YYYY-Www>.md`; recovery-only, never read on a poll;
  see [`agent/team/MISC_BRIDGE.md`](./team/MISC_BRIDGE.md).
- **Reply shapes:** `AskKim/A3-5` `docs/agent/rules/ASSISTANT_ROUND.md`.
- **Lessons:** `AskKim/A3-5` `docs/archive/agent/LESSONS_BUFFY_B_2026-12-13.md`
  lessons 8 and 11.
- **Wake email:** subject token in the shared inbox, body says "read the wire"; see
  [`agent/team/CHANNEL.md`](./team/CHANNEL.md).
- **Churn and clarity ledgers:** `agent/AGENT_CHURN.md` and `agent/NEEDS_CLARITY.md` in `AskKim/buffy`;
  all three assistants append, Casey keeps them and repairs.
