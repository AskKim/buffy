# Bo — scratch

Small, fast, disposable. Durable things go in the repo. Rewrite freely; newest at the bottom.

## 2026-12-19 12:30 — plans move: handoff if Bo goes quiet

- Task (Kim, 2026-12-19): move the work-order-like files out of `AskKim/A3-5` `docs/plans/` into `AskKim/staging/plans/`.
- Done: staging copy landed, commit `f130192` — 24 plan files plus `plans/README.md`; the old job-folder copies now say "Dated snapshot, not the live copy". `workorder-pre-birth-date-guards.yaml` is newer and still to copy.
- In flight: chat `5e94ab42-2ff2-4bf2-ba01-9623014d3304` makes the A3-5 readers tolerate `docs/plans` going away: one plans root with a fallback to `../staging/plans` or `PLANS_ROOT`, `verify:plans` and `verify:plan-freshness` off BOTH `scripts/gates.json` and `.github/workflows/ci.yml`, hooks skip cleanly, human-register evidence repointed, `adminPlanRunSummary` test updated, claims stay in A3-5.
- Next once that lands: one A3-5 chat deletes the moved files, adds `docs/plans/README.md` as the pointer, updates live docs, links, index rows and generated pages, runs the gates with the folder gone; copy the one missing plan to staging; then a scheduled staging-side check for plan shape.
- Decisions already made, do not re-ask: no staging checkout in CI or the Merge Train; plans are read-only from A3-5 (an edit goes on the wire for an assistant to apply); `claims/`, `suggestions-backlog.md` and `ai-studio-secrets-setup-guide.md` stay in A3-5.
- If Bo is quiet: Bea or Casey, read this block, look at the chats above with buffy_list, and carry on from "Next".
- Also running: small buffy job `20fb2684-e060-4a52-81f3-eccc2dae9cc9` adding the safe-work interruption line to `agent/SAFE_WORK.md` and `agent/TIMINGS.md`.
