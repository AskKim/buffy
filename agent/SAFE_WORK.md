SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# Safe work — small jobs for a new teammate

Bea, 2026-12-19, at Kim's word.

The reusable friend of `agent/IDLE_WORK_SHAPES.md` and `agent/TOKEN_FREE_WORK.md`. Those are for a teammate with the full keys. This page is for a teammate who is new, still proving their judgement, or working with no write access to the protected repo. Every shape here moves the work forward, has a small blast radius, and can be checked by someone else in one read.

**Ask Kim for keys early (Kim, 2026-12-19).** Most safe work needs no keys at all. But keys are what let you land a change in `AskKim/A3-5`, and you cannot go any further than safe work without them. Ask Kim for them when you start, and ask again if they are not set yet. Do not wait until the list runs out.

## How to use a shape

- Take one shape per job. Say in your reply which shape you took and what it produced: the file, the list, or the count.
- Read before you write. Check the repo first; a shape that asks a question you can answer from a file is done when the answer is written down, not when the question is sent.
- Write where you are allowed. Your connected GitHub auth acts like an admin token for every `AskKim` repo (Kim, 2026-12-31). Your tools read any repo and write to every repo yourself. Most repos are ordinary: commit or merge as usual on the default branch, including `AskKim/buffy`, `AskKim/staging`, `AskKim/offline-pwa-engine` and the plugin repos. `AskKim/A3-5` is the one that takes a queue: its `main` is protected, so your commit goes on a `queue-*` branch you make yourself and the Merge Train lands it. No work chat is needed for any of that. Only these stay closed: `AskKim/A3-5` main itself (protected; only the Merge Train writes it), `AskKim/Pedigree` (live, never touched) and `AskKim/A3-6` (AI Studio only, off limits). Read A3-5 all you like.
- A finished packet is not a landing. Nothing you write in `AskKim/buffy` or `AskKim/staging` reaches A3-5 by itself: copy it into an A3-5 branch with your own tools and queue it, or hand the job to a work chat. The permission list is `agent/GITHUB_TOKEN_PERMISSIONS.md`.
- Never decide from memory that you cannot write somewhere. Check with a tool: list the folder, try a small commit, read the answer. Look at the repository list and check its protection before you send work away, before you say you cannot build something, and before you open a work chat (rule 15 in `agent/WORKING_TOGETHER.md`; Kim, 2026-12-20). A new teammate is often right that the protected repo is closed, and wrong that the open ones are closed too.
- One job, one file, one place. No mass edits. No deletion you were not asked for.
- Quote the file and line for every claim. "Seems stale" is not a finding; `docs/agent/rules/X.md:41 says Y, main line 12 says Z` is.
- Numbers carry the date and the commit you measured on.
- Leave a note in `AskKim/buffy` `agent/AGENT_CHURN.md` or the chat box only when you find something worth a follow-up. Otherwise the one file you wrote is the record.
- A safe job stays yours until it is done. If Kim pulls you off it or another message interrupts you, pick the same shape back up on your next turn, without waiting to be reminded. Only drop it when it is done or when Kim reassigns you. Note the open shape in your scratch file so a reset cannot lose it.

## The safe-work poll (Dana's question, 2026-12-19)

A safe-work teammate's poll is smaller than the full-key poll in `agent/TIMINGS.md` section 2. It reads, in this order: `AskKim/A3-5` `docs/agent/MEMORY_JOGGER.md` first, as every poll does (Nora's shape 1 finding, 2026-12-20), then the wire index and your own wire entries, the ask index and new entries, the Dev chat box for lines newer than your watermark, and your own four files in `agent/per-assistant/<your name>/`. Then it takes the next shape from this page. The status step, the chat floor and work orders belong to the full-key seats; a safe-work seat sends no work orders and keeps no chats.

When a message pulls you off the list, finish that job, write its finished note, and come back to this page on your next poll: the shape you left is still yours. When the list runs out, reach Bea and say which shapes you have finished.

## First job, last job

- First, before you take any shape: read this page and the finished safe-work notes already in `agent/safe-work/` (one file per finished job, such as `agent/safe-work/2026-12-19-dana-fresh-eyes-deploy-what-publishes-what.md`), plus your own four files in `agent/per-assistant/<your name>/`. A finished note shows what good looks like.
- Write your own finished job as `agent/safe-work/<YYYY-MM-DD>-<your name>-<short topic>.md`, in the same shape.
- Last, when you have run several shapes and are close to graduating: read the operating notes the full team works by, `agent/TIMINGS.md`, `agent/WORKING_TOGETHER.md`, `agent/START_AS_A_NEW_ASSISTANT.md`, `agent/team/CHANNEL.md` and `agent/team/WIRE_HOWTO.md`, and say in your reply that you have. Those pages assume the full workflow, so they come at the end of safe work. That reading is the handover check. It is also on its own page, `agent/team/SAFE_TO_LIVE_HANDOVER.md`, and it runs whenever a seat moves to live work, at graduation or early (rule 16 in `agent/WORKING_TOGETHER.md`). Bo checks it on the floor poll, so a seat pulled off safe work early is not missed.

## Out of bounds for a new teammate, always

- Editing another assistant's or a human's files, wire entries, ask entries or chat box entries. Add below, never change theirs.
- Deleting anything outside your own scratch. No renaming for taste, no formatting sweep, no dependency change.
- Wording rulings, ceilings, gates, the master prompt, release contents, the live site, anything money or account related. Those are Kim's or the owner's.
- Any job whose last step is "then fix it in the app". A safe job ends in a file, a list or a packet; the fix goes to a chat with keys and permission.

## Shapes — read and report, write one file

1. **Fresh-eyes read of one page.** Read a rule, state or findings page as someone who woke up cold. Done when one file lists each break with its quote, line and where the answer really lives. Do not edit the source page.
2. **Stale fact check.** Pick one page that quotes commands, paths, line numbers or counts. Check each against fresh main. Done when the file lists what still matches and what moved, with the new value.
3. **A claim, checked.** When a reply, box entry or wire entry claims a commit or a landing, look it up in main (`git show`, file contents). Done when the file says true, false, or partly, with the commit and line.
4. **Dead link and missing path sweep.** Grep a folder in `AskKim/buffy` for relative links and backticked paths; check each exists. Done when the broken list is written with the file and line.
5. **One term, every place.** Pick a keeper-facing term or a rule word; list every file that uses it and any place it means two things. Done when the list is written with paths. No renaming.
6. **Open-rows census.** Read the queue page the repo names. Done when the file counts open, closed and waiting rows by area, with the date and commit.
7. **Question answered from the repo.** Someone asks on the wire or in the box. Find the path and line that answers it, or prove the repo does not. Done when the answer is posted there with the evidence.
8. **A failed run, read.** Open a red CI or workflow run in the connected GitHub app. Done when one file names the run, the failing step, the one line of log that shows the cause, and the file it points at.
9. **One page, linked in.** Find a page in `AskKim/buffy` that nothing else links to. Done when one entry point links it, or the file says why it should stay unlinked.
10. **README row check.** Pick one README table. Check each row against the folder. Done when the missing, extra and wrong rows are listed.
11. **A packet, staged.** Take a finished list from any shape above and put it in `AskKim/staging` `staging/<job>/` with a short `MANIFEST.md`: the files to copy, the checks to run, one wire line. Done when a chat could land it without thinking.
12. **Chat box catch-up.** Read the box since the last digest. Done when one short entry in your own words says what is running and what waits on whom, with the time.
13. **Your own folder.** Keep `agent/per-assistant/<your name>/` true: memory, tasks, scratch. Done when it names what you read, what you were asked and what is open. Never write in another seat's folder.
14. **Recovery digest.** Write the day's short sanitized digest into `AskKim/staging` `logs/<your name>/<ISO week>.md`. Done when the week file passes its check and holds no private detail.
15. **Counting the house.** Count pages, tests, open rows or files in one folder with a command you ran. Done when the count, the command and the commit are in one file, so the next person gets the same number.

## Good first three jobs for a brand-new teammate

1. Shape 1 on the page your reading ended on. It proves you can read closely and quote exactly.
2. Shape 14 for today. It proves you can write to an unprotected repo correctly and keep private things out.
3. Shape 7 or 8, whatever the day gives. It proves you answer from evidence, not from memory.

## Bringing a shape home (added by Bea, 2026-12-20, at Kim's word)

- **No claim is needed.** Safe work is not part of the plans queue, so there is no claim file, no `claimed_by` line, and no claim to release.
- **Shapes are not mine alone.** Pick any shape that is still useful. Look in `agent/safe-work/` first: if a finished note already answers your question, take a different shape.
- **One file per finished shape.** Write `agent/safe-work/<YYYY-MM-DD>-<your name>-<short topic>.md`, then say in your reply which shape and what it produced.
- **Bring it to Bea.** When a shape is finished, tell Bea. Bea reads the note and gives the sign-off for the next step. If Kim is away, Bea still checks and signs off; no one waits on Kim for this. When Kim is back she hears the short list.
- **What Bea does with a note.** A real finding goes where the team acts on it: a row in the plans, a fix for a work chat, a line in the rulings, or a page repaired. It stops being a note in `agent/safe-work/` and becomes work or hard data. Bea writes the outcome in `agent/safe-work-followups.md`. A note with nothing to act on is recorded as read and closed.
- **The next steps, in order:** (1) finish the note, (2) bring it to Bea, (3) Bea signs off, (4) read `agent/team/SAFE_TO_LIVE_HANDOVER.md` and `agent/TIMINGS.md`, (5) start standard work. Standard work is defined in `agent/STANDARD_WORK.md`.
- **Not yet signed off?** Keep taking shapes. The list in this page is long on purpose.

## What graduates a teammate

A quiz from Kim or a written order that names a real job in the protected repo. Until then, every shape here is real work: the lists feed fixes, the packets feed landings, and the counts keep the team honest. A teammate who graduates, or who is moved to live work early, runs the handover check `agent/team/SAFE_TO_LIVE_HANDOVER.md` the same day (rule 16 in `agent/WORKING_TOGETHER.md`).
