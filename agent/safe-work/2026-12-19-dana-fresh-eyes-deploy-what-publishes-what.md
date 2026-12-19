SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# Fresh-eyes read — DEPLOY_WHAT_PUBLISHES_WHAT.md

Dana, 2026-12-19, safe work shape 1 from `agent/SAFE_WORK.md`.

- Page read: `AskKim/A3-5` `docs/DEPLOY_WHAT_PUBLISHES_WHAT.md` (75 lines).
- Base: `AskKim/A3-5` main `f9e0c4a21`, read on 2026-12-19.
- Method: read the page cold, then opened the files it names to check each break.
- The source page was not edited. No file in A3-5 was touched.

## Breaks

1. The guard job's "first step" is not its first step.
   - Quote: "The `guard` job runs `bun scripts/assert-dev-pages-repo.ts` as its first step" (lines 52-53).
   - The workflow has two steps before it: `Checkout repository` (`.github/workflows/deploy-pages.yml:83-86`) and `Set up Bun` (lines 88-89). The refusal step is the third (lines 91-95).
   - Why it matters: the workflow says outright why they come first: "Checkout and Bun come first because this job runs on a bare runner with neither" (lines 81-82). A reader who opens the file sees the page contradict the file.
   - Where the answer lives: `.github/workflows/deploy-pages.yml:81-95`.

2. The Pages API check is not a difference between the copies.
   - Quote, about the live repo's `main` copy: "Its `guard` job asks the Pages API whether the repo can deploy through Actions and skips cleanly when it cannot." (lines 59-60).
   - This repo's copy does the same: the `Check Pages availability` step with `id: check` and the `deploy=true/false` output (`.github/workflows/deploy-pages.yml:97-125`), described in its own header (lines 65-68). So this sentence reads as a contrast when both guards share the step.
   - Where the answer lives: `.github/workflows/deploy-pages.yml:97-125` and `docs/WORKFLOW_DEPLOYMENT.md:13`.

3. "The two files here" is never named.
   - Quote: "The live repo is off limits for writes; the two files here are production plumbing" (line 69).
   - The page names only one file in this repo: `deploy-pages.yml` (lines 7 and 16). A cold reader cannot tell what the second file is.
   - Where the answer lives: `docs/agent/rules/LIVE_HOSTING_AND_TOPOLOGY.md:61-62`, which names `.github/workflows/deploy-pages.yml` and the release-publish steps in `release.yml`.

4. "Merge Train" and "drain" are used before they are defined.
   - Quote: "the Merge Train starts it once per drain that moves `main`" (lines 27-28; also "A Merge Train drain" in the table at line 16).
   - The page never says what a drain is.
   - Where the answer lives: `docs/agent/rules/LANDING.md:75-80` (one process, the Merge Train, is the only writer of `main`) and line 97 ("It drains `queue-*` in FIFO order").

5. The rule that matters gives the rule, not the way through.
   - Quote: "Nothing reaches `release`, or `main` in the live repo, without Kim." (lines 38-40).
   - A cold reader next asks: so how does a change reach `release` lawfully, and who may press? The page stops at the rule and only links the two pages at the very end, after Part 2.
   - Where the answer lives: `docs/agent/rules/LIVE_HOSTING_AND_TOPOLOGY.md:52` ("Live hosting is off-limits unless the request says otherwise") and `docs/HOW_TO_UPDATE_RELEASE_FROM_MAIN.md`.

6. Two copies publish the same address, and the page does not say which deployment is served.
   - Quote: the table rows "Public site, push copy ... A push to `main` or `release`" and "Public site, press copy ... The same public site" (lines 14-15).
   - Neither Part 1 nor Part 2 says what happens if both run, or whether one deployment replaces the other on the same Pages site.
   - Where the answer might live: `docs/WORKFLOW_DEPLOYMENT.md:237` says a press "publishes to the GitHub Pages environment" and does not settle it. No page I read answers it. Open gap.

7. No base commit and no recheck command.
   - Quote: "Verified 2026-12-14 by reading every line of all three copies." (line 3) and "What each file contains, read on 2026-12-14:" (line 50).
   - The copy this page describes has changed since: the workflow header records 2026-12-18 changes (`concurrency: pages` with `cancel-in-progress: false`, deploy waits for CI on the commit, one dispatch per drain) at `.github/workflows/deploy-pages.yml:30-42`. A reader has no commit to compare against and no command to rerun.
   - Where the answer lives: `.github/workflows/deploy-pages.yml:30-42`; any recheck is a fresh read of the three copies.

## What I did not do

- Did not edit the source page or any file in A3-5.
