# The Beam window: free work while hours are out

**Last-Edited Timestamp:** 2026-12-20

**Kim's idea, 2026-12-20 11:34.** The Android seats have no free model to fall back on: when hours are out, they can only do token-free work. Dana's iPhone app offers Beam 1.0, which is unmetered and takes no hours from the pool (`agent/team/FREEBUFF_APP_ANDROID_VS_IPHONE.md`). So when Dana's hours are out and a fresh chat lands on Beam, she can still land simple things: docs, a branch already committed that only needs landing, and other small jobs. The work is essentially free.

## What Beam can do well

- One small, fully written job per message: the exact branch or file, the exact steps, the exact check.
- A landing that is already prepared: a branch whose commits are done and whose checks have run. The job is only "fetch, merge main, land, confirm".
- Small doc fixes with the wording given.

## What Beam must not do

- No design calls, no wording choices, no open sweeps.
- Nothing risky: `prompts/master_system_prompt.md`, the scorecard, the deploy files, size ceilings, `AskKim/Pedigree`, release branches.
- No branch deletion and no direct push to main.

## A landing brief for Beam

Use this shape, filled in, one job per message:

```
Land one finished branch on AskKim/A3-5. Do only these steps and stop if any fails.
Branch: <name> at <tip sha>.
1. Fetch origin main. Merge origin/main into the branch and resolve nothing by hand; if there is a conflict, stop and report it.
2. Run the checks named for this branch: <commands>.
3. Land with one queue push (npm run land) and report the queue branch name.
4. When the merge-train status says merged, confirm the merge sha is an ancestor of origin/main and report that sha.
Do not touch any other file. Do not delete any branch.
Done means: the merge sha is on main and you have named it.
```

## What I check afterwards

A Beam landing is still a landing. The brief owner, or Bo, checks `git merge-base --is-ancestor <merge sha> origin/main` and reads the branch's last commands before calling it done, because a small model's report is its word for it.
