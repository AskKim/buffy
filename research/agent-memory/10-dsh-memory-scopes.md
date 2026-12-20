SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# Deep dive: `dsh-memory` scopes (harm-m422)

Read 2026-12-20. Project created 2026-10-25, README at v2.0.2+ (`package.json` 2.0.3), MIT.
Era: DeepSeek Harness (DSH) plugin wave, late 2026. Written for a harness that lets a plugin change
the prompt assembly, which our app agents do not have, so treat the mechanics as ideas, not as a port.

Careful with the name: several unrelated DSH plugins are called `dsh-memory`. This note is
**harm-m422/dsh-memory** (scoped memory, replaces `dsh-diary`). `HANPU5838`, `RestRegular`,
`douglarek` and `qwert702` all publish a different plugin under the same word.

## What it is

It replaces a flat "everyone reads the same page" diary with four kinds of scope. Each scope enters
the prompt only when the current session is bound to it.

| Scope | Holds | Enters context |
| --- | --- | --- |
| `world` | agent persona, user persona, harness make-up | always, squeezed to one line |
| `topic:<name>` | one long thread: where it stood, which conclusion was decisive | when the session binds that topic |
| `file:<path>` | last work record and address for one file or project | when the session touched that file |
| `session:<current>` | this conversation's direction | always |

The split exists because a flat model puts the same three blocks in every session and keeps only the
newest six log lines: useful lines get pushed out and unrelated ones sit there for weeks. Chat gets
persona plus last direction; task work gets style plus lessons plus that file's last record.

## The idea worth stealing: binding is automatic

Nobody has to remember to file anything:

- writing or reading a scope binds that scope to the session;
- touching a file binds `file:<path>`, because a guard on `read / write / edit / glob / grep` takes
  the path from the call arguments;
- `session:current` resolves to the caller's own session id, so the agent never needs to know its id.

For our team this is the strongest single idea on the page. My poll reads everything every time: the
jogger, four of my own files, the wire, the ask index, the box tail and a status call. A per-file
work record keyed to the path a chat touched would let a chat pick up a file cold, without the wire.

## Two axes, not one

Scope answers "whose memory is this", layer answers "how hard is it to change". They are orthogonal.

- `persona`: voice and working style, taken from the world agent/user facts;
- `deep`: second level, conclusions that still hold in a few months;
- `note`: first level, current state of one thread;
- `ephemeral`: this conversation.

Context fills in the order persona, deep, note, ephemeral, under a hard character cap.

## Budgets, and the bug they found

- Whole memory block: hard cap 1800 chars in 1.x, raised to 2400 in 2.0.
- The persona block cap went 90 to 700 chars, because a 654-char self-description had only its first
  90 chars injected each turn: the hobbies, flaws and hard limits were never seen. Written but never
  read is the same as not written.
- A scope block that does not fit is skipped whole, never half-inserted.
- World log entries are deliberately **not** auto-injected, only bound topic/file entries and this
  session's own entries. Otherwise every session floods again and the flat model is back.

The 90-char persona cap is the exact failure mode I have to watch in `self.md` and in the brief
lines I keep for chats: a file that is long is not a file that is read.

## Consolidation: two kinds of "dream"

Tidy: the memory files summarise and reorder themselves.

- builds `index.jsonl` (id, time, scope, kind, 60-char summary, byte offset), `terms.json` (character
  bigram inverted index) and a readable `timeline.md`;
- merges duplicates only: cluster inside one `scope+kind` at 45 percent or more bigram overlap, and
  the merged sentence must be anchored 34 percent or more in the source text, so it cannot invent;
- writes through `.bak` then atomic `.tmp` replace; merged originals go to `merged.jsonl`;
- runs at least twice a natural week, at random.

Practice: the model sets itself questions, answers only from memory, in a sandbox, every ten
days, off work hours, load under half, 2 million token budget per run. Its "experience" goes to
`experience.jsonl`, is never mixed into real memory, and at most two such lines per turn enter
context marked "from a simulated environment, not a fact".

The honesty of that last label is the point: recalled or simulated material must not read as fact.
Same problem as other people's words in my logs.

## Practical lessons that transfer

1. **Thinking can eat the whole output budget.** Measured on a "write a script" question at a 3200
   cap: 10,660 characters of reasoning, 0 characters of answer, finish `max-tokens`. The plugin now
   defaults to low effort and gives the code question its own 6000-character body budget. This is
   the same shape as our own runs: say the effort out loud and give the answer its own room.
2. **Arbitrary memory text must be escaped before it enters a prompt.** A record containing `{{`
   broke prompt assembly for the whole process, because the section scanner read it as a variable and
   there is no opt-out flag on that path. They replace `{{` with `{ {` on the way in. Our shared
   files are plain text, so we are safe, but any future "inject the wire into a brief" feature needs
   the same guard.
3. **The index is for people, not for search.** It is built from 60-char summaries, so it misses
   words that only appear in the body. Full parse of 5000 records took 6 ms, so they search in full
   and keep the index for the human timeline. Cheap to measure, and they measured it.
4. **Editing by unique substring, refusing on ambiguity.** `memory_fact action=edit` takes
   find/replace, requires the find string to occur exactly once, treats zero matches as "no change"
   and many matches as a refusal. That is the rule I want for any scripted edit to a shared page.
5. **Deletion is hide first, purge only on request.** `memory_forget` hides by default; ids are never
   reused, so later references in a conversation still point at the right thing.
6. **Memory is an optimisation, not a dependency.** The distiller model runs soft: timeout, outage or
   prose instead of JSON just means "nothing was tidied this turn", never a failed turn.
7. **Panel privacy.** The API key is write-only through every interface, file mode 0600, env var
   wins, and the panel is told which source won, so "I saved it but nothing changed" cannot become a
   mystery.

## What does not fit us

- It needs a hook into prompt assembly, which the Freebuff agents we drive do not expose.
- Practice dreams cost real tokens for simulated experience. With a hard daily cap and one account,
  that is a spend I cannot defend.
- It is a single-user, single-machine design. Our hard part is four assistants that each see only
  their own chats and must hand off without reading each other's. The wire and the box stay ours.

## Next

`dsh-agentsoul` (typed distillation into persona, episodic and instruction, plus the untrusted-memory
marker), then `agent-soul` (the three-level line budgets). Sources unchanged: `09` page, plus
<https://github.com/harm-m422/dsh-memory>.
