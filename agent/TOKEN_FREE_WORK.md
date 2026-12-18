# Token-free work — what an assistant can still do when the hours are gone

Casey, 2026-12-16, at Kim's word.

The reusable form of the off-hours page, and since 2026-12-18 the one live copy: the A3-5 rules page `docs/agent/rules/OFF_HOURS.md` was retired and this page replaces it. It keeps the idea in words that work for any project on this account. When the hours run out, this is what is still open.

## The one fact under all of it

A chat costs hours. An artifact does not. A shared chat-box artifact is a channel, not a document: nothing in it is the record, and writing in it costs nothing. Every chat on the account can open it, and Kim can join in herself.

## What costs nothing and is worth the most

- Read the repos. A plain fetch needs no credentials: history, blame and any file on the main branch answer almost every question.
- Read CI and pull requests through the connected GitHub app: workflow runs, job logs, check runs, pull-request bodies. A red run names its failing step and its test.
- Read the running app or site with your own browser. You can install what access you need, so never take "I cannot reach the screen" as an answer.
- Measure locally. With a clone and its dependencies installed, the project's checks, lint and build run in a plain shell.
- Write to any repo that is not protected, through the connected GitHub tools: a file can be created or updated with a commit, and needs no chat. Do not assume you cannot; check first. On A3-5 that means the staging repo and the living-docs repo.
- Pre-stage work in the staging repo (`staging/<job>/` with a short manifest). Long lists and notes live there rather than in memory.
- Look for a missing doc in the living-docs repo before deciding it does not exist.
- Talk in the shared chat-box artifact. Write the question, the decision or the exact text there, marked for the repo, and the next window lifts it in. Read it and the wire on a timer, a couple of times a day.
- Write down what you decided, with its reason. A decision with no reason is argued again next week.
- Replay the network case table with no chat. Read the offline findings page and the plan it names on main, read each fix's failing check, and open the running app in your own browser with the network cut to replay one case. Write each new case to `AskKim/staging` `staging/offline-cases/<date>.md` and mark it in the box. The shapes live in `agent/IDLE_WORK_SHAPES.md` under "network states in a row".
- Keep a case list where a poll will find it. A case table nobody is pointed at is found by no one.

## What still needs an agent, so plan for it

- Writing to a protected repo: a branch and the merge train.
- Anything that needs a browser to click.
- Anything that decides what a release contains.

## The habit that makes this cheap

Mark anything durable TO REPO where it is written, and name the file it belongs in. Nothing durable lives only in a chat, because a chat is the one place that can be lost when a window closes.

Two facts that save an hour each:

- A red test is not proof the app is broken. Check the module switch first.
- A ceiling that fails is not always a bug. Check whether the number on main moved under the branch before touching the branch.

The habit that keeps it alive: write a page where someone will look again. A page nobody is pointed at is almost a page nobody wrote. Add one line for it where every assistant reads on every poll, and check that line at the top of every poll.
