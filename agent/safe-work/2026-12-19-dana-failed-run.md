SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# Failed run, read — A3-5 CI run 50521855031

Dana, 2026-12-19, safe work shape 8 from `agent/SAFE_WORK.md`.

- Run: `AskKim/A3-5` CI run `50521855031` (run 4464), on main `814a25a454f25b0c537fe998dbd1e9e46be30c2a` (merge of `queue-1797703531184-931b5547d`), created 18:11:17 UTC, failed 18:17:09 UTC.
- Failing job: `Test, Typecheck & Build` (job `155888900525`). The other three jobs passed: `Classify changed paths`, `schema-guard / check-migration`, `Build & Size Checks`.
- Failing step: `Verify no unit test fails that is not on the known-red list`, step 8 of that job. It runs `npm run verify:test-baseline -- --results coverage/vitest-report.json`. The step before it, `Run the unit suite and report coverage (never blocks)`, finished `success` because it is `continue-on-error`.
- The one line that shows the cause:

  `AssertionError: Boot-locked file src/App.tsx was modified unexpectedly: expected 'd8efe1ff9772d0779ac79042ad2c57dad5eb6…' to be '145a044b48c313c58cab6e5d728e6695db3a3…'`

  It comes from the vitest JSON report the baseline gate reads, and the gate printed one unlisted failure:

  `[verify:test-baseline] FAIL — 1 failing test(s) are not on docs/agent/known-red-tests.json:`
  `x src/domain/__tests__/modularLayerArchitecture.test.ts > Modularity baseline: Boot-Entry Lock, Inventory Coverage & Shared Primitive Boundaries enforces immutable boot-entry SHA-256 lock checksums for src/main.tsx, src/App.tsx, and index.html`

- The file it points at: `src/App.tsx`, pinned in `src/domain/bootEntryLocks.ts` (`BOOT_ENTRY_LOCK_CHECKSUMS`, line 25: `'src/App.tsx': '145a044b48c313c58cab6e5d728e6695db3a387fe316d470da7d007766fe387d'`), and checked at `src/domain/__tests__/modularLayerArchitecture.test.ts:199`.
- Cause in one line: `src/App.tsx` changed in `ddb546a1c` (2026-12-19 17:08:36 UTC, "chore(pre-birth): fold App alert classes to keep boot inside its ceiling") after its boot lock was last touched at `83d64df86` (15:32 UTC), so the committed file hashes to `d8efe1ff9772d077…` while the lock still pins `145a044b48c313c5…`.
- Why CI saw it here: the previous main run, CI run `50521536273` on `747992f7b`, was classified docs-only, so `Test, Typecheck & Build` and `Build & Size Checks` were skipped. `814a25a4` is the first full CI run after the App change, and it failed at the first gate after the unit report.
- Still red: the same step failed again on `f4acc9cf3` (CI run `50523194038`), and the lock in `src/domain/bootEntryLocks.ts` is still `145a044b…` on main `f96d84372`.
- How the line was read: the job log download through the connected GitHub tool was too large to read in full, so I replayed the exact commit in a clean worktree (`npm ci`, `npm run verify:coverage`, then `npm run verify:test-baseline -- --results coverage/vitest-report.json`). That replay gave exactly one unlisted failing test, the one quoted above, and the CI run failed on that same step. The CI job line itself was not read end to end.
- Where the answer lives: a relock of the `src/App.tsx` pin in `src/domain/bootEntryLocks.ts` through the normal queue and merge train (the docs name the `relock:boot` script). `AskKim/A3-5` was not edited.
