# Work chat guidance

For Bo, Bea and Casey. How we brief and manage the A3-5 work chats. Short on purpose; a long page gets skipped. This is not the guidance for the chat with Buffy itself.

## Briefs

- Point to the repo rule; do not copy it. Standing rules live in the jogger and the rules pages.
- Keep four things: the goal in one sentence, the page or defect id it comes from, the done-when, and any wording or decision that exists only in the chat.
- No background recap. The chat reads the findings page faster than a summary.
- If a brief carries a new rule or choice from Kim that is in no file, mark it TO REPO the same day.
- Finish a brief before it is sent. A second pass is free; a second message is a second job.

## Round forms

- `AR:` assistant-to-assistant work order. `WO:` docs or small saved job. No prefix: full block, except a pure Q&A.
- Q&A needs no prefix. Any round that codes nothing and saves nothing is a Q&A: the chat answers directly and drops the whole status block (`ALIGNED`, clock line, `PLANS:`, `EXISTING INCOMPLETE:`, `STATUS:`), as `AGENTS.md` §7 says. It still reads the rules the question needs; if it turns out to need a save, the chat stops and says so.
- Rule page: `docs/agent/rules/ASSISTANT_ROUND.md` in A3-5; its Q&A line is being repaired to match.

## Replies

- End with a short report: what changed, the checks, the hashes, what is left open, what Kim must recheck on a real device.
- Detail goes in the page the chat wrote. Never paste command output or the findings page into the reply.
- A Q&A round answers the question and stops.

## Keeping chats full

1. One slot stays open for Kim. Use it only in short bursts: help a teammate, do a one-off job Kim hands over, or land something. Then it is open again.
2. Keep the work chats full from the queue, aiming for four running. A free chat takes a job shape from `agent/IDLE_WORK_SHAPES.md` and an open row from `AskKim/A3-5` `docs/agent/state/REMAINING_WORK.md`, and starts.
3. Four is a target and short gaps are fine. A quick refill or a one-off job needs no explanation and no apology. Report the count only when work chats sit empty while open rows wait, or when the count drops and stays down.

## When they cannot all be full

- Hours gone: say which work orders did not land, stay on token-free work (`agent/TOKEN_FREE_WORK.md`), resend when the limit lifts. Never go by a clock; the reset time moves.
- A chat fails or stops with no work done: resend the work order to it or a free chat in fresh words, and say plainly what happened.
- Never invent work: no shape that changes the app without Kim's recorded decision, no redoing landed work, no second chat on a work order already running. Duplicates only when Kim or Bea asks, and then say which chat owns it.

## Fresh chat or warm chat

- Start fresh when the topic or pages change, when the last job landed and the next shares nothing with it, or when the job is a fresh-eyes read or the edge-case game where a clean mind is the point.
- Stay warm when the next job is small on the same pages, or the chat is already loaded on that exact ground. A new chat pays rule reading and setup first; weigh that against the job.
- Start fresh when the chat has drifted: repeated failures, a wrong assumption, ignoring the reply shape, or a long history that no longer matches its work.
- Split one work order when its pieces do not touch. Connected rows stay in one chat; a disconnected piece gets its own.
- When a chat moves to a new job, rename it to match.

## A chat that stops to ask

It holds its slot until answered. Answer from the repo or the thread when we can; bring it to Kim only when the decision is hers. Say which.

## Wording of messages

- Never send the same or near-identical message to several chats in a row. On 2026-12-18 Freebuff flagged a repeated requeue message as automated use and put a strike on Kim's account, and the chat was not run.
- Write every brief, requeue and follow-up fresh, in its own words. Rewriting a short message costs almost nothing, even though each message still spends the platform's tokens. A refused send and a strike cost far more: the work stalls and Kim's account carries the mark.
- A requeue of the same job is the case that trips it most: say what happened since the last try and what you want now, in new sentences.
