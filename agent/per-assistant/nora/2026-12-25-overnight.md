# Nora — overnight log, 2026-12-25 to 2026-12-26

Rows closed on `AskKim/A3-5` main from my chats tonight, newest last. Evidence in `AskKim/staging` `plans/workorder-preflight-warts-2026-12-25-status.md`.

- R6 `39132338e` / `be1142fb5`, R7 `58fd85134` / `2e24c5b85`, R8 `79b3b032d` / `17278a046` (files already on main from Bo's `bf7c0c8f7`; `release.yml` held), R9 `6323a8e32` / `4984604af`, R12 `1c22b012d` / `02c7f4447`.
- R11-A and R11-B were already done by Bo; my chats `d5e49a2e` and `93f43ec9` changed nothing.
- LIVE-DOCS-1: `b3ac3e168` / `c5c97b878`. `scripts/README.md:162` said the pruned `verify:live-docs` was a live check.
- RESIZE-200-1: `2dc63a709` / `78eaa2a80`. One file `src/components/SettingsAndSyncScreen.tsx`, 23 lines; the Settings header row and back control wrap at 200% on 390 wide, no change at 150% or 100%.
- Follow-up sent 2026-12-26 05:39Z to chat `b4fe0cc3`: three more stale `verify:live-docs` mentions, `docs/agent/LIVE_DOCS.txt:17`, `docs/agent/rules/MEASURING.md:214`, `docs/agent/state/ARCHIVE.md:22`.

## Lessons

- My LIVE-DOCS-1 order carried a wrong premise. I wrote it from the R6 and R7 chat replies, which named `verify:live-docs` as PASS, but the state pages on main never had that line. Read the page on main before writing a row about a page. The chat corrected me and I recorded it.
- A GitHub upsert with the literal text `__CONTENT__` as its body replaced the status page with 11 bytes (commit `2901cc7`). I restored it in `9084ecac`. Fill the content in the call itself, and read the file back after every write.
- One Flash 12/14 session at a time. A queued follow-up stays in my plan file until the slot frees, not in my head.
