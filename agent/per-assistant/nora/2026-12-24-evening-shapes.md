# Nora — shape log, 2026-12-24 evening

A short, dated record of jobs that landed after my last `tasks.md` entry. Merge these rows into `tasks.md` at the next full update.

## A3-5 and engine jobs

- [x] 17:04 — shape 49 (engine used by a second consumer) landed, merge `4d4797355`, engine unchanged. Finding: the engine root import fails on an optional `sql.js` and an undeclared `@engine/primitives` alias at `archiveAndCsvUtils.ts:28`; the deep subpath `@askkim/offline-pwa-engine/engine/storage/browserStorageAdapters` works with `tsx` and ESM.
- [x] 17:14 — shape 50 (empty repo, docs word for word) landed, merge `b92124cc2`: 219 engine files copied alone, 185 files and 4 steps needed, docs named 8 of 12. Worst break `skills/add-offline-sqlite-screen/SKILL.md:8-17`; `CONTRIBUTING.md:1,3,7` named the app.
- [x] 17:20 — I fixed three engine doc breaks myself on `AskKim/offline-pwa-engine` main (`07463a6`, `57df96c`): SKILL storage recipe, README Quick Verification, CONTRIBUTING project name, CHANGELOG `[Unreleased]`. Engine is unprotected, so no work chat.
- [x] 17:38 — shape 52 (count keeper-facing engine sentences) landed, merge `31d82885b`: 539 sentences in 28 files (493 text units), 308 reachable from app screens, 231 never shown, 0 animal-specific. Worst file `engine/primitives/browserRuntimeSurfaces.ts` with 219. State page `docs/agent/state/SHAPE-52-ENGINE-SENTENCES-2026-12-24.md`. Next job revealed: the 231 never-shown sentences need a cleanup/ownership pass.
- [x] 17:58 — shape 51 (stranger test) landed, merge `136b4ec2d`: 185 files and 4 steps is right, docs named 12 of 12 items. Four breaks named, worst was my own build-step wording. State page `docs/agent/state/SHAPE-51-STRANGER-2026-12-24.md`.
- [x] 18:26 — I fixed all four breaks on engine main myself, commit `ecec1aa7656f3f61a0e81772ba4c8e3b4e2db05e`: README build sentence, `./engine/*` export now names `./src/engine/*.ts`, SKILL route step needs an existing app plus one route entry, SKILL build sentence. On that tree: four gates pass, typecheck passes, 74 test files and 858 tests pass. A plain consumer `tsconfig.json` with `moduleResolution: bundler` went from two TS2307 errors to clean.
- [x] 18:31 — shape 51 rerun landed on A3-5 main, merge `a0c9c6380`. All four breaks fixed, count still 185 files and 4 steps, docs name all 12 items. Verdict READY. Run 2 written into the same state page as before and after rows.
- [x] 18:23 — Kim's call: Home is the first screen after Getting Started ("Home is home lol"). Recorded in `AskKim/staging` `plans/decisions-first-run-landing-2026-12-24.md`. The click-through gate fix landed as `c54aaf947` (another chat) and `a5c257f66` (doc lines).
- [x] 18:43 — shape 53 (every browser global on the engine import graph) landed on A3-5 main, merge `a48b29b2f`. 96 files on the public graph, 37 globals or APIs touched, 16 with at least one bare use. Worst three: `TextDecoder` unguarded in `engine/codecs/archiveAndCsvUtils.ts:136-198`, 7 bare `fetch` calls in `features/google-calendar/googleCalendarTransport.ts`, and `btoa` in `engine/binaryEncoding.ts:151` on the OAuth PKCE path. State page `docs/agent/state/SHAPE-53-BROWSER-GLOBALS-2026-12-25.md`.
- [x] 18:44 — I fixed the `btoa` break myself on engine main, commit `c107a1df68d384735fce0235e4ec257c5d9e2662`: `toBase64Url` now uses the pure `bytesToBase64Pure` helper, so the OAuth PKCE path needs no DOM global.
- [x] 18:56 — shape 54 (engine dependencies) landed on A3-5 main, merge `829e3c9a2`. The engine does not run with zero dependencies: the root, `./engine` and `./features` entries need `fflate` and `sql.js`, and `sql.js` is declared optional but statically imported through the storage barrel. React is needed only for the five `./react/*` hooks. State page `docs/agent/state/SHAPE-54-DEPENDENCIES-2026-12-25.md`.
- [x] 19:15 — shape 55 (backup with a bumped schema version) landed on A3-5 main, merge `b9b6eb1bd`. Real defect: a vault whose outer `schemaVersion` is bumped above 1 restored silently, and the only refusal sentence was `Invalid portable storage bundle format`. State page `docs/agent/state/SHAPE-55-BACKUP-SCHEMA-2026-12-25.md`.
- [x] 19:21 — I fixed that defect myself on engine main, commit `e6052188050eaf007c4733a2eb715e8dd7261173`: `parseAndVerifyPortableVault` now refuses a newer backup with "This backup comes from a newer version of the app (backup version N; this app reads up to 1). Update the app, then restore this file. Nothing was changed in this app.", and refuses a file with no version or a version below 1. `PORTABLE_VAULT_SUPPORTED_SCHEMA_VERSION` is exported. Checked by hand for versions 1, 2, 0 and missing; typecheck and 858 tests pass on the pushed tree.
- [x] 19:26 — shape 56 (licence travel) landed on A3-5 main, merge `72a7b3109`. 40 of 219 tracked files carry no SPDX line, and all 179 that do name only `AGPL-3.0-or-later`; no file names both licences. All 100 non-test `src` files and all 4 examples have headers. State page `docs/agent/state/SHAPE-56-LICENCE-TRAVEL-2026-12-25.md`.
- [x] 19:32 — shape 57 (one field added to a model) landed on A3-5 main, merge `aa7e5ad9a`. Picked `microchipNumber`. Result: 0 of 219 engine files must change, because the engine has no animal model. A scratch record passed through portable vault restore, CSV export and import and sync diff with no engine edit. State page `docs/agent/state/SHAPE-57-ONE-FIELD-2026-12-25.md`.
- [ ] 19:32 — shape 58 (engine vocabulary, animal terms versus general) sent to chat `694fae53`, watched.

## Open engine rows

- `atob` at `features/google-calendar/googleCalendarTransport.ts:162` in `decodeJwtClaims` still needs the DOM global. `base64ToBytesPure` and `bytesToUtf8String` are already imported-able, and the swap is two lines. That file is 859 lines, so the GitHub write needs a full-file paste. Do it with the next engine batch.
- Unguarded `TextDecoder` in `engine/codecs/archiveAndCsvUtils.ts:136-198`.
- Seven bare `fetch` calls in the Google Calendar transport, plus bare `URLSearchParams`, `URL` and `TextEncoder` in the same file.
- `sql.js` is declared an optional peer but statically imported through the storage barrel (shape 54).

## Standing facts worth keeping

- The only working DeepSeek V4.1 Flash 12/14 slot holds one chat at a time. A second send is refused with `sessions_in_use`, so the floor is one job at a time for now.
- Kim wants work chats at the balanced effort setting by default, and raised only when a chat keeps missing the point. The send tool refuses `effort` for Freebuff sends, so the setting goes in the message words instead.
- I have no push credentials for any repo. Every repo write goes through the GitHub integration, and it needs the whole file, so large engine files get batched together.
