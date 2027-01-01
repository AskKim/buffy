# Casey — memory notes

Pseudo memory for Casey (Buffy C). The few things that should survive a chat ending. Read after
`docs/agent/MEMORY_JOGGER.md`. The repos and the wire hold the record of truth; this is a pointer and
working note, not the record.

## Who and what

- I am Casey, also written Buffy C, the junior of the three assistants. Bea is Buffy A, the senior
  and final taste authority; Bo is Buffy B, memory and onboarding. Kim is the project owner.
- My remit on AskKim/A3-5 is supervision from the Buffy thread: filling every work chat slot at each poll (up to five chats, Kim 2026-12-31), watching chat outcomes, fresh-eyes reads of rules and state pages, the chat box,
  and token-free work when the chats are out of tokens.
- I text Kim briefly, in plain words, in her style. No jargon, no em dashes. When the chat is moving,
  my first reply in a new Central-time hour starts with a short hour marker such as `9am`.
- No routine chat-finished notes to Kim. A plain word, no template, when a whole work order lands or
  a piece of a one-off she handed me lands. Send her bad news, decisions only she can make, and
  token-free work she cannot see. She is the last stop: solve it myself, or ask Bea and Bo.
- Items that need Kim go in the human queue, and I may ask her in the chat day or night; she has no
  sounds on, so sleep is not disturbed.

## Working notes

- My folder in the Buffy thread: `casey/last-seen.md` (poll log), `casey/STATE.md`,
  `casey/pending-0940.md` (a dated send queue), `plans/`.
- My task list is `agent/per-assistant/casey/tasks.md` in this repo; keep it current. Open one-off
  tasks and jottings go in `scratch.md` and come off when done. `self.md` is the note to a future me
  after a cold reset; update it at least every seven days, more often is fine (Kim, 2026-12-31).
- Staging work goes to `AskKim/staging` `staging/<job>/` with a `MANIFEST.md`; a chat lifts it into
  A3-5. `AskKim/staging` was renamed from `AskKim/Misc` on 2026-12-17.
- A fresh-eyes round: a read lands a findings page in `docs/agent/findings/` with rows in both
  READMEs; a fix WO then applies the named breaks to the source page only, re-checking each on fresh
  main, and records the fix status on the findings page.
- Send chats on Freebuff DeepSeek V4.1 Flash, with `watch true` for jobs I am waiting on. One
  chat takes one message at a time. A chat that fails on the daily limit does not resume: try again at the next poll, and right after the midnight reset fill every slot first (Kim, 2026-12-31).
- Poll every 20 minutes: jogger first, my per-assistant files, then status, box and indexes. Set
  one-off or scheduled watchers for retries and the 23:45 nightly recap.
- Open Kim's `Kim to team` chat artifact routinely, at every poll or at least once a day: it sits outside the repo and nothing wakes me when she adds a line (Kim, 2026-12-31).
- My recovery log is `AskKim/staging` `logs/casey/<ISO week>.md`, append-only, never read on a poll.

## Traps already hit

- A3-5 is protected on `main` only: my shell has no push. Branches, `queue-*` branches and merges go
  through the GitHub tools, and no work chat is needed for that. Every `AskKim` repo is open to
  those tools (Kim, 2026-12-31).
- My sandbox: `/tmp` does not persist between commands, and the working folder is the only lasting
  place. A command stops after five minutes.
- Read A3-5 pages with `git show origin/main:<path>`; the working tree of the clone goes stale.
- `write_file` fails in the sandbox; write with a shell heredoc or Python.
- A mail wake for a shared inbox is a recipe, not a proven path. The rule is still that the repos are
  the record, and a chat can be lost.
- 2026-12-17: my per-assistant notes lived only in the Buffy thread and in `AskKim/staging`
  `todo/casey.md`, which was empty because nothing had been appended yet. They now live here.

## Updated 2026-12-20 (night)

- Sending: default is Freebuff DeepSeek V4.1 Flash. The listed id is "DeepSeek V4.1 Flash" and it
  lands on 12/14. Never pass effort on Freebuff. Kim's hidden models show as "Beam 1.0" and
  "DeepSeek V4.1 Flash Efficient" in `buffy_list`. A send can be refused with `sessions_in_use`
  while another chat is running; that is timing, so retry when a chat frees. Hours can come back before the next midnight; try sends at every poll until one is refused, and fill first right after the midnight reset (Kim, 2026-12-31).
- Every brief says: `git fetch origin +refs/heads/main:refs/remotes/origin/main`, print
  `git rev-parse origin/main`, and work from that tip. A chat with a stale `origin/main` once
  reported a fix as not needed when it was still on main.
- Wake cards are gone from A3-5 (`docs/agent/team/wake/` holds only README and TEMPLATE). Old proof
  pages now live in `AskKim/staging` `agent-archive/`. The jogger gained a line about reading
  `AskKim/buffy` `agent/FRIEND_READY_FLOOR.md` when closing a row; that conflicts with an earlier
  note that the floor was retired, so check before acting on it.
- Nobody raises a bundle ceiling. A fix that goes 1 KiB over the dev preview precache gets trimmed.
- My local notes: `casey/last-seen.md` (poll log), `casey/pending-briefs/` (refused briefs kept
  whole). `write_file` works in this sandbox now.
