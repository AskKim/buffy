SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# Retired plan tools in live pages — PLAN-TOOL-SWEEP-1

**Last-Edited Timestamp:** 2026-12-19
**For:** Dana (Buffy D)
**Ref:** `PLAN-TOOL-SWEEP-1`
**Repo read:** `AskKim/A3-5` main `e8a5b9dbd` (fetched 2026-12-20)
**Read-only:** no page in `AskKim/A3-5` was edited.

## Scope and method

Live pages read: repo-root Markdown pages, `AGENTS.md`, `docs/**.md`, `prompts/**.md`, and `docs/agent/**` including `docs/agent/rules/`. I skipped `docs/agent/archive/` (it is absent in this checkout), `node_modules`, generated files that a command rebuilds (`docs/agent/team/wire/INDEX.md`, the generated platform primers, `docs/agent/state/REMAINING_WORK.md` for the other chat, and the preflight manifest/launcher renders), and append-only history. I searched for the required names and for the old queue and output block: `plans:claim`, `plans:sync`, `plans:index`, `verify:plans`, `verify:plan-freshness`, `verify:remaining-work`, `adminPlanRunSummary`, `docs/plans/claims`, `plans-check.yml`, `docs/plans`, “claim file”, `claimed_by`, “plan queue”, `PLAN_LIFECYCLE`, plus `PLANS:`, `EXISTING INCOMPLETE`, `NO PENDING WORK`, `plans:list` and earlier spellings (`plans-sync`, `plan-claim`, `plan-activity`, `plans-list`, `verify-plan-freshness`).

**Result:** **195 actionable hits on 55 pages** — **145 current instructions to fix** and **50 wording calls for Bea**. The largest pages are the two rule pages that still describe the retired protocol (`WORK_ORDER_PROTOCOL.md`, `PLAN_LIFECYCLE.md`), then `docs/MISSION_GOALS.md` and the two backlog prompts.

Each hit is counted once under its primary retired thing; a line that names more than one tool shows the others in the retired-thing column. Historical notes are listed after the hits, not counted as defects.

## A. Hits by page

### `AGENTS.md` — 7 hits

- **Line 43** — “- **Plan File Deletion:** A finished `workorder-*`/`handoff-*`/`plan-*` file in `docs/plans/` is deleted in the run that finishes it, or at startup if already finished; keep one only when the owner says to.” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.
- **Line 111** — “- **Sign-off is the goal in the app:** a work order or plan is finished only after its goal is checked in the running app, never because its rows are ticked. When every row is done and the goal still does not hold, the order is not done: reopen it and fix it, or say in the report exactly what is left. The closing report names what was seen that proves the goal holds — the look is §5.3 above, and the file, its claim and the queue line are §1 with [`PLAN_LIFECYCLE.md`](docs/agent/rules/PLAN_LIFECYCLE.md).” — **Retired thing:** PLAN_LIFECYCLE — **Label:** current instruction, fix it.
- **Line 136** — “Renders, merge hooks and claim pairs — procedure and fold-in rules: [`docs/AGENT_RULES_GENERATED_FILES.md`](docs/AGENT_RULES_GENERATED_FILES.md).” — **Retired thing:** claim file / claimed_by — **Label:** current instruction, fix it.
- **Line 143** — “- **The opener is an ordered block** under `ALIGNED`, one line each, never merged: `PLANS: mine=<topic|none> claimed=<n> open=<n>` (`quiet=<n>` when a claim has gone stale), then `EXISTING INCOMPLETE: workorder-<topic>, plan-<topic>` only when other unfinished plan files remain in `docs/plans/`, then `STATUS: <state of the work now>`. A rule states the block and its order, never a count.” — **Retired thing:** PLANS / EXISTING INCOMPLETE block — **Label:** current instruction, fix it.
- **Line 146** — “- **Omit the whole block** — `ALIGNED`, the clock line, `PLANS:`, `EXISTING INCOMPLETE:` and `STATUS:` alike — on import-only fast-boot (§0), read-only Q&A, inline completions, handoff-only requests and a background-wait yield turn, where the batched work and `Waiting on <task>.` stand in until the final reply.” — **Retired thing:** PLANS / EXISTING INCOMPLETE block — **Label:** current instruction, fix it.
- **Line 164** — “`Need from you:` names the next owner action at the bottom, and the `PLANS:` line reports plan state —” — **Retired thing:** PLANS / EXISTING INCOMPLETE block — **Label:** current instruction, fix it.
- **Line 167** — “needed", never "no next turn needed": while this chat's own claim has a row left open, the line” — **Retired thing:** claim file / claimed_by — **Label:** current instruction, fix it.

### `ARCHITECTURE.md` — 1 hits

- **Line 60** — “4. **Documentation, Invariants & Backlog (`docs/plans/`):**” — **Retired thing:** docs/plans — **Label:** wording call for Bea.

### `docs/AGENT_RULES_GENERATED_FILES.md` — 3 hits

- **Line 41-42** — “- **A plan claim is a pair, and it self-repairs.** A plan's `claimed_by:` with `docs/plans/claims/<plan>.json` merge as separate files, so one side can come from another chat.” — **Retired thing:** docs/plans/claims — **Label:** current instruction, fix it.
- **Line 43** — “`scripts/post-git-merge.sh` runs `plans:claim reconcile`, which rewrites the marker from the claim” — **Retired thing:** plans:claim — **Label:** current instruction, fix it.
- **Line 44** — “(the claim wins); `verify:plans` names the command on a disagreeing pair. The improvement id claims” — **Retired thing:** verify:plans — **Label:** current instruction, fix it.

### `docs/FULL_SWEEP_SKILL.md` — 1 hits

- **Line 103** — “git status and unpushed/uncommitted work; pending work-order or plan files; CI parity” — **Retired thing:** docs/plans — **Label:** wording call for Bea.

### `docs/MISSION_GOALS.md` — 13 hits

- **Line 18-19** — “- **"The saved handoff" is not resolvable.** `docs/plans/` holds a dozen `handoff-*.yaml` files and several are claimed. Name the file, in a command the agent actually runs if possible.” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.
- **Line 29** — “Complete docs/plans/<handoff-topic>.yaml. Its goal: line and status: list are the” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.
- **Line 32-36** — “STEP 0 — before claiming anything: git fetch origin main git rev-list --count HEAD..origin/main    # >0 → merge origin/main, run the gates git rev-list --count origin/main..HEAD    # >0 → land it first (AGENTS.md §8) Do not claim while either count is non-zero.” — **Retired thing:** claim file / claimed_by — **Label:** current instruction, fix it.
- **Line 39** — “1. npm run plans:claim -- claim --plan <handoff-topic> --mine <label>” — **Retired thing:** plans:claim — **Label:** current instruction, fix it.
- **Line 40** — “2. npm run plans:sync — before the first top-level block, and after each block” — **Retired thing:** plans:sync — **Label:** current instruction, fix it.
- **Line 57-58** — “build green on the landed tip; plan file and claim removed in the final commit (npm run plans:claim -- release --plan <handoff-topic> --mine <label> --reason” — **Retired thing:** plans:claim — **Label:** current instruction, fix it.
- **Line 66** — “| `<handoff-topic>` | The file stem in `docs/plans/`, e.g. `handoff-coverage-ratchet`. Never "the saved handoff". |” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.
- **Line 67** — “| `<label>` | `c` + six hex of the chat id, or a kebab slug (`AskKim/buffy` `plans/claims/README.md`). |” — **Retired thing:** claim file / claimed_by — **Label:** wording call for Bea.
- **Line 70** — “## Why the order is claim last” — **Retired thing:** claim file / claimed_by — **Label:** wording call for Bea.
- **Line 72** — “`npm run plans:claim` refreshes `origin/main` and **refuses** a claim taken on a tree main has moved” — **Retired thing:** plans:claim — **Label:** current instruction, fix it.
- **Line 73** — “past — a plan claimed from a stale branch describes code main already changed. It only **warns** about” — **Retired thing:** claim file / claimed_by — **Label:** current instruction, fix it.
- **Line 76** — “`npm run plans:sync` is the stricter of the two: unlanded commits and a stale base are both” — **Retired thing:** plans:sync — **Label:** current instruction, fix it.
- **Line 79-82** — “`AGENTS.md` §8 is stricter still: never claim or start a handoff while this run's work is unlanded. A goal that claims first and syncs second therefore stops on its own second step whenever the tree carries someone else's unlanded commits. Step 0 exists to clear that before the claim, and landing is not a handoff step, so doing it before the first `plans:sync` is allowed.” — **Retired thing:** plans:sync — **Label:** current instruction, fix it.

### `docs/README.md` — 6 hits

- **Line 92** — “| [`PLAN_LIFECYCLE.md`](./agent/rules/PLAN_LIFECYCLE.md) | Plan-claim lifetimes, parent/child claims, labels and reconcile. |” — **Retired thing:** PLAN_LIFECYCLE — **Label:** current instruction, fix it.
- **Line 93** — “| [`WORK_ORDER_PROTOCOL.md`](./agent/rules/WORK_ORDER_PROTOCOL.md) | The startup `PLANS:` check, handoff YAML schema, decision-ledger milestone, resume and clear rules. |” — **Retired thing:** PLANS / EXISTING INCOMPLETE block — **Label:** current instruction, fix it.
- **Line 148** — “- [`REMAINING_WORK.md`](./agent/state/REMAINING_WORK.md) — the queue index: every open plan item grouped by claim state, with the next action, files, commands, acceptance and blocker for each, the ledger corrections, and the owner-only decisions.” — **Retired thing:** plan queue / REMAINING_WORK — **Label:** wording call for Bea.
- **Line 180** — “- [`PLAN_LIFECYCLE.md`](./agent/rules/PLAN_LIFECYCLE.md) — Plan-claim lifetimes, parent/child claims, labels and reconcile.” — **Retired thing:** PLAN_LIFECYCLE — **Label:** current instruction, fix it.
- **Line 190** — “- [`WORK_ORDER_PROTOCOL.md`](./agent/rules/WORK_ORDER_PROTOCOL.md) — The startup `PLANS:` check, handoff YAML schema, decision-ledger milestone, resume and clear rules.” — **Retired thing:** PLANS / EXISTING INCOMPLETE block — **Label:** current instruction, fix it.
- **Line 211** — “- [`agent/platforms/gemini.md`](./agent/platforms/gemini.md) — Gemini / AI Studio / Antigravity delta: startup check, plan claims, auto-handoff schema, resume and cleanup.” — **Retired thing:** claim file / claimed_by — **Label:** wording call for Bea.

### `docs/THREAT_MODEL.md` — 1 hits

- **Line 5** — “> **This is a durable baseline, not a plan.** It is *not* a `docs/plans/handoff-*.yaml` file and the” — **Retired thing:** docs/plans — **Label:** wording call for Bea.

### `docs/agent/MEMORY_JOGGER.md` — 4 hits

- **Line 12** — “Read this first on every poll, then `AskKim/buffy` `agent/START_AS_A_NEW_ASSISTANT.md` once, which is the long version of all of it. A free chat takes a shape from `AskKim/buffy` `agent/IDLE_WORK_SHAPES.md` and an open row from the queue page before it waits for a work order.” — **Retired thing:** plan queue / REMAINING_WORK — **Label:** current instruction, fix it.
- **Line 35** — “- The order of priority (Kim, 2026-12-18): red servers and anything blocking the whole team; then rescuing a teammate, including one gone quiet outside normal time ranges; then your own task-list work; then ordinary work orders. Most work orders are not true priority unless Kim names a sprint or says your own work is urgent; ask Kim when unsure. `AskKim/buffy` `agent/work-chat-guidance.md`” — **Retired thing:** plan-file / work-order wording — **Label:** wording call for Bea.
- **Line 39** — “- Where the running state lives: `docs/agent/state/`, and `docs/agent/state/REMAINING_WORK.md` is the queue index.” — **Retired thing:** plan queue / REMAINING_WORK — **Label:** current instruction, fix it.
- **Line 43** — “- A free chat does not wait for a written work order. It takes a job shape from `AskKim/buffy` `agent/IDLE_WORK_SHAPES.md` and a matching open row from `docs/agent/state/REMAINING_WORK.md` (or an open job on `AskKim/buffy` `agent/IDLE_WORK_SHAPES.md`), says which shape and row it took in its reply, and starts. Leave a slot idle only when no shape fits any open row, and then say how many open rows you checked and why none fits.” — **Retired thing:** plan queue / REMAINING_WORK — **Label:** current instruction, fix it.

### `docs/agent/README.md` — 3 hits

- **Line 88** — “| [`PLAN_LIFECYCLE.md`](./rules/PLAN_LIFECYCLE.md) | Plan-claim lifetimes, parent/child claims, labels and reconcile. |” — **Retired thing:** PLAN_LIFECYCLE — **Label:** current instruction, fix it.
- **Line 99** — “| [`WORK_ORDER_PROTOCOL.md`](./rules/WORK_ORDER_PROTOCOL.md) | The startup `PLANS:` check, handoff YAML schema, decision-ledger milestone, resume and clear rules. |” — **Retired thing:** PLANS / EXISTING INCOMPLETE block — **Label:** current instruction, fix it.
- **Line 128** — “| [`platforms/gemini.md`](./platforms/gemini.md) | Gemini / AI Studio / Antigravity delta: the work-order-protocol pointer, live-hosting pointer, yield-turn and closing-line notes. |” — **Retired thing:** plan-file / work-order wording — **Label:** wording call for Bea.

### `docs/agent/platforms/copilot.md` — 1 hits

- **Line 14** — “- **Inline Completions Are Exempt:** on an inline-completion or review surface that cannot emit a chat reply, skip the `ALIGNED` / `PLANS:` / `STATUS:` / `Need from you:` protocol rather than faking it — [`AGENTS.md` §7](../../../AGENTS.md#7-chat-title-status-line-required) omits it there too.” — **Retired thing:** PLANS / EXISTING INCOMPLETE block — **Label:** current instruction, fix it.

### `docs/agent/platforms/freebuff.md` — 1 hits

- **Line 74** — “- A refused push can leave `MERGE_HEAD` behind. `git commit --no-edit` concludes that merge — do not force, rebase or reset it away, and do not delete plan files under `docs/plans/` that the hook touched: they belong to another chat.” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.

### `docs/agent/platforms/gemini.md` — 2 hits

- **Line 12** — “Read [`docs/agent/rules/WORK_ORDER_PROTOCOL.md`](../rules/WORK_ORDER_PROTOCOL.md) before any plan, work order, resume or clear request, and at the startup of a coding or work-order task — skip it, and `docs/agent/rules/AGENT_READING_MAP.md`, on a pure read-only Q&A round (it holds the `PLANS:` line, claim, sync and landing-window rules, the work-order YAML schema, and the decision-ledger milestone). Home repo, **development copy** and framework-split caveat: [`AGENTS.md` §1 *Canonical Repository Home*](../../../AGENTS.md#1-system-rules-directive--canonical-references).” — **Retired thing:** PLANS / EXISTING INCOMPLETE block — **Label:** current instruction, fix it.
- **Line 14** — “- **Status lines get their own line:** Put a blank line before each opener line (`ALIGNED`, `PLANS:`, `EXISTING INCOMPLETE:`, `STATUS:`) and before each of `Verified:`, `Landed:`, and `Need from you:`, so each renders on its own line instead of wrapping into one paragraph.” — **Retired thing:** PLANS / EXISTING INCOMPLETE block — **Label:** current instruction, fix it.

### `docs/agent/rules/AGENT_READING_MAP.md` — 3 hits

- **Line 26** — “- any other brief → the full owner block (`ALIGNED`, `PLANS:`, `EXISTING INCOMPLETE:`, `STATUS:`, `NOW:`, `Need from you:`).” — **Retired thing:** PLANS / EXISTING INCOMPLETE block — **Label:** current instruction, fix it.
- **Line 97** — “| Plan claims, claim lifetimes, work-order files | [`WORK_ORDER_PROTOCOL.md` § *Startup Check*](./WORK_ORDER_PROTOCOL.md#startup-check-incomplete-plan--work-notice), [`AGENTS.md` §8](../../../AGENTS.md#8-turn-end-handoff-line-required), [`PLAN_LIFECYCLE.md`](./PLAN_LIFECYCLE.md) |” — **Retired thing:** PLAN_LIFECYCLE — **Label:** current instruction, fix it.
- **Line 121** — “`docs/AGENT_RULES_GENERATED_FILES.md`, [`PLAN_LIFECYCLE.md`](./PLAN_LIFECYCLE.md) and” — **Retired thing:** PLAN_LIFECYCLE — **Label:** current instruction, fix it.

### `docs/agent/rules/AI_STUDIO_FAST_BOOT.md` — 1 hits

- **Line 29** — “- On active coding tasks (non-import turns), follow `prompts/master_system_prompt.md` §0, `AGENTS.md` §7, `GEMINI.md` (blank lines) and `docs/agent/rules/WORK_ORDER_PROTOCOL.md`: emit the status block right after `ALIGNED` in §7 order — copy the `PLANS` line from `npm run verify:plans -- --mine <label>` as `PLANS mine=<topic|none> claimed=<n> [quiet=<n>] open=<n>` (no colon; `quiet` between `claimed` and `open`; the command prints `PASS — no open plan files.` when none are open), or `NO PENDING WORK` when `docs/plans/` holds no `workorder-*`/`handoff-*`/`plan-*` file at all; add `EXISTING INCOMPLETE: workorder-<topic>, plan-<topic>` only when other unfinished plan files remain, then the [§7](../../../AGENTS.md#7-chat-title-status-line-required) `STATUS:` line (the `NOW:` clock line closes the reply, `AGENTS.md` §7).” — **Retired thing:** verify:plans — **Label:** current instruction, fix it.

### `docs/agent/rules/ARCHITECTURE_PASS.md` — 4 hits

- **Line 78** — “- Plan file, claim and row schema: [`WORK_ORDER_PROTOCOL.md`](./WORK_ORDER_PROTOCOL.md), [`PLAN_LIFECYCLE.md`](./PLAN_LIFECYCLE.md).” — **Retired thing:** PLAN_LIFECYCLE — **Label:** current instruction, fix it.
- **Line 117** — “One block per finding, in the plan file that fixes it — one row per finding, schema in” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.
- **Line 146** — “2. Delete every plan file the round finished and release its claim ([`PLAN_LIFECYCLE.md`](./PLAN_LIFECYCLE.md)).” — **Retired thing:** PLAN_LIFECYCLE — **Label:** current instruction, fix it.
- **Line 153** — “already decide pass or fail; a pass decides what to fix next, and the plan files are its only record.” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.

### `docs/agent/rules/ASSISTANT_ROUND.md` — 2 hits

- **Line 42** — “The owner-facing block is `ALIGNED`, `PLANS:`, `EXISTING INCOMPLETE:`, `STATUS:`, the `NOW:` clock line and `Need from you:`.” — **Retired thing:** PLANS / EXISTING INCOMPLETE block — **Label:** current instruction, fix it.
- **Line 60** — “- The usual case has one exception: a round that codes nothing and saves nothing is a Q&A round. The chat answers directly and drops the whole status block (`ALIGNED`, the `NOW:` clock line, `PLANS:`, `EXISTING INCOMPLETE:` and `STATUS:`), as `AGENTS.md` §7 and `docs/agent/rules/WORK_ORDER_PROTOCOL.md` say.” — **Retired thing:** PLANS / EXISTING INCOMPLETE block — **Label:** current instruction, fix it.

### `docs/agent/rules/COVERAGE.md` — 1 hits

- **Line 129** — “| `run-gates`, `audit-layers`, `pre-merge-check`, `merge-train`, `land`, `merge-hook-guard`, `plans-sync`, `plan-claim`, `plan-activity`, `plans-list`, `print-owner-queue` | Each reads git state and the work order, or writes the work order; a test would have to build a repository and a claim. |” — **Retired thing:** other retired plan scripts — **Label:** current instruction, fix it.

### `docs/agent/rules/DOC_CLAIMS.md` — 2 hits

- **Line 42** — “| `docs/**/*.md`, minus `docs/plans/`, `docs/archive/` and all of `docs/specs/` (the `V4_CONCEPT_*` proposals and the product specs) | The pages readers act on. A plan describes work not done, an archive is superseded, and a spec page states a proposal or a product plan, not a current promise. |” — **Retired thing:** docs/plans — **Label:** wording call for Bea.
- **Line 65** — “- `docs/plans/` targets are skipped: a plan is deleted in the run that finishes it, so citing one is” — **Retired thing:** docs/plans — **Label:** wording call for Bea.

### `docs/agent/rules/ENGINE_DIGEST.md` — 1 hits

- **Line 14** — “- Reply: ALIGNED; PLANS: mine=… claimed=<n> open=<n>; EXISTING INCOMPLETE: …; STATUS: <≤45>; Verified:/Landed:; NOW:; Need from you: …” — **Retired thing:** PLANS / EXISTING INCOMPLETE block — **Label:** current instruction, fix it.

### `docs/agent/rules/LANDING.md` — 6 hits

- **Line 21** — “Batch small edits into one landing per finished slice, run `plans:sync`, `gen-preflight`, and `verify:landing-tree` before queuing, and pass `--no-wait` when you do not need to sit polling.” — **Retired thing:** plans:sync — **Label:** current instruction, fix it.
- **Line 132** — “- **Pre-flight before queuing:** run `npm run plans:sync`, `node prompts/preflight/uni/scripts/gen-preflight.mjs`, and `npm run verify:landing-tree` before pushing to `queue-*` so branches do not bounce to `failed-*`.” — **Retired thing:** plans:sync — **Label:** current instruction, fix it.
- **Line 147** — “keep true. `plans:sync` likewise runs the gate chain only when `--check-main` asks for it.” — **Retired thing:** plans:sync — **Label:** wording call for Bea.
- **Line 307** — “`ignorePathPrefixes` keeps the plan files under `docs/plans/` out of” — **Retired thing:** docs/plans — **Label:** wording call for Bea.
- **Line 369** — “`docs/plans/` names merge integrity, a stale path or one of the five landings, and every finding” — **Retired thing:** docs/plans — **Label:** wording call for Bea.
- **Line 375** — “`npm run verify:plans` and `npm run plans:claim -- list`; run them at the tip, because the counts” — **Retired thing:** verify:plans — **Label:** current instruction, fix it.

### `docs/agent/rules/LIVE_HOSTING_AND_TOPOLOGY.md` — 1 hits

- **Line 111** — “even when a plan row or handoff describes the tag as the next step. An agent's last step is the” — **Retired thing:** plan-file / work-order wording — **Label:** wording call for Bea.

### `docs/agent/rules/MEASURING.md` — 3 hits

- **Line 33** — “5. Never type a number into a plan or a wire entry. Quote the command and let the reader run it.” — **Retired thing:** plan-file / work-order wording — **Label:** wording call for Bea.
- **Line 68** — “pays. It is the one to quote in a size report, a plan row or a wire entry about what ships.” — **Retired thing:** plan-file / work-order wording — **Label:** wording call for Bea.
- **Line 173** — “A number whose command does not exist yet is not a row — it is a plan step.” — **Retired thing:** plan-file / work-order wording — **Label:** wording call for Bea.

### `docs/agent/rules/OFFLINE_DEEP_LINKS.md` — 1 hits

- **Line 60** — “When a route fails, the failure is the finding: write it as a row in a plan file with the path, the” — **Retired thing:** plan-file / work-order wording — **Label:** wording call for Bea.

### `docs/agent/rules/OLD_DEVICE_AND_BROWSER_FLOOR.md` — 2 hits

- **Line 187** — “consequences for anyone writing a work order here: a memory regression hits the floor first and” — **Retired thing:** plan-file / work-order wording — **Label:** wording call for Bea.
- **Line 208** — “Shape, so a work order can be written from it:” — **Retired thing:** plan-file / work-order wording — **Label:** wording call for Bea.

### `docs/agent/rules/PLAN_LIFECYCLE.md` — 20 hits

- **Line 4** — “# Plan claims, claim lifetimes and reconcile” — **Retired thing:** PLAN_LIFECYCLE — **Label:** current instruction, fix it.
- **Line 8-10** — “Several chats can work on this project at once. This page explains how a chat reserves a plan, how long that reservation lasts, what happens when a chat goes quiet, and how the reservation is released and the plan deleted once the work is finished.” — **Retired thing:** PLAN_LIFECYCLE — **Label:** current instruction, fix it.
- **Line 15-17** — “request small; the rules are unchanged. What an agent must do every turn — emit the `PLANS:` line, claim before starting, touch on later runs, release when finishing, sync at block boundaries, land the block — stays in [`WORK_ORDER_PROTOCOL.md` § *Startup Check*](./WORK_ORDER_PROTOCOL.md#startup-check-incomplete-plan--work-notice) and the claim” — **Retired thing:** plans:claim — **Label:** current instruction, fix it.
- **Line 20-22** — “**The commands themselves:** `npm run plans:claim -- claim|touch|release|reconcile --plan workorder-<topic> --mine <label>`, plus `npm run plans:claim -- list` (a legacy `handoff-<topic>` or `plan-<topic>` file takes its own name).” — **Retired thing:** plans:claim — **Label:** current instruction, fix it.
- **Line 25-29** — “ A claim carries a heartbeat. A claim whose heartbeat is older than 8 hours is scored **free** by the gate, so `claim` adopts it: it names the claim it replaced and starts a new `claimedAt`. A live claim is refused with the holder and its age. A live claim within two hours of going quiet is reported on an `EXPIRING …` line — touch it rather than lose it mid-run.” — **Retired thing:** claim file / claimed_by — **Label:** current instruction, fix it.
- **Line 31-33** — “That is why the `PLANS:` line separates the counts: `claimed=` means somebody is on it *now*, `open=` counts every plan with a step left whether claimed or not, and `quiet=<n>` counts expired claims that are no longer protecting anything. A marker left behind by a chat that stopped answering must never hide” — **Retired thing:** PLANS / EXISTING INCOMPLETE block — **Label:** current instruction, fix it.
- **Line 35-37** — “ ## Parent and child claims ” — **Retired thing:** claim file / claimed_by — **Label:** current instruction, fix it.
- **Line 42-44** — “same label. - `touch` the child on later runs — that refreshes the parent too. - `release` the parent only through `--with-children`, which releases the pair.” — **Retired thing:** plans:claim — **Label:** current instruction, fix it.
- **Line 45-47** — “- `verify:plans` fails a child whose parent is unclaimed, claimed by another label, finished or in a parent cycle, so the parent cannot drop back to free while its child is open. - A parent whose heartbeat went quiet is reported on a `QUIET-PARENT …` line, never failed: a quiet” — **Retired thing:** verify:plans — **Label:** current instruction, fix it.
- **Line 48-50** — “claim is already scored free, and failing on an abandoned pair once blocked a landing that had nothing to do with it. `reconcile` copies a live child's heartbeat onto its quiet parent, and both quiet means nobody is on the pair, so it stays reported as free.” — **Retired thing:** verify:plans — **Label:** current instruction, fix it.
- **Line 53-56** — “ A chat claims as `c` plus the first six hex characters of its chat id (`c76027a`) — the same six hex as its `freebuff/<chat id>` branch, so a chat claim maps to exactly one branch. `plans:claim` accepts the label, the six hex or the 32-hex id (the older spelling) and normalises them all to that form; a” — **Retired thing:** plans:claim — **Label:** current instruction, fix it.
- **Line 58-61** — “a `c<hex6>` that is not the branch it is running on; on any other branch it skips that check and records the current branch name, so `release` then rejects the claim (script gap).  A project-level holder — something that is not a chat — may claim under a plain kebab slug” — **Retired thing:** plans:claim — **Label:** current instruction, fix it.
- **Line 63-66** — “so the gate can tell the two apart. Without that flag a new claim cannot use a slug.  The label is 2–24 chars of `a-z`, `0-9`, `-`, and must start with a letter or digit. One label per file; unrelated files may share one.” — **Retired thing:** verify:plans — **Label:** current instruction, fix it.
- **Line 67-71** — “ Claims written before this rule keep their slug until `release` and are recorded as `kind: legacy` on renewal: `verify:plans` reports them as `LEGACY-LABEL` instead of failing, so no chat is stranded mid-run, and no new chat claim can be created that is not traceable to a branch (a project-level holder is the exception, as above). Any label, slug included,” — **Retired thing:** verify:plans — **Label:** current instruction, fix it.
- **Line 75-80** — “## What `verify:plans` owns  It fails on a malformed label, on a chat label that disagrees with its claim's branch, on a `claimed_by:` with no claim file, on a claim and marker naming different chats, on a claim whose plan is finished or gone, on a claim left on a file with no open steps, and on a secondary claim whose parent is unclaimed, held by another label or finished. It reports a quiet parent instead of failing it.” — **Retired thing:** verify:plans — **Label:** current instruction, fix it.
- **Line 82-86** — “The marker and its claim are two files, so a merge can leave them naming different chats. `npm run plans:claim -- reconcile` rewrites the marker from the claim's heartbeat (the claim wins), copies a live child's heartbeat onto a quiet parent, and `scripts/post-git-merge.sh` runs it after every merge. A claim is a heartbeat, not a transcript: it shows the claim is current, never what another chat is doing.” — **Retired thing:** plans:claim — **Label:** current instruction, fix it.
- **Line 88-95** — “## The decision ledger has no claim pair  The improvement id claims that shared this two-file hazard are gone with the registry: the decision ledger lives in the single file `docs/decisions/decisions.json`, with the four ADR markdown files beside it, and `npm run verify:decisions` reads the ledger directly, so there is no id to reserve before writing and no claim/marker pair for a merge to split.  ## Claiming, touching and releasing” — **Retired thing:** claim file / claimed_by — **Label:** current instruction, fix it.
- **Line 97-99** — “A claim's life is three commands, in this order: `claim`, then `touch`, then `release`.  - `claim` once, before the first edit. It writes the marker and the claim file, and it refuses a tree” — **Retired thing:** plans:claim — **Label:** current instruction, fix it.
- **Line 101-105** — “- `touch` on every run after that, before a long run, and before you stop or hand the plan on. Without it the heartbeat passes 8 hours, the claim scores **free**, and another chat reads the plan as abandoned. - `release` when the plan is finished and its file deleted, and also when a limit stops you mid-job — tokens, time, a five-minute shell, a landing you must wait for. A claim held on work you are no” — **Retired thing:** claim file / claimed_by — **Label:** current instruction, fix it.
- **Line 107-110** — “ What each verb writes and refuses is the claim bullet in `AGENTS.md` §8. What this page adds: `release` is run by the chat that finishes, abandons or hands off the plan, and a finished plan file is deleted in that same run (`Cleared: <file>`).” — **Retired thing:** PLAN_LIFECYCLE — **Label:** current instruction, fix it.

### `docs/agent/rules/PLATFORM_RULES_FINDINGS.md` — 6 hits

- **Line 36** — “(`claim`, `injection`); the three delta primers carry only their platform delta, and the” — **Retired thing:** claim file / claimed_by — **Label:** wording call for Bea.
- **Line 93** — “(`§2` or `§3`) and carries the hard-stop bullet, not the pinned `claim` and `injection` bullets. A” — **Retired thing:** claim file / claimed_by — **Label:** wording call for Bea.
- **Line 235** — “chats land to the same `main`, so registry ids and plan claims get consumed between reservation and” — **Retired thing:** claim file / claimed_by — **Label:** wording call for Bea.
- **Line 238** — “- **The failure mode this page exists for:** a session lost its `EXISTING INCOMPLETE:` line. The cause” — **Retired thing:** PLANS / EXISTING INCOMPLETE block — **Label:** wording call for Bea.
- **Line 240** — “unprotected", and a startup check missing `EXISTING INCOMPLETE` and `quiet=` — on a platform with no” — **Retired thing:** PLANS / EXISTING INCOMPLETE block — **Label:** wording call for Bea.
- **Line 263** — “| Exact opener? | `ALIGNED`, then `PLANS: mine=<topic\|none> claimed=<n> open=<n>` (`quiet=<n>` when a claim is stale), then `EXISTING INCOMPLETE: …` only when other unfinished plans remain, then `STATUS: …` ≤ 45 characters; `RECEIPTS:` follows `STATUS:` when triggered, `NOW:` closes the reply after `Verified:`/`Landed:` and just before `Need from you:` last. |” — **Retired thing:** PLANS / EXISTING INCOMPLETE block — **Label:** current instruction, fix it.

### `docs/agent/rules/READING_CYCLE.md` — 2 hits

- **Line 43** — “- `docs/agent/rules/PLAN_LIFECYCLE.md`” — **Retired thing:** PLAN_LIFECYCLE — **Label:** current instruction, fix it.
- **Line 122** — “- the work-order files in `docs/plans/`” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.

### `docs/agent/rules/START_HERE.md` — 5 hits

- **Line 16** — “tree is clean, how many plans are open and how many are claimed or quiet, how many owner rows still” — **Retired thing:** plan queue / REMAINING_WORK — **Label:** current instruction, fix it.
- **Line 23** — “Run it again whenever you come back after a merge, and before you claim a plan.” — **Retired thing:** claim file / claimed_by — **Label:** current instruction, fix it.
- **Line 44** — “| Plans open / claimed / quiet / free | `docs/plans/*.yaml`, `docs/plans/claims/*.json`, `src/domain/planClaims.ts` |” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.
- **Line 56** — “picking up work — queue, claim, the four commands, landing, and what needs the owner.” — **Retired thing:** plan queue / REMAINING_WORK — **Label:** current instruction, fix it.
- **Line 58** — “[`PLAN_LIFECYCLE.md`](./PLAN_LIFECYCLE.md) the claim lifetimes,” — **Retired thing:** PLAN_LIFECYCLE — **Label:** current instruction, fix it.

### `docs/agent/rules/SWEEP_RULED_OUT_AND_PHASES.md` — 4 hits

- **Line 61** — “lands a fix; delete a row only when the code it names has changed shape. A finished plan file is” — **Retired thing:** docs/plans — **Label:** wording call for Bea.
- **Line 113** — “| Plans | `npm run verify:plans` | PASS — 18 open plan files, 0 live claims, 1 quiet claim, each hold reconciled with its claim |” — **Retired thing:** verify:plans — **Label:** current instruction, fix it.
- **Line 714-715** — “- **Other chats' plans** — `docs/plans/*.yaml` holds the open work other chats own or have released: `npm run verify:plans` reads 18 plan files, 0 live claims and 1 quiet claim at this tip. The live queue,” — **Retired thing:** plan queue / REMAINING_WORK — **Label:** current instruction, fix it.
- **Line 860** — “| Pending work | `docs/plans/workorder-*.yaml`, legacy `handoff-*.yaml` and active plans (exclude `suggestions-backlog.md`) |” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.

### `docs/agent/rules/WORKER_UPDATE.md` — 1 hits

- **Line 56** — “A failing answer is a finding, not a reason to soften the table: write it as a plan row with the” — **Retired thing:** plan-file / work-order wording — **Label:** wording call for Bea.

### `docs/agent/rules/WORK_ORDER_PROTOCOL.md` — 24 hits

- **Line 10** — “The Plans Check's first run found four stale rows in the staging plan copies; they are being cleared in staging, and a red Plans Check means the staging plans drifted, never that A3-5 broke.” — **Retired thing:** plans-check.yml / Plans Check — **Label:** current instruction, fix it.
- **Line 18** — “- Check `docs/plans/` (excluding `suggestions-backlog.md`) for `workorder-*.yaml`, `handoff-*.yaml`, `plan-*.yaml`, `workorder.yaml`, or an active `*.md` plan with `[WIP]`/`[TODO]`. `verify:plans` scans `.yaml` plan files only, so check a `*.md` plan by hand outside its line, then emit the line copied from `npm run verify:plans -- --mine <label>`, stripping its `[verify:plans] ` prefix:” — **Retired thing:** verify:plans — **Label:** current instruction, fix it.
- **Line 19** — “`PLANS mine=<topic|none> claimed=<n> [quiet=<n>] open=<n>` — exact spacing and order as the command prints, with no colon after `PLANS`; no character limit, paths, extensions or goal text.” — **Retired thing:** PLANS / EXISTING INCOMPLETE block — **Label:** current instruction, fix it.
- **Line 20** — “- It answers two questions at once: which plan this chat is on (`mine`), and how many live claims exist now (`claimed`). `quiet=<n>` sits between `claimed=` and `open=` when a claim's heartbeat is older than 8 hours — that plan is free again, so `claimed=` counts every live claim now (this chat's own included) while `open=` counts every plan with a step left. Names are on demand only (`--verbose`): listing every open plan name on every turn costs more than they save.” — **Retired thing:** PLANS / EXISTING INCOMPLETE block — **Label:** current instruction, fix it.
- **Line 21** — “- Pass `--mine <label>` when this chat claims a plan; omit it when it claims nothing and `mine=none` is the honest answer. When `docs/plans/` holds no `workorder-*`/`handoff-*`/`plan-*` file at all, emit `NO PENDING WORK` instead.” — **Retired thing:** PLANS / EXISTING INCOMPLETE block — **Label:** current instruction, fix it.
- **Line 22** — “- A file with no open steps is finished work sitting in the tree: delete it in the same run (`Cleared: <file>`), because `verify:plans` fails on it.” — **Retired thing:** verify:plans — **Label:** current instruction, fix it.
- **Line 23** — “- **Claim before you start, touch on later runs, release when you finish:** the command, the `claimed_by` marker, the 8-hour heartbeat window and `--force` are the claim bullet in `AGENTS.md` §8. A refused claim means another chat claims it: take a different plan, never wait.” — **Retired thing:** claim file / claimed_by — **Label:** current instruction, fix it.
- **Line 26-28** — “`--parent workorder-<parent>`, `touch` the child on later runs, and release the pair only with `--with-children`; `verify:plans` fails a child whose parent is unclaimed, claimed by another label, or has no open steps, while a quiet parent under the same label with open steps is reported `QUIET-PARENT`, not failed. [`docs/agent/rules/PLAN_LIFECYCLE.md`](./PLAN_LIFECYCLE.md).” — **Retired thing:** verify:plans — **Label:** current instruction, fix it.
- **Line 29** — “- **Sync at each block boundary.** `npm run plans:sync` before a plan's first step and after each top-level block; what each check enforces and how a block ends: [`AGENTS.md` §8](../../../AGENTS.md#8-turn-end-handoff-line-required).” — **Retired thing:** plans:sync — **Label:** current instruction, fix it.
- **Line 30** — “- **Landing Authority, then the next claim.** Policy, guardrails and the `npm run land` recipe are [`AGENTS.md` §8](../../../AGENTS.md#8-turn-end-handoff-line-required); the train and its quarantine: [`LANDING.md`](LANDING.md). Before claiming a new plan, fetch `main` and confirm the previous run's work is in it (a merge commit counts); when it is not — an unpushed branch or a pending queue item — finish that landing first.” — **Retired thing:** plan queue / REMAINING_WORK — **Label:** current instruction, fix it.
- **Line 31** — “- Example, this chat's own plan still open: `PLANS mine=<topic> claimed=<n> [quiet=<n>] open=<n>` / … / `Landed: <sha> on main` / `Need from you: continue — next slice: <row>.`” — **Retired thing:** PLANS / EXISTING INCOMPLETE block — **Label:** current instruction, fix it.
- **Line 35** — “- **New files use `workorder-`:** save every new plan as `docs/plans/workorder-<topic>.yaml`. The existing `handoff-*.yaml` and `plan-*.yaml` files stay valid and are read, claimed and deleted the same way, so the last of them can be finished without a rename; never create a new `handoff-*` file. `verify:plans` fails any new `handoff-*` or `plan-*` file in A3-5's `docs/plans/` that is not one of the legacy names in `scripts/legacy-plan-files.json`, and fails a listed name whose file is gone — remove its line in the run that deletes the plan. The list is empty now that the plans live in `AskKim/staging`: staging plans are read-only copies, so the old names there do not fail, and a `claimed_by:` marker there is reported once with the removal command instead of failing the daily check. It also fails a `*.yml` file in `docs/plans/`: every plan tool reads `.yaml` only. The list and its `LEGACY_PLAN_FILE_LIMIT` may only shrink together, and the gate fails when they disagree, so no change can add its own name.” — **Retired thing:** verify:plans — **Label:** current instruction, fix it.
- **Line 37** — “- Save/update `docs/plans/workorder-<topic>.yaml` (kebab-case topic slug) internally using the compact YAML schema below, then immediately begin implementing the requested feature.” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.
- **Line 38** — “- **Same-topic collision:** If `docs/plans/workorder-<topic>.yaml` already exists, merge and preserve `[DONE]` items if it shares the same goal; if the goal is distinct, save as `workorder-<topic>-2.yaml` (incrementing as needed).” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.
- **Line 39** — “- **Progress notes, not stops:** Update `docs/plans/workorder-<topic>.yaml` after each step finishes (`[WIP]` -> `[DONE]`, plus `next_action` and `verified`) so a token cut-off loses no progress. That is a note edit, never a checkpoint that pauses the run.” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.
- **Line 42** — “- **Execution policy:** a milestone is not a stopping point, and nothing between milestones halts the run. Work the plan's top-level blocks in order: at the end of each top-level block, run `npm run plans:sync`, commit the block, run the gates it needs and land it on `main` (merge `origin/main` first if it moved) before starting the next block, as `AGENTS.md` §8 and `prompts/master_system_prompt.md` §1 require. Do not halt to run the full `npm run verify` after each milestone inside a block, and do not ask whether to continue or hand back a summary between milestones. Only an empty remaining list or an exhausted budget ends the run, and a budget stop is reported as budget with what landed and what remains. A green half of `npm run verify` is not the full pass: each half names the half it did not run. A plan's rows do not replace this rule; it lives here because the finished plan is deleted.” — **Retired thing:** plans:sync — **Label:** current instruction, fix it.
- **Line 44** — “- Delete `docs/plans/workorder-<topic>.yaml` (or a legacy `handoff-<topic>.yaml`/`plan-<topic>.yaml`) as soon as all tasks and verification checks pass: deletion is the default, the finished file is never left behind for a later report, and a finished file found at startup is deleted then. Keep one only when the owner explicitly says to.” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.
- **Line 45** — “- If any OTHER incomplete plan or work order exists in `docs/plans/` (excluding `suggestions-backlog.md`), put one `EXISTING INCOMPLETE: workorder-<topic>, plan-<topic>` line in the opener block under `ALIGNED`, after `PLANS:` and before `STATUS:`, with names only and comma-separated; never append it after the reply.” — **Retired thing:** PLANS / EXISTING INCOMPLETE block — **Label:** current instruction, fix it.
- **Line 49** — “- Save/update `docs/plans/workorder-<topic>.yaml` (kebab-case topic slug; apply the same-topic collision rule above) internally and NEVER print the YAML block to screen.” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.
- **Line 50** — “- Reply with `Saved: docs/plans/workorder-<topic>.yaml`; if any OTHER incomplete plan or work order exists in `docs/plans/` (excluding `suggestions-backlog.md`), include the single comma-separated `EXISTING INCOMPLETE:` line in the opener block under `ALIGNED`, after `PLANS:` and before `STATUS:` (never append it after the reply).” — **Retired thing:** PLANS / EXISTING INCOMPLETE block — **Label:** current instruction, fix it.
- **Line 51** — “- Use this schema as the baseline inside `docs/plans/workorder-<topic>.yaml` (there is no fixed row cap on `status`; live plans may add optional top-level fields such as `target_release:`, `claimed_by:` when claimed, `milestones:` or plan-specific blocks):” — **Retired thing:** claim file / claimed_by — **Label:** current instruction, fix it.
- **Line 92** — “**The gate prints the commands now (ledger row B2).** `npm run verify:plan-freshness` prints one” — **Retired thing:** verify:plan-freshness — **Label:** current instruction, fix it.
- **Line 109** — “- **Resume** ("resume work order", or the older "resume handoff", or "resume <filename>"): Read the matching `docs/plans/workorder-*.yaml` or legacy `handoff-*.yaml`/`plan-*.yaml` (or the sole existing plan if unspecified; if multiple exist and none is named, ask which topic to resume). Closing one plan is not a wrap-up: re-scan `docs/plans/workorder-*.yaml` and the legacy `handoff-*.yaml`/`plan-*.yaml` before claiming there is nothing pending, because another open file is still open work. To conserve tokens, read only the files named in `status:` / `next_action:` (skip `ARCHITECTURE.md`, `ROADMAP.md`, and `docs/archive/` unless needed). Run `git status -s` (when git is available) and inspect any `[WIP]` file to catch mid-file token cutoffs, then execute from the first `[WIP]` or `[TODO]` item, checkpoint the plan file after each step, and delete it once all tasks and verification checks pass.” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.
- **Line 110** — “- **Drop / Clear** ("drop work order <topic>" or "clear work orders"): Delete the specified `docs/plans/workorder-<topic>.yaml`, `handoff-<topic>.yaml` or `plan-<topic>.yaml` (or all `workorder-*`/`handoff-*`/`plan-*` files when clearing all), never deleting `docs/plans/suggestions-backlog.md`, and reply with `Cleared: <deleted files>`. The same single-file deletion happens automatically for any finished file found at startup.” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.

### `docs/agent/state/SITE_FIELD_GUIDE.md` — 5 hits

- **Line 49** — “| `scripts/` | Every gate, the prerenderer, site identity, the prompt-manifest builder, plan/claim tooling, the merge-train lander. `scripts/README.md` lists the gates. |” — **Retired thing:** other retired plan scripts — **Label:** current instruction, fix it.
- **Line 289** — “| `humanAttentionRegister.ts`, `suggestionsBacklog.ts`, `planClaims.ts`, `promptsCatalog.ts`, `developmentGuardrails.ts`, `releaseCopyAudit.ts` | Owner checklist, idea pad model, plan claims, prompt catalogue manifest, developer-console limits, copy rule that no page tells a reader to push a tag | Docs/local state |” — **Retired thing:** planClaims.ts — **Label:** current instruction, fix it.
- **Line 365** — “| `npm run plans:index` / `-- --write` | Renders and checks `docs/agent/state/REMAINING_WORK.md` against `docs/plans/`. |” — **Retired thing:** plans:index — **Label:** current instruction, fix it.
- **Line 366** — “| `npm run plans:sync`, `plans:claim`, `plans:list` | Merge `origin/main`, claim/touch/release a plan file. |” — **Retired thing:** plans:claim — **Label:** current instruction, fix it.
- **Line 485** — “7. `npm run plans:index` and `docs/agent/state/REMAINING_WORK.md` — what is actually in flight.” — **Retired thing:** plans:index — **Label:** current instruction, fix it.

### `docs/agent/team/HANDS_OFF.md` — 2 hits

- **Line 5** — “`docs/plans/`.” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.
- **Line 21** — “| `docs/plans/` | plan-files chat, 2026-12-13 | until the branch lands | Rewriting the open plan rows; a second editor would drop its steps. |” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.

### `docs/agent/team/wake/README.md` — 1 hits

- **Line 64** — “records, like plan files: `scripts/audit-docs.ts` skips them for the docs-page header and index” — **Retired thing:** plan-file / work-order wording — **Label:** wording call for Bea.

### `docs/app/admin/DOCS_MOVE_INVENTORY_2026-12-17.md` — 8 hits

- **Line 42** — “`docs/preflight-state.json` (release workflow and preflight), and `docs/plans/*.yaml`” — **Retired thing:** docs/plans — **Label:** wording call for Bea.
- **Line 43** — “(`verify:plans`, `verify-plan-freshness`, `remaining-work`). Product docs under `docs/specs/` and the” — **Retired thing:** verify:plans — **Label:** wording call for Bea.
- **Line 126** — “| `AskKim/Misc/staging/after-tag-tidy-2026-12-15/MANIFEST.md` | Manifest for the after-tag tidy work order. | Names destination `docs/plans/workorder-after-tag-tidy.yaml`; `resume-briefs-2026-12-16/RESUME.md` names the staged file; no A3-5 check reads the Misc copy. | UNCLEAR: staging stays in Misc; job already landed (`66e40cea5`) and the plan has changed since. |” — **Retired thing:** docs/plans — **Label:** wording call for Bea.
- **Line 127** — “| `AskKim/Misc/staging/after-tag-tidy-2026-12-15/workorder-after-tag-tidy.yaml` | Staged copy of the after-tag tidy work order. | `verify:plans` reads the dev copy `docs/plans/workorder-after-tag-tidy.yaml`, not this copy; the two differ. | UNCLEAR: stale staged copy, not read by any check. |” — **Retired thing:** verify:plans — **Label:** wording call for Bea.
- **Line 132** — “| `AskKim/Misc/staging/windows-workorder-rebuild-2026-12-15/MANIFEST.md` | Manifest for the Windows work-order rebuild bundle. | Names destinations `docs/plans/workorder-windows-installer.yaml` and `docs/agent/findings/WINDOWS_SHELL_FRESH_EYES_2026-12-15.md`; `LANDED.md` records landing `8d08b65bd`; no check reads the Misc copy. | UNCLEAR: staging stays in Misc; job already landed. |” — **Retired thing:** docs/plans — **Label:** wording call for Bea.
- **Line 133** — “| `AskKim/Misc/staging/windows-workorder-rebuild-2026-12-15/workorder-windows-installer.yaml` | Staged copy of the Windows installer work order. | Dev copy is read by `verify:plans` and `verify:human-register` and differs after later edits; no check reads this copy. | UNCLEAR: stale staged copy. |” — **Retired thing:** verify:plans — **Label:** wording call for Bea.
- **Line 185** — “`docs/agent/MEMORY_JOGGER.md` and `docs/agent/team/wake/*`; `verify:plans`, `verify-plan-freshness`” — **Retired thing:** verify:plans — **Label:** wording call for Bea.
- **Line 186** — “and `remaining-work` read `docs/plans/*.yaml`; `verify:contract-changelog` reads” — **Retired thing:** verify:remaining-work — **Label:** wording call for Bea.

### `docs/app/admin/V4_ENGINE_SHAPE_SURVEY.md` — 2 hits

- **Line 94** — “| `docs/plans/handoff-v4-engine-extraction.yaml` `verified:` (2026-12-08) | 71 framework modules: 37 engine, 22 features, 12 utils | 74: 40 engine, 22 features, 12 utils |” — **Retired thing:** docs/plans — **Label:** wording call for Bea.
- **Line 98** — “| `docs/plans/handoff-v4-barrel-and-import-cleanup.yaml` | 213 `../utils/` imports, 34 `vi.mock` sites | not re-measured |” — **Retired thing:** docs/plans — **Label:** wording call for Bea.

### `docs/app/admin/spaghetti-w6-coat-explorer-allele-options.md` — 3 hits

- **Line 10** — “**Plan:** `docs/plans/workorder-spaghetti-shape-residuals.yaml`, row **W6**.” — **Retired thing:** docs/plans — **Label:** wording call for Bea.
- **Line 47** — “| `docs/plans/workorder-spaghetti-shape-residuals.yaml` | W6 `[DONE]` with this evidence; `next_action` moved to W3. |” — **Retired thing:** docs/plans — **Label:** wording call for Bea.
- **Line 52** — “`audit:docs --check` 0 findings; `verify:wire` PASS; `verify:plan-freshness` PASS.” — **Retired thing:** verify:plan-freshness — **Label:** wording call for Bea.

### `docs/knowledge/04-domain-engines.md` — 1 hits

- **Line 118** — “messages) and `planClaims.ts` (claim files and holds), `humanAttentionRegister.ts` (the owner checklist rows behind the Admin page),” — **Retired thing:** planClaims.ts — **Label:** current instruction, fix it.

### `docs/knowledge/07-engineering-system.md` — 5 hits

- **Line 110** — “**Plans, claims and landing.** Work that spans runs is a `docs/plans/handoff-<topic>.yaml` with a” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.
- **Line 111** — “`status:` checklist, claimed with `npm run plans:claim -- claim --plan handoff-<topic> --mine <label>`” — **Retired thing:** plans:claim — **Label:** current instruction, fix it.
- **Line 112** — “(this writes the claim and refuses a stale tree). `touch` keeps the 8-hour heartbeat; `release` frees it;” — **Retired thing:** claim file / claimed_by — **Label:** current instruction, fix it.
- **Line 113** — “`npm run plans:sync` fails when `origin/main` moved or when commits are unlanded at a block boundary.” — **Retired thing:** plans:sync — **Label:** current instruction, fix it.
- **Line 114** — “A finished plan file is deleted in the run that finishes it. The owner's standing policy (2026-12-01)” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.

### `docs/knowledge/08-history-and-hard-lessons.md` — 1 hits

- **Line 51** — “| Plan protocol | Two agents could claim the same handoff, or leave a finished plan as a permanent notice. | `plans:claim` with a heartbeat, `verify:plans`, `verify:plan-freshness`, and delete-on-finish. |” — **Retired thing:** plans:claim — **Label:** wording call for Bea.

### `docs/plans/suggestions-backlog.md` — 2 hits

- **Line 5** — “> **Protection Flag (`DO_NOT_REMOVE_WITHOUT_CONFIRMATION`):** this file is permanent project documentation, not a temporary plan. Do **not** delete, move, rename or clear it. The "delete a finished file on wrap-up" rule for `docs/plans/` covers finished `handoff-*` / `plan-*` files only — never this one, and never this one for being empty: an empty list here is the correct resting state. Removing completed *items* from the list below (per the note that follows) is the only edit that ever empties anything.” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.
- **Line 10** — “> **Workflow gate (2026-11-28):** this file is the owner's own scratch pad. Entries are worked one at a time, and a new entry may only start when `docs/plans/` holds **no open plan and no open handoff** (`handoff-*.yaml` with `[WIP]`/`[TODO]` steps). Keeping it near-empty between releases is deliberate: it resists piling on new user-facing features before the current work is finished.” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.

### `docs/repo/README.md` — 1 hits

- **Line 40** — “| `docs/agent/state/REMAINING_WORK.md` | `scripts/remaining-work.ts` (`verify:remaining-work`) and `ENGINE_DIGEST.md` / `LANDING.md` / `READING_CYCLE.md` / `SWEEP_RULED_OUT_AND_PHASES.md` | The generated queue read by the check and named by the rules. |” — **Retired thing:** verify:remaining-work — **Label:** current instruction, fix it.

### `prompts/master_system_prompt.md` — 5 hits

- **Line 15** — “- **On Read Only (No Task Given):** answer and stop. No `ALIGNED`, no clock line, no `PLANS:` / `EXISTING INCOMPLETE:` / `STATUS:` and no `Verified:` / `Landed:` line — the rules stay binding; only the report apparatus is dropped. `Need from you:` is optional on these rounds.” — **Retired thing:** PLANS / EXISTING INCOMPLETE block — **Label:** current instruction, fix it.
- **Line 16** — “- **On Read With Task:** Output `ALIGNED` on line 1, emit the compact `GEMINI.md` status line (`PLANS: mine=<topic|none> claimed=<n> open=<n>`, plus `quiet=<n>` when a claim has gone stale, or `NO PENDING WORK`; `EXISTING INCOMPLETE: workorder-<topic>, plan-<topic>` only for other unfinished files) on line 2 (except on import-only fast-boot checks per `AGENTS.md` §0, which still carry the clock line at the close), then execute immediately with zero preamble. A task here is a coding round — one that reads, edits, builds or verifies code; a question, explanation or review round is read-only even when it names files.” — **Retired thing:** PLANS / EXISTING INCOMPLETE block — **Label:** current instruction, fix it.
- **Line 29** — “- **Zero Postmortems, One Close-Out Rule:** No completion summaries or change explanations unless requested. Closing is `AGENTS.md` §7–§8 verbatim — `STATUS: <≤45 chars>`, then `Need from you: …` naming only what genuinely blocks; a plan this chat still claims with a row left open is the next request to type (`continue`), not an offer — and a read-only Q&A round carries neither line. When the run produced commits it lands them itself on `main` (`AGENTS.md` §8 Landing Authority), so the last line reports the landing step — the merged SHA — instead of asking for it. Never end a run with `Complete: [Task Name]`: it reports a step as finished while its commits may still be unlanded.” — **Retired thing:** claim file / claimed_by — **Label:** current instruction, fix it.
- **Line 32** — “- **Plan Lifecycle (Delete on Wrap-Up):** Delete temporary active plan files in `docs/plans/` once all objectives and verification checks pass (never archive finished plans; keep `docs/plans/suggestions-backlog.md`). Deletion is the default: a finished `workorder-*`/`handoff-*`/`plan-*` file is deleted in the run that finishes it, and one found already finished at startup is deleted then rather than reported again. Keep a finished file only when the owner explicitly says to.” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.
- **Line 41** — “- **Modularity & Sync:** Keep strict three-layer boundaries across `engine/` (`@engine/*`, zero domain terms/DOM), `features/` (`@features/*`, zero sibling imports), `domain/` (`@domain/*`, pure TS livestock logic, zero DOM/window), `app/` (`@app/*`, composition root), `storage/`, `hooks/`, `components/`, and `utils/`. Preserve unit tests, run `npm run verify` (plus `npm run build`) after code/config edits — or `npm run verify:gates` alone for docs/plans/rules-only changes, noting `verify:coverage` skipped (docs-only) since post-merge CI runs the full suite on `main` — and keep docs synced with code.” — **Retired thing:** docs/plans — **Label:** wording call for Bea.

### `prompts/preflight/uni/run/agent-optimization-audit.md` — 5 hits

- **Line 40** — “- Onboarding maps and governance: `.github/structure.txt`, `README.md`, `docs/FULL_SWEEP_SKILL.md`, `prompts/master_system_prompt.md`, `prompts/preflight/uni/run/guardrails.md`, and the route pages under `docs/agent/` — `AGENT_READING_MAP.md`, `PLAN_LIFECYCLE.md`, `LIVE_HOSTING_AND_TOPOLOGY.md`, `README.md`. A route page is not a rule, but it is the cursor every new agent follows, so its paths and byte figures are audited as claims (rule 30).” — **Retired thing:** PLAN_LIFECYCLE — **Label:** current instruction, fix it.
- **Line 62** — “2. **Stale protocol.** Extract the startup and turn-end lines every file teaches and compare them to `GEMINI.md` plus `AGENTS.md` §7/§8. A file teaching a retired protocol (old `PENDING:`/`HELD:` where the canonical line is `PLANS:`) is `[HIGH]`, even when the rest of the file is current.” — **Retired thing:** PLANS / EXISTING INCOMPLETE block — **Label:** current instruction, fix it.
- **Line 63** — “3. **Invariant coverage (the matrix).** For each platform file, mark whether it carries each hard stop its platform can break: React-only lock, live-hosting lock, layer boundaries, no type escapes, the verify command, the logging destination, the `PLANS:`/`STATUS:` protocol, the turn-end line, the boot-entry lock. A file whose platform can edit source but omits a hard stop is `[HIGH]`; a file that omits only a reporting convention is `[WARN]`. Existence without coverage is the failure mode this rule exists to catch.” — **Retired thing:** PLANS / EXISTING INCOMPLETE block — **Label:** current instruction, fix it.
- **Line 81** — “21. **Concurrency safety (the point of a multi-agent tree).** For each platform file, check whether it teaches how two agents avoid the same work: `plans:claim -- claim|touch|release`, the 8-hour heartbeat and the `quiet=` count, the label format, `--parent` / `--with-children` for a split, and `npm run plans:sync` before and after each top-level block. A file whose platform can edit the tree but never learns the claim protocol is `[HIGH]`: the platform that reads only its own file will claim nothing, and every other platform's copy cannot warn it.” — **Retired thing:** plans:claim — **Label:** current instruction, fix it.
- **Line 126** — “- `## Coverage Matrix`: rows = **every** rule primer — the ten primers (`AGENTS.md` hand-written, nine generated), each scoped `.mdc` / `.instructions.md`, the Aider `read:` set, the digest and the gate itself — columns = `R` React lock, `L` live-hosting lock, `E` layer boundaries, `T` no type escapes, `V` verify command, `G` logging destination, `P` `PLANS:`/`STATUS:`, `N` turn-end line, `B` boot lock, `C` claim protocol (`plans:claim` claim/touch/release), `S` block-boundary sync + landing. `Y` or `.` per cell, with every `.` named in the findings. Publish the row count in `SCOPE`.” — **Retired thing:** plans:claim — **Label:** current instruction, fix it.

### `prompts/preflight/uni/run/guardrails.md` — 1 hits

- **Line 31** — “- Touch only the files the active step names. `docs/plans/` work orders belong to the owner; read them, never edit or delete them during preflight.” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.

### `prompts/preflight/uni/run/hardening-setup.md` — 1 hits

- **Line 66** — “- `docs/THREAT_MODEL.md` is **not** a plan file: it is durable, it is not under `docs/plans/`, and the finished-plan deletion rule does not apply to it. Say so in the file's header.” — **Retired thing:** docs/plans — **Label:** wording call for Bea.

### `prompts/preflight/uni/run/modularity-check.md` — 1 hits

- **Line 76** — “- If the repo uses a checkpointed plan/work-order convention for multi-file (`>= 3` files) fixes, create and update it as required, then proceed immediately.” — **Retired thing:** plan-file / work-order wording — **Label:** wording call for Bea.

### `prompts/preflight/uni/run/read/agent-optimization-audit-readme.md` — 1 hits

- **Line 24** — “- **Reads:** `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `FREEBUFF.md`, `.clinerules`, `.roorules`, `.roo/rules/project.md`, `.windsurfrules`, `.aider.conf.yml`, `.cursor/rules/*.mdc`, `docs/agent/rules/ENGINE_DIGEST.md`, `docs/agent/platforms/*.md`, `docs/decisions/decisions.json`, `.github/copilot-instructions.md`, `.github/instructions/*.instructions.md`, `.github/structure.txt`, `README.md`, `docs/FULL_SWEEP_SKILL.md`, `prompts/master_system_prompt.md`, `prompts/README.md`, `docs/agent/rules/AGENT_READING_MAP.md`, `docs/agent/rules/PLAN_LIFECYCLE.md`, `docs/agent/rules/LIVE_HOSTING_AND_TOPOLOGY.md`, `prompts/preflight/uni/run/guardrails.md`, `package.json`, `tsconfig.json`, `.nvmrc`, `.npmrc`, `metadata.json`, `.env.example`, `public/llms.txt`, `public/robots.txt`, `public/sitemap.xml`, `index.html`, and — as the instrument, not as a rule — `scripts/verify-agent-config.ts` and `scripts/agent-rules.ts`.” — **Retired thing:** PLAN_LIFECYCLE — **Label:** current instruction, fix it.

### `prompts/preflight/uni/run/read/hardening-setup-readme.md` — 1 hits

- **Line 30** — “- **Durability:** `docs/THREAT_MODEL.md` is **not** a plan file, is not under `docs/plans/`, and the finished-plan deletion rule does not apply to it.” — **Retired thing:** docs/plans — **Label:** wording call for Bea.

### `prompts/preflight/uni/run/regression-check.md` — 1 hits

- **Line 79** — “- `docs/plans/`, `docs/preflight-state.json` and a changelog line are not evidence. Only the build and its tests are.” — **Retired thing:** docs/plans — **Label:** wording call for Bea.

### `prompts/preflight/uni/run/release-check.md` — 1 hits

- **Line 22** — “- **Scope:** with git available, list `git diff --stat` against the merge base; with no git, list the changed files recorded in `docs/preflight-state.json` `touched_files[]`. Either way confirm every changed file belongs to this release; no scratch files, no `docs/plans/` edits made by the preflight run itself.” — **Retired thing:** docs/plans — **Label:** wording call for Bea.

### `prompts/preflight/uni/run/release-plan.md` — 1 hits

- **Line 27** — “- Run `npm run -s pre-merge:check` before each merge of `origin/main` (`-- --no-fetch` when the fetch already ran). Exit 1 means the merge will conflict and exit 2 means the fetch is stale; a merge done first and checked after is the failure this command exists to catch. `npm run -s plans:sync` at each top-level block boundary is the agent rule, not a substitute for this check.” — **Retired thing:** plans:sync — **Label:** current instruction, fix it.

### `prompts/preflight/uni/run/reusability-check.md` — 1 hits

- **Line 68** — “- If the repo uses a checkpointed plan/work-order convention for multi-file (`>= 3` files) changes, create and update it as required, then proceed immediately.” — **Retired thing:** plan-file / work-order wording — **Label:** wording call for Bea.

### `prompts/resume_backlog_plan_prompt.md` — 5 hits

- **Line 14** — “- The run ends only when **every** open work order and plan in `docs/plans/` is empty, or when the run's own budget is exhausted. **Scope:** that condition bounds *this* workflow's run once it has started — it is not a project-wide gate. An agent asked to repair, test, document or maintain existing code may work while work orders and plans are open; it only has to avoid clobbering their files. Closing one work-order file is not completion: re-scan `docs/plans/workorder-*.yaml` and the legacy `handoff-*.yaml` after every closure, because more than one topic can be open at once and a `[DONE]` file you just finished says nothing about the others. Budget is the only acceptable reason to stop with work left; when that happens, say plainly which milestones landed, which remain, and that budget — not a blocker — ended the run.” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.
- **Line 25** — “- Inspect `docs/plans/active-backlog-plan.md` (or any other active plan file in `docs/plans/` excluding `docs/plans/suggestions-backlog.md`) to determine current progress, completed steps, and the next pending task.” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.
- **Line 26** — “- **If no active plan file exists in `docs/plans/`:** Check for open work orders — any `workorder-*.yaml` or legacy `handoff-*.yaml` in `docs/plans/` whose `status:` block still contains `[WIP]` or `[TODO]`. List **every** open work-order file (`workorder-*` and legacy `handoff-*`) before picking one — reading a single file is how a second open work order gets reported as `NO PENDING WORK` while it still has work in it. If one exists, continue that work order's `next_action` rather than starting a new backlog item, checkpoint the work order as each step finishes, then re-scan the directory and continue the next open one. Only when no `workorder-*.yaml` or legacy `handoff-*.yaml` anywhere still has `[WIP]`/`[TODO]` steps, stop this workflow and read/execute `prompts/start_new_backlog_prompt.md`.” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.
- **Line 41** — “- Delete the active implementation plan file in `docs/plans/`.” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.
- **Line 45** — “- Note progress in the active implementation plan file in `docs/plans/` and then continue immediately with the next milestone — progress notes and gates are batched to the end of the run, not stops (see *Execution Continuity* above). Do not end the run there.” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.

### `prompts/start_new_backlog_prompt.md` — 8 hits

- **Line 13** — “- Inspect `docs/plans/` for an active plan file: `docs/plans/active-backlog-plan.md` (or any other active `.md` plan in `docs/plans/` excluding `docs/plans/suggestions-backlog.md`) whose steps still contain `[WIP]` or `[TODO]`.” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.
- **Line 14** — “- Inspect `docs/plans/` for open work orders: any `workorder-*.yaml` or legacy `handoff-*.yaml` whose `status:` block still contains `[WIP]` or `[TODO]`.” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.
- **Line 15** — “- **If any open work order is found (scan every `workorder-*.yaml` and legacy `handoff-*.yaml`, not just the first):** Do **not** start a new backlog item and do **not** overwrite the work order. Continue the first open work order's `next_action` until every step is `[DONE]`, then re-scan `docs/plans/` and continue the next open one — a finished file is not a finished directory, and a second open work order reported as complete is how pending work gets lost.” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.
- **Line 16** — “- **If an active plan file is found:** Do **not** overwrite it. Stop this workflow immediately and read/execute `prompts/resume_backlog_plan_prompt.md` instead.” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.
- **Line 17** — “- **Only when neither exists** — no active plan and no open step in **any** `workorder-*.yaml` or legacy `handoff-*.yaml` — may a new backlog entry be started. The backlog is a deliberate one-at-a-time scratch pad, not a queue to drain in parallel.” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.
- **Line 18** — “- **Scope (not a global rule):** this precheck guards *picking a new backlog entry* in this workflow only. It is the owner's own intake discipline, and it is **not** a project-wide permission gate: an agent asked to fix, repair, test, document or maintain an existing feature does not wait for this backlog to empty or for every handoff to close before starting. Open work orders and active plans are records of in-flight work, not a lock on unrelated tasks — read them to avoid clobbering that work, never as "nothing may start until these are done".” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.
- **Line 27** — “- Draft a concrete implementation plan at `docs/plans/active-backlog-plan.md` for the selected backlog entry.” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.
- **Line 45** — “- Delete `docs/plans/active-backlog-plan.md`.” — **Retired thing:** docs/plans — **Label:** current instruction, fix it.

## B. Checked and not listed as defects (historical or excluded)

These hits are past-tense history, append-only logs, dated evidence, decisions, archival prompts, or generated files. They do not teach the retired tools as current work.

| Page or set | Raw hits checked | Why it is not listed |
| --- | --- | --- |
| `docs/agent/team/wire/*.md` (bea, bo, casey, chats, dana) | 92 lines | Append-only wire history; entries describe what those runs did. `INDEX.md` is generated and excluded. |
| `docs/agent/team/ask/bea.md`, `ask/bo.md` | 2 | Append-only question/answer history about old plans. |
| `docs/archive/*.md`, `docs/archive/agent/PR_REVIEW_27_AND_31.md` | 28 | Archived QA and review snapshots. `docs/agent/archive/` is absent. |
| `docs/agent/findings/*.md`, `docs/agent/reports/*.md` | 29 | Dated evidence and walk reports. `BOOT_NAMES_SWEEP_2026-12-20.md` explicitly records the queue drop and the stale `LANDING.md` lines; that is correct history. |
| `prompts/preflight/uni/reports/*.md` | 3 | Dated preflight reports; old plan names are evidence of those runs. |
| `prompts/master_system_prompt_old_v2.md` | 1 | Archival prompt; `prompts/README.md` says the `_old_` copies are history. |
| `docs/agent/rules/COVERAGE.md` lines 1021, 1926-1939 | 4 | Coverage history says the old plan and claim files were deleted; correct history. |
| `docs/agent/rules/LANDING.md` line 359 | 1 | Campaign history row; past-tense record of a repair. |
| `docs/agent/rules/SWEEP_RULED_OUT_AND_PHASES.md` history lines 181, 261, 269, 274, 276, 280, 293, 323, 334, 354, 414, 478, 598, 646, 752 | 15 | Sweep-history evidence; those runs tested the old claim and gate code. |
| `docs/decisions/decisions.json` | 10 | Decision ledger. Its 2026-12-19 row records the queue drop; the older claim rows are decision history. The JSON is not a Markdown page in scope. |
| Generated files: `KNOWLEDGE_BASE.md`, `GEMINI.md`, `CLAUDE.md`, `FREEBUFF.md`, `.github/copilot-instructions.md`, `.cursor/rules/*.mdc`, `.roorules`, `.clinerules`, `.windsurfrules`, `.roo/rules/project.md`, `docs/agent/team/wire/INDEX.md`, `docs/agent/team/ask/INDEX.md`, `docs/agent/state/REMAINING_WORK.md`, `prompts/preflight/uni/manifest/preflight.manifest.json` and generated launcher files | — | Rebuilt by commands (`regen:agent-config`, `knowledge:write`, `wire:index`, `ask:index`, `gen-preflight`, `remaining-work`) or handled by another chat. Edit their sources or the other chat. |

## C. Count table by page

| Page | Hits | Fix now | Wording call |
| --- | ---: | ---: | ---: |
| `docs/agent/rules/WORK_ORDER_PROTOCOL.md` | 24 | 24 | 0 |
| `docs/agent/rules/PLAN_LIFECYCLE.md` | 20 | 20 | 0 |
| `docs/MISSION_GOALS.md` | 13 | 11 | 2 |
| `docs/app/admin/DOCS_MOVE_INVENTORY_2026-12-17.md` | 8 | 0 | 8 |
| `prompts/start_new_backlog_prompt.md` | 8 | 8 | 0 |
| `AGENTS.md` | 7 | 7 | 0 |
| `docs/README.md` | 6 | 4 | 2 |
| `docs/agent/rules/LANDING.md` | 6 | 3 | 3 |
| `docs/agent/rules/PLATFORM_RULES_FINDINGS.md` | 6 | 1 | 5 |
| `docs/agent/rules/START_HERE.md` | 5 | 5 | 0 |
| `docs/agent/state/SITE_FIELD_GUIDE.md` | 5 | 5 | 0 |
| `docs/knowledge/07-engineering-system.md` | 5 | 5 | 0 |
| `prompts/master_system_prompt.md` | 5 | 4 | 1 |
| `prompts/preflight/uni/run/agent-optimization-audit.md` | 5 | 5 | 0 |
| `prompts/resume_backlog_plan_prompt.md` | 5 | 5 | 0 |
| `docs/agent/MEMORY_JOGGER.md` | 4 | 3 | 1 |
| `docs/agent/rules/ARCHITECTURE_PASS.md` | 4 | 4 | 0 |
| `docs/agent/rules/SWEEP_RULED_OUT_AND_PHASES.md` | 4 | 3 | 1 |
| `docs/AGENT_RULES_GENERATED_FILES.md` | 3 | 3 | 0 |
| `docs/agent/README.md` | 3 | 2 | 1 |
| `docs/agent/rules/AGENT_READING_MAP.md` | 3 | 3 | 0 |
| `docs/agent/rules/MEASURING.md` | 3 | 0 | 3 |
| `docs/app/admin/spaghetti-w6-coat-explorer-allele-options.md` | 3 | 0 | 3 |
| `docs/agent/platforms/gemini.md` | 2 | 2 | 0 |
| `docs/agent/rules/ASSISTANT_ROUND.md` | 2 | 2 | 0 |
| `docs/agent/rules/DOC_CLAIMS.md` | 2 | 0 | 2 |
| `docs/agent/rules/OLD_DEVICE_AND_BROWSER_FLOOR.md` | 2 | 0 | 2 |
| `docs/agent/rules/READING_CYCLE.md` | 2 | 2 | 0 |
| `docs/agent/team/HANDS_OFF.md` | 2 | 2 | 0 |
| `docs/app/admin/V4_ENGINE_SHAPE_SURVEY.md` | 2 | 0 | 2 |
| `docs/plans/suggestions-backlog.md` | 2 | 2 | 0 |
| `ARCHITECTURE.md` | 1 | 0 | 1 |
| `docs/FULL_SWEEP_SKILL.md` | 1 | 0 | 1 |
| `docs/THREAT_MODEL.md` | 1 | 0 | 1 |
| `docs/agent/platforms/copilot.md` | 1 | 1 | 0 |
| `docs/agent/platforms/freebuff.md` | 1 | 1 | 0 |
| `docs/agent/rules/AI_STUDIO_FAST_BOOT.md` | 1 | 1 | 0 |
| `docs/agent/rules/COVERAGE.md` | 1 | 1 | 0 |
| `docs/agent/rules/ENGINE_DIGEST.md` | 1 | 1 | 0 |
| `docs/agent/rules/LIVE_HOSTING_AND_TOPOLOGY.md` | 1 | 0 | 1 |
| `docs/agent/rules/OFFLINE_DEEP_LINKS.md` | 1 | 0 | 1 |
| `docs/agent/rules/WORKER_UPDATE.md` | 1 | 0 | 1 |
| `docs/agent/team/wake/README.md` | 1 | 0 | 1 |
| `docs/knowledge/04-domain-engines.md` | 1 | 1 | 0 |
| `docs/knowledge/08-history-and-hard-lessons.md` | 1 | 0 | 1 |
| `docs/repo/README.md` | 1 | 1 | 0 |
| `prompts/preflight/uni/run/guardrails.md` | 1 | 1 | 0 |
| `prompts/preflight/uni/run/hardening-setup.md` | 1 | 0 | 1 |
| `prompts/preflight/uni/run/modularity-check.md` | 1 | 0 | 1 |
| `prompts/preflight/uni/run/read/agent-optimization-audit-readme.md` | 1 | 1 | 0 |
| `prompts/preflight/uni/run/read/hardening-setup-readme.md` | 1 | 0 | 1 |
| `prompts/preflight/uni/run/regression-check.md` | 1 | 0 | 1 |
| `prompts/preflight/uni/run/release-check.md` | 1 | 0 | 1 |
| `prompts/preflight/uni/run/release-plan.md` | 1 | 1 | 0 |
| `prompts/preflight/uni/run/reusability-check.md` | 1 | 0 | 1 |
| **Total** | **195** | **145** | **50** |

## D. Count table by retired thing

| Retired thing | Hits |
| --- | ---: |
| `plans:claim` | 16 |
| `plans:sync` | 10 |
| `plans:index` | 2 |
| `verify:plans` | 17 |
| `verify:plan-freshness` | 2 |
| `verify:remaining-work` | 2 |
| `adminPlanRunSummary` | 0 |
| `docs/plans/claims` | 1 |
| `plans-check.yml / Plans Check` | 1 |
| `PLAN_LIFECYCLE` | 15 |
| `plan queue / REMAINING_WORK` | 8 |
| `claim file / claimed_by` | 19 |
| `PLANS / EXISTING INCOMPLETE block` | 27 |
| `planClaims.ts` | 2 |
| `docs/plans` | 58 |
| `plan-file / work-order wording` | 13 |
| `other retired plan scripts` | 2 |

Notes: `adminPlanRunSummary` has **0 current-instruction hits** in the live pages; it appears only in historical notes (the 2026-12-20 boot-name sweep and the removed `docs/README.md` row). `plans-check.yml` itself is named only in out-of-scope `.github/*.md`; the live in-scope hit is the “Plans Check” sentence in `WORK_ORDER_PROTOCOL.md` line 10. `plans:index` is named in `SITE_FIELD_GUIDE.md` lines 365/485; the old command was already removed from `package.json`.

## E. Pages that need the most work first

1. **`docs/agent/rules/WORK_ORDER_PROTOCOL.md`** — 24 hits; it is the full old startup, claim, sync, YAML schema, resume and clear protocol. Rewrite or retire it with `PLAN_LIFECYCLE.md`.
2. **`docs/agent/rules/PLAN_LIFECYCLE.md`** — 20 hits; the whole page teaches the retired claim/heartbeat/reconcile lifecycle. Bea should decide whether to delete it or replace it with a one-paragraph “plans live in `AskKim/staging`” signpost.
3. **`docs/MISSION_GOALS.md`** — 13 hits; the paste-ready mission template still orders `plans:claim`, `plans:sync`, release and deletion.
4. **`prompts/start_new_backlog_prompt.md`** — 8 hits; it still scans `docs/plans/` for active plan files and open work orders.
5. **`prompts/resume_backlog_plan_prompt.md`** — 5 hits; it still scans, updates and deletes active plan files in `docs/plans/`.
6. **`AGENTS.md`** — 7 hits; binding rules still carry `PLANS:`, `EXISTING INCOMPLETE`, claim/queue lines and the `docs/plans` plan lifecycle.
7. **`prompts/master_system_prompt.md`** — 5 hits; the master prompt still emits the `PLANS:` block, calls plans claimed, and its line 32 still says plan files live in `docs/plans/`.
8. **`docs/agent/state/SITE_FIELD_GUIDE.md`** — 5 hits; current reference page names `planClaims.ts`, `plans:index`, `plans:sync`, `plans:claim` and `plans:list`.
9. **`docs/agent/rules/SWEEP_RULED_OUT_AND_PHASES.md`** — 4 hits; sweep phases still read `docs/plans/*.yaml` and run `verify:plans`.
10. **`docs/agent/rules/LANDING.md`** — 6 hits; landing instructions still say to run `plans:sync` and quote live queue counts.
11. **`docs/agent/MEMORY_JOGGER.md`** — 4 hits; a poll still takes open rows from the old queue page and work orders.
12. **`docs/agent/team/HANDS_OFF.md`** — 2 hits; a current hold row names a `docs/plans/` plan-file chat.

## F. Out of scope, but still stale

The stated scope was Markdown pages under the roots above. These files also match the retired tools and are outside that scope, so I did not count them: `.github/README.md` and `.github/WORKFLOWS_GUIDE.md` (both still document `plans-check.yml`, `verify:plans` and `verify:plan-freshness`); `src/app/adminDocs/AGENT_EXPECTATIONS.md`, `PROJECT_RULES.md` and `RUN_RULES.md` (old queue instructions); `scripts/README.md` (mentions `plans:sync --check-main` and `verify:remaining-work`); and `android-wrapper/README.md` (old `docs/plans` row reference). Generated root primers (`GEMINI.md`, `CLAUDE.md`, `FREEBUFF.md`, etc.) also still carry `PLANS:` because their source `ENGINE_DIGEST.md` and platform pages do.

What I could not check: I did not inspect other repositories (`AskKim/staging` or the live `AskKim/Pedigree`) beyond what the task stated; I did not run any build or gate because this was a read-only text sweep; and the generated preflight launcher/primers were skipped as generated outputs.
