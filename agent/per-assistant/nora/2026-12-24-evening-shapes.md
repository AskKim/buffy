# Nora — shape log, 2026-12-24 evening

A short, dated record of jobs that landed after my last `tasks.md` entry. Merge these rows into `tasks.md` at the next full update.

## A3-5 and engine jobs

- [x] 17:04 — shape 49 (engine used by a second consumer) landed, merge `4d4797355`, engine unchanged. Finding: the engine root import fails on an optional `sql.js` and an undeclared `@engine/primitives` alias at `archiveAndCsvUtils.ts:28`; the deep subpath `@askkim/offline-pwa-engine/engine/storage/browserStorageAdapters` works with `tsx` and ESM.
- [x] 17:14 — shape 50 (empty repo, docs word for word) landed, merge `b92124cc2`: 219 engine files copied alone, 185 files and 4 steps needed, docs named 8 of 12. Worst break `skills/add-offline-sqlite-screen/SKILL.md:8-17`; `CONTRIBUTING.md:1,3,7` named the app.
- [x] 17:20 — I fixed three engine doc breaks myself on `AskKim/offline-pwa-engine` main (`07463a6`, `57df96c`): SKILL storage recipe, README Quick Verification, CONTRIBUTING project name, CHANGELOG `[Unreleased]`. Engine is unprotected, so no work chat.
- [x] 17:38 — shape 52 (count keeper-facing engine sentences) landed, merge `31d82885b`: 539 sentences in 28 files (493 text units), 308 reachable from app screens, 231 never shown, 0 animal-specific. Worst file `engine/primitives/browserRuntimeSurfaces.ts` with 219. State page `docs/agent/state/SHAPE-52-ENGINE-SENTENCES-2026-12-24.md`. Next job revealed: the 231 never-shown sentences need a cleanup/ownership pass.
- [x] 17:58 — shape 51 (stranger test) landed, merge `136b4ec2d`: 185 files and 4 steps is right, docs named 12 of 12 items. Four breaks named, worst was my own build-step wording.
- [x] 18:26 — I fixed all four breaks on engine main myself, commit `ecec1aa7656f3f61a0e81772ba4c8e3b4e2db05e`: README build sentence, `./engine/*` export now names `./src/engine/*.ts`, SKILL route step needs an existing app plus one route entry, SKILL build sentence. On that tree: four gates pass, typecheck passes, 74 test files and 858 tests pass. A plain consumer `tsconfig.json` with `moduleResolution: bundler` went from two TS2307 errors to clean.
- [x] 18:31 — shape 51 rerun landed on A3-5 main, merge `a0c9c6380`. All four breaks fixed, count still 185 files and 4 steps, docs name all 12 items. Verdict READY. Run 2 written into the same state page as before and after rows.
- [x] 18:23 — Kim's call: Home is the first screen after Getting Started ("Home is home lol"). Recorded in `AskKim/staging` `plans/decisions-first-run-landing-2026-12-24.md`. The click-through gate fix landed as `c54aaf947` (another chat) and `a5c257f66` (doc lines), merge `a5c257f66`.
- [ ] 18:31 — shape 53 (every browser global on the engine import graph) sent to chat `694fae53`, watched. Read and write one page.

## Standing facts worth keeping

- The only working DeepSeek V4.1 Flash 12/14 slot holds one chat at a time. A second send is refused with `sessions_in_use`, so the floor is one job at a time for now.
- Kim wants work chats at the balanced effort setting by default, and raised only when a chat keeps missing the point. The send tool refuses `effort` for Freebuff sends, so the setting goes in the message words instead.
