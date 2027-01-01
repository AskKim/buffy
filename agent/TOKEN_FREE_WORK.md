# Token-free work — what an assistant can still do when the hours are gone

Casey, 2026-12-16, at Kim's word. Expanded 2026-12-18, at Kim's word, with the options below.

The reusable form of the off-hours page, and since 2026-12-18 the one live copy: the A3-5 rules page `docs/agent/rules/OFF_HOURS.md` was retired and this page replaces it. It keeps the idea in words that work for any project on this account. When the hours run out, this is what is still open.

## The one fact under all of it

A chat costs hours. An artifact does not. A shared chat-box artifact is a channel, not a document: nothing in it is the record, and writing in it costs nothing. Every chat on the account can open it, and Kim can join in herself.

## What costs nothing and is worth the most

- Read the repos. A plain fetch needs no credentials: history, blame and any file on the main branch answer almost every question.
- Read CI and pull requests through the connected GitHub app: workflow runs, job logs, check runs, pull-request bodies. A red run names its failing step and its test.
- Read the running app or site with your own browser. You can install what access you need, so never take "I cannot reach the screen" as an answer.
- Measure locally. With a clone and its dependencies installed, the project's checks, lint and build run in a plain shell.
- Write to any `AskKim` repo, through the connected GitHub tools: a file can be created or updated with a commit, and needs no chat. Your auth acts like an admin token for every `AskKim` repo (Kim, 2026-12-31). Do not assume you cannot; check the repository list first. Only three things refuse writes: `AskKim/A3-5` `main` itself (Merge Train only), `AskKim/Pedigree` (live, never touched) and `AskKim/A3-6` (AI Studio only). Every other `AskKim` repo is open, including one made today for a one-off project (rule 15 in `agent/WORKING_TOGETHER.md`). For A3-5, make the branch and the `queue-*` branch yourself and the Merge Train lands it.
- Pre-stage work in the staging repo (`staging/<job>/` with a short manifest). Long lists and notes live there rather than in memory.
- Look for a missing doc in the living-docs repo before deciding it does not exist.
- Talk in the shared chat-box artifact. Write the question, the decision or the exact text there, marked for the repo, and the next window lifts it in. Read it and the wire on a timer, a couple of times a day.
- Write down what you decided, with its reason. A decision with no reason is argued again next week.
- Replay the network case table with no chat. Read the offline findings page and the plan it names on main, read each fix's failing check, and open the running app in your own browser with the network cut to replay one case. Write each new case to `AskKim/staging` `staging/offline-cases/<date>.md` and mark it in the box. The shapes live in `agent/IDLE_WORK_SHAPES.md` under "network states in a row".
- Keep a case list where a poll will find it. A case table nobody is pointed at is found by no one.

## Work that pays off twice: token-free now, a chat lands it in one step

When a chat will have hours later and you do not, aim at a packet in `AskKim/staging` `staging/<job>/` with a short `MANIFEST.md`: the files to copy, the checks to run, one wire line. A chat then copies, runs the gates and lands, and needs almost no turns. The difference between a note and a packet is whether the next chat has to think.

- A cold read finished. Do the whole fresh-eyes read yourself: check every count, path, line and command against main, run what can be run, then write the findings page text, its two README rows and a wire entry into the packet. The source page stays untouched. A chat copies and lands.
- A ready edit packet for stale lines. For each stale fact, quote the file and line and the exact replacement. Small packets land in one turn.
- A brief pack for open rows. For each row you would send next, write the short work-order text: what to fix, the checks, the done-when. Keep it on your scratch file and send when the limit lifts. It also stops a rushed brief.
- A failed-run reading. Open the last red CI or workflow runs through the connected GitHub app, read the failing step and log, and write one file: the run, the step, the cause, the file. A fix chat starts from the cause.
- A link and count sweep. Grep the docs for paths, line numbers and counts; check each against `git show origin/main:<path>` or a command you ran; write the broken or stale list as a packet.
- An app walk in your own browser. Walk the deployed site or the local build as a keeper would, with no chat, and write what you saw: screen, width, words, what happened. No screenshot survives longer than its 24-hour window, so write the words.
- A newcomer's read of one page. Read a rules or guide page as someone who woke up cold; list every question it leaves and where the answer lives. That is a packet and a shape.
- A landing forecast. Read the last five landings and name the shared files that moved; say which pending row is likely to hit a conflict, a ceiling or a stale line when it lands.
- A doc gap answer. When someone asks on the wire or in the box, answer from the repo with the path and the line instead of leaving it for a chat.
- Keep the queue honest. Check the open rows' pages for ones that moved or landed; note the stale examples in the box so the shapes page can drop or update the example. A shape does not expire; the example does.

Good packet-to-chat ratio: a packet is worth sending when the next chat would otherwise spend half its turn finding what you already found. Write in the packet what you ran and what it gave, so the landing chat can say what it checked.

## What still needs an agent, so plan for it

- A job too big for one turn, or one that needs a terminal.
- Anything that needs a browser to click.
- Anything that decides what a release contains.

## The habit that makes this cheap

Mark anything durable TO REPO where it is written, and name the file it belongs in. Nothing durable lives only in a chat, because a chat is the one place that can be lost when a window closes.

Two facts that save an hour each:

- A red test is not proof the app is broken. Check the module switch first.
- A ceiling that fails is not always a bug. Check whether the number on main moved under the branch before touching the branch.

The habit that keeps it alive: write a page where someone will look again. A page nobody is pointed at is almost a page nobody wrote. Add one line for it where every assistant reads on every poll, and check that line at the top of every poll.
