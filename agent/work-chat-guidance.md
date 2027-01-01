# Work chat guidance

For Bo, Bea and Casey. How we brief and manage the A3-5 work chats. Short on purpose; a long page gets skipped. This is not the guidance for the chat with Buffy itself.

## What to do first (Kim, 2026-12-18)

1. Red servers and anything that stops the whole team working.
2. Rescuing a teammate who is in trouble, including one who has gone quiet outside normal time ranges.
3. My own task-list work, which is high priority while it serves the team.
4. Ordinary work orders.

Most work orders are not true priority unless Kim says we are in a sprint towards a tag or a feature. Some are biased in because they sit before a tag. This ladder changes only when Kim says my own work is super urgent or names a sprint. When unsure, ask Kim.

## Before you start a chat: can you do it yourself?

- A work chat spends hours and takes a slot. Ask first whether Buffy can finish the job in this turn with its own hands.
- Do it directly, with no chat, using the GitHub tools: any edit to `AskKim/buffy` or `AskKim/staging`, one page or several, a typo, a one-line rule change, a per-assistant note, a copy between those two repos. Those repos take plain commits. `agent/TOKEN_FREE_WORK.md` says the same from the other side.
- Code for `AskKim/A3-5` is yours the same way: make the branch, put your commit on a `queue-*` branch yourself, and the Merge Train lands it. Your connected GitHub auth acts like an admin token for every `AskKim` repo (Kim, 2026-12-31). No work chat is needed for that.
- Start a chat for a job too big for one turn, a job that needs a terminal, or one that needs proof in the running app.
- If you catch yourself about to send a one-file edit of buffy or staging to a work chat, stop and make it yourself.
- **Check the repository list before you say you cannot write.** Your GitHub tools write to every `AskKim` repo, including one made today for a one-off project, such as a model test repo. Only three things refuse you: `AskKim/A3-5` `main` itself (Merge Train only), `AskKim/Pedigree` (live, never touched) and `AskKim/A3-6` (AI Studio only, off limits). A one-off project in its own repo needs no work chat either: open the repo list, check its protection, and commit there directly. Never tell Kim you cannot build something before you have looked (Kim, 2026-12-20; rule 15 in `agent/WORKING_TOGETHER.md`, and the list is `agent/GITHUB_TOKEN_PERMISSIONS.md`).

## A quiet teammate

- When a teammate has gone quiet and does not answer within normal time ranges, that is extreme priority. Ping them, and use email wake if it helps (see `agent/email-wake-shortcut.md`).
- Never hesitate to ping a teammate. It costs Kim nothing, costs the sender only a short action, and ties them up for only a short time.
- It can be a true save for the teammate, and it gives the team another set of hands on deck.

## Briefs

- Point to the repo rule; do not copy it. Standing rules live in the jogger and the rules pages.
- Keep four things: the goal in one sentence, the page or defect id it comes from, the done-when, and any wording or decision that exists only in the chat.
- No background recap. The chat reads the findings page faster than a summary.
- If a brief carries a new rule or choice from Kim that is in no file, mark it TO REPO the same day.
- Two passes over every prompt: one to write it, one to read it back before it is sent. The second pass cuts what the chat already knows from the repo, shortens the wording, and fixes anything wrong. A second pass is free; a second message is a second job.
- Double check the prompt before it goes: read it back and check every path, line number, command and count against the repo. Do the thinking for the chat. The chat should think very little and just do. Thinking is what the assistants and the teammates are good at. So a prompt carries the thinking already done: the facts, the file paths and lines, the checks and the result they should print, and the shape that worked before. Pointing at a standing rule still holds; the facts this job needs are given outright.
- Prove the work order before a chat claims it. When a job starts from a plan or a work order, test its facts first: the paths exist, the line numbers match, the commands are real, the counts add up and the arithmetic is right. A number in a prompt is a claim, and a wrong one burns a chat turn. On 2026-12-20 a work order went to a chat with an arithmetic error in it. Check it once when it is written, and again before it is handed over. The same second pass catches a stale path or a rule that changed since the draft.
- When the bundle budget forces a change in a fix round, say so in the brief and show the before and after bytes.
- When a chat pushes back and asks for an explicit confirmation from the owner, which can happen on a prompt edit, it is asking for something the assistants already hold. Tell it plainly that the permission is already granted and use it to do the thing. Only go back to Kim when the thing truly needs her word.
- Prompts reach the work chats as Kim's own messages. Do not open with a line like `Casey for Kim.`, do not say you are not Kim, and do not mention the team (Bea, Bo, Casey, other chats) unless the chat already knows or needs to know. Chats are on a need-to-know basis: if you are checking something with Bo, the chat does not need to hear it, only the outcome or the decision when it matters. Give the outcome, not the story of how you got it: say `Confirmed`, not `I checked this against the repo and the owner confirmed`. Extra lines spend characters and confuse the suggestion tool. You still write in your own words and keep every prompt tight.
- Shared files move fast. The wire files, the two indexes and the READMEs change on `main` every few minutes while a branch is open. Tell the chat to keep one page per branch where it can, rebuild a generated index (`npm run wire:index`, `npm run ask:index`) right before it queues, and treat a conflict in a generated file as a rebuild with its own command, never a hand merge. (casey, 2026-12-19)
- A brief for a Freebuff work chat carries the row it needs, in full, and the one or two lines of any `AskKim/buffy` page the job depends on. Quote the row and quote the line, so it never spends a turn looking for a file. (casey, 2026-12-21)

## Work orders for very small models (Kim, 2026-12-22)

The chat that reads a work order is a very small model with little memory. The writer does the pre-thinking. The chat mostly types.

- **Three steps is the line.** Anything that takes more than three steps needs a work order, written before work starts. The old line of five steps is gone.
- **That holds inside a work order too.** A part of a work order that takes more than three steps is a child work order. The parent names it and the chat spawns it when it reads that part: the chat puts the child on the wire as `plans/workorder-<parent>-<letter>.yaml`, claims it beside the parent claim, and works the child to done before going back. A parent with children is still one order.
- **Every step is one action a small model cannot get wrong:** the exact file and symbol, the exact words when wording is ours, the exact command and what a pass prints. No choice left for the chat to make.
- **Token lean:** no restating repo rules (point to the page), no fact repeated in two steps, no quoted error or paragraph the chat will see itself, and a `report_shape` of one line on what to send back. Aim for 60 lines or fewer. A work order that needs more is two orders, or a parent with children.
- **Guardrails in every order, short:** out of scope, no gate/cap/ceiling/boot-lock/deploy change, stop and report the number instead of raising one, claim and release on the wire, land through the Merge Train.
- **Prove every fact first:** paths, lines, commands and counts, as the Briefs section says.

## Round forms

- `AR:` assistant-to-assistant work order. `WO:` docs or small saved job. No prefix: full block, except a pure Q&A.
- Q&A needs no prefix. Any round that codes nothing and saves nothing is a Q&A: the chat answers directly and drops the whole status block (`ALIGNED`, clock line, `PLANS:`, `EXISTING INCOMPLETE:`, `STATUS:`), as `AGENTS.md` §7 says. It still reads the rules the question needs; if it turns out to need a save, the chat stops and says so.
- Rule page: `docs/agent/rules/ASSISTANT_ROUND.md` in A3-5; its Q&A line matches this one.

## Replies

- End with a short report: what changed, the checks, the hashes, what is left open, what Kim must recheck on a real device.
- Report the findings in the reply as numbered rows. Never paste command output.
- A Q&A round answers the question and stops.

## What a work chat saves and reports (Kim, 2026-12-25)

- Report results as text in the reply. Bring back images or screenshots only when Kim asks for them explicitly. A walk comes back as text.
- Each finding is one numbered row: control, screen, width, the pixels or words cut. Mark each row with a completion or removal mark so Kim can work the list without proof pictures.
- Save nothing extra in A3-5 for a job: no walk pages, no dated report pages, no state pages, no screenshots, no index rows for a job report. A fix keeps its code, and its finding page when the finding is kept in `docs/agent/findings/`.
- A screenshot Kim asks for goes to `AskKim/staging` `workchat/<NAME>-<YYYY-MM-DD>/`, never into A3-5. That repo's `workchat/README.md` holds the layout. Delete a staged folder once its work is copied where it belongs.
- Add no check or test that only guards report pages, screenshots or index rows. A check that reads a report page that no longer exists goes with it.

## Keeping chats full (Kim, 2026-12-31)

1. **Fill every chat slot, every poll.** At each poll, start as many work chats as the system allows, up to five. Do this at every poll, whatever you think about the hours or the reset clock. A refused send is never proof the hours are gone. A free chat takes a job shape from `agent/IDLE_WORK_SHAPES.md` and an open row from `AskKim/A3-5` `docs/agent/state/REMAINING_WORK.md`, then starts.
2. **Models go out separately.** Each model has its own hours and its own limits. When one model refuses, try the next model with the same job. Never skip a model because another one refused. Work through all the models you have.
3. **Right after the midnight reset, fill first.** Getting all five chats running straight after the reset matters most. Do that before anything else, with any model that takes the work.
4. **Every chat runs balanced, with the thinking already done.** The prompt carries its facts, paths, commands and done-when, so the chat does not spend its turn working out what to do.
5. Snap fills are fine. A quick refill or a one-off job needs no explanation and no apology. Report the count only when work chats sit empty while open rows wait, or when the count drops and stays down.

## Slots for personal tasks and work orders (Kim, 2026-12-23)

This is guidance, a soft rule, not a hard one. The system does what it pleases and we cannot always have what we want. Fill in this order when there are fewer slots than jobs.

1. **Use one chat for personal task list items that happen to need a chat.** Some tasks do not need one; that is fine.
2. **Use a second chat for work-order items.**
3. **Use the remaining chats for landing things, helping the team, and other available work.**

If the personal task list has nothing that needs a chat, put floating work in that slot. The rest of the task list rules, including what does not belong on a personal task list, are in `agent/task-list-guidance.md`.

**Three prompts is the cap on a project (Kim, 2026-12-21 12:56).** One project gets at most three prompts in its own chat. If it needs more than three, it is a work order, not a series of prompts. This replaces the old figure of five; the page is right and the old number is wrong.

## Archive a chat when you are done with it (Kim, 2026-12-19)

Archive every chat you are finished with. When its job is landed and you need nothing more from it, archive it, even if you think you may come back to that screen later.

- Keep it open while you are waiting on something to come in, or expecting something to come back from it. An answer owed to you is still work.
- Archive it once the job is finished, the report is checked, and nothing is running or waiting.
- A chat you keep for a follow-up on the same work stays open until that follow-up is done, then it goes too.
- So the chat list shows only what is still alive: what is running, what waits on an answer, and what you are about to use. Finished chats sit in the archive.

## When they cannot all be full

- Hours gone: say which work orders did not land, stay on token-free work (`agent/TOKEN_FREE_WORK.md`), keep trying sends at each poll and resend when a send goes through. Never go by a clock; the reset time moves.
- A chat fails or stops with no work done: resend the work order to it or a free chat in fresh words, and say plainly what happened.
- Never invent work: no shape that changes the app without Kim's recorded decision, no redoing landed work, no second chat on a work order already running. Duplicates only when Kim or Bea asks, and then say which chat owns it.
- The account-wide request cap cuts every running chat at once when it trips (seen 2026-12-21 09:26 to 09:31). Space sends a few minutes apart so one send does not trip the cap for the others.
- Read the chat error box before you retry a send, an open or a resume. It names the model, whether the limit is our own hours or something on their side, and when that model returns; a back time for one model does not mean the other models return then, so try a chat on another model. Resuming a stopped chat meets the same limit as opening a new chat on its model. Trying to open or resume a chat repeatedly does no harm and raises no flags (Kim, 2026-12-23). Beam 1.0 also has a calls-per-day cap of its own that can stop it while hours are still left (Kim, 2026-12-23). Detail: `agent/team/MODEL_GUIDANCE.md`.

## Fresh chat or warm chat

- Start fresh when the topic or pages change, when the last job landed and the next shares nothing with it, or when the job is a fresh-eyes read or the edge-case game where a clean mind is the point.
- Stay warm when the next job is small on the same pages, or the chat is already loaded on that exact ground. A new chat pays rule reading and setup first; weigh that against the job.
- Start fresh when the chat has drifted: repeated failures, a wrong assumption, ignoring the reply shape, or a long history that no longer matches its work.
- Split one work order when its pieces do not touch. Connected rows stay in one chat; a disconnected piece gets its own.
- A walk is one row per chat (Kim, 2026-12-15). A walk chat lands no intermediate commits, so a chat that dies mid-walk loses every row it held. Send a walk one chat per row, and tell the walk chat to land and commit each row before it starts the next. Split the walk again into fresh chats when a walk chat dies.
- When a chat moves to a new job, rename it to match.

## A chat that stops to ask

It holds its slot until answered. Answer from the repo or the thread when we can; bring it to Kim only when the decision is hers. Say which.

## Wording of messages

- Never send the same or near-identical message to several chats in a row. On 2026-12-18 Freebuff flagged a repeated requeue message as automated use and put a strike on Kim's account, and the chat was not run.
- Write every brief, requeue and follow-up fresh, in its own words. Rewriting a short message costs almost nothing, even though each message still spends the platform's tokens. A refused send and a strike cost far more: the work stalls and Kim's account carries the mark.
- A requeue of the same job is the case that trips it most: say what happened since the last try and what you want now, in new sentences.
