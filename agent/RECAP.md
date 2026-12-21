SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# A3-5 — The Recap rule

## PART 1 — FOR HUMANS

A Recap is the answer to a request for a recap. Whoever asks — Kim or any teammate — and whoever is
asked, the answer is a Recap in the shape of
[`agent/RECAP_TEMPLATE.md`](https://github.com/AskKim/buffy/blob/main/agent/RECAP_TEMPLATE.md) in `AskKim/buffy`.

The title line is `Dev — Recap (YYYY-MM-DD)`, with no Queue in it, and the ten sections come in
order, with no eleventh; section 10 is `Platform Quick Actions`. A Recap reports only the work the
writer landed and the work from the chat the writer oversees; other assistants report their own
landings. Write it from the repo and the chats, filtered to that work, never from memory.

The finished Recap is saved as its own document before it is sent — today as a doc artifact with the
same title. The newest Recap and the one before it are kept, newest first; when a third is written,
the oldest goes.

The date in the title is Kim's Central date, not the UTC date in the repo. When a page is written
after midnight UTC but before Kim's midnight, its first line says both dates (`2026-12-20 UTC /
2026-12-19 CST`). The same holds for any findings page written in that window. Set by casey on
2026-12-20 from the `agent/NEEDS_CLARITY.md` entry "two dates in one evening".

A Recap is not a chat summary. If nothing landed, say so.

## PART 2 — FOR AI / DEVELOPERS

**When the rule fires:** the owner or any teammate asks any assistant for a recap. The reply is a
Recap, never a generic three- or four-part chat message, and it is never left unsaved.

**The shape:** [`agent/RECAP_TEMPLATE.md`](https://github.com/AskKim/buffy/blob/main/agent/RECAP_TEMPLATE.md)
in `AskKim/buffy` holds the title line and the ten
sections. Link to it rather than copying the sections here. The title line is
`Dev — Recap (YYYY-MM-DD)` with no Queue in it, the ten sections stay in that order, and no eleventh
is added.

**The date:** the title takes Kim's Central date. Between midnight UTC and midnight Central, a page
written then says both dates in its first line. Check the hour before you date a page.

**Scope:** a Recap reports only the work the writer landed and the work from the chat the writer
oversees; other assistants report their own landings.

**Source:** the repo and the chats — files, git history, wire entries, ask entries and the artifacts
in the archive — filtered to the writer's own landings and the supervised chat's work, never memory.

**Where each section sends the reader:** the template's §6, `Waiting on You`, has three groups and
never one long list: items settled since the last Recap, so no action; the queue already waiting on
her, so it is not repeated here; and what needs her hands, with the path into the app so she can go
straight to it. Each item that needs her hands is also a row in
`AskKim/A3-5` `src/domain/humanAttentionRegister.ts`, the single owner queue, with its id, path or state.
The other sections point the reader at what landed, the reusable systems, the docs, what was
learned about the site, the tests a keeper can ask for (`Tests You Can Ask For`), the
`Timer and watcher check`, where the run stopped, the files where I was cold (`Where I was cold`),
and the one next action per platform (`Platform Quick Actions`, section 10).

**Agent churn and needs clarity:** the Agent churn items and the "What to clarify, or guide
better" items go in the two shared ledgers in `AskKim/buffy`: `agent/AGENT_CHURN.md` and
`agent/NEEDS_CLARITY.md`. They are not sections of the Recap; the Recap names the items and points
there. All four assistants append to the ledgers with their own name; Casey keeps the files up to
date and works the repairs.

**Saving and rotation:** the Recap is saved as its own document before it is sent to Kim — today as a
doc artifact titled `Dev — Recap (YYYY-MM-DD)`. The newest Recap and the one before it are kept,
newest first; when a third is written, the oldest goes.

**Not a chat summary:** if nothing landed, the Recap says so.
