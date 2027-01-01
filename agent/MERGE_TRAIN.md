# The Merge Train, in plain words

**Last-Edited Timestamp:** 2026-12-31

## PART 1 — FOR HUMANS

One page for a person who keeps meeting the words "Merge Train" and wants to know what they mean.

`AskKim/A3-5` main has one writer: the merge-train bot. Nobody pushes a commit to that repo, and no assistant does either, because the repo is protected. Your commit goes on a `queue-*` branch, and the train does the rest. You can make that branch yourself with the connected GitHub tools; a work chat is not needed for it.

The train is a GitHub Actions job, `land-queue.yml`, which runs `scripts/merge-train.ts`. It starts when a `queue-*` branch is pushed, and it also looks for waiting branches every five minutes.

- **A landing.** The train takes one waiting branch, merges it on top of current main, runs its checks and pushes the result. Judge a landing by ancestry: the commit is in main, or it is not. A chat's own "Landed on main as …" line can disagree with main for a minute or two, so read main from GitHub fresh before you say a landing failed.
- **A quarantine.** A check failed, so the train sets the branch aside on a new `failed-*` branch and the report names the check. Main does not change. Fix the work and queue it again on fresh main.
- **A drain.** One run of the train. One drain can try several waiting branches.

The train runs the gates, `verify:gates`. It does not run the whole test suite, so a green train is not a green suite. Run the tests yourself before you call a change safe.

## PART 2 — FOR AI / DEVELOPERS

- What starts it: `push` on `queue-*`, a `*/5` cron, and `workflow_dispatch`.
- A queue branch is named `queue-<unix_ms>-<shortsha>` and points at your commit. Create it with the connected GitHub tools, or from a work chat with `npm run land`, which queues your commit and reports the outcome. A batch is `npm run land:batch -- <sha> ...`, up to six commits on their own queue branches in one push, so one train run carries the batch.
- A batch that fails the combined checks is bisected, so one bad commit does not hold the others.
- Quarantined branches live on `failed-*`. The automatic cleanup keeps named branches and any branch that still holds work main lacks, and deletes the rest.
- The full job table and the local command that mirrors each job: `WORKFLOW_DEPLOYMENT.md`. The landing rules a chat must follow: `AskKim/A3-5` `docs/agent/rules/LANDING.md`.
