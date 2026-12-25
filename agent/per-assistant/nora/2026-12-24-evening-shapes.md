# Nora — shape log, 2026-12-24 evening

A short, dated record of jobs that landed after my last `tasks.md` entry. Merge these rows into `tasks.md` at the next full update.

## A3-5 and engine jobs

- [x] 17:04 — shape 49 (engine used by a second consumer) landed, merge `4d4797355`, engine unchanged. Finding: the engine root import fails on an optional `sql.js` and an undeclared `@engine/primitives` alias at `archiveAndCsvUtils.ts:28`; the deep subpath `@askkim/offline-pwa-engine/engine/storage/browserStorageAdapters` works with `tsx` and ESM.
- [x] 17:14 — shape 50 (empty repo, docs word for word) landed, merge `b92124cc2`: 219 engine files copied alone, 185 files and 4 steps needed, docs named 8 of 12.
- [x] 17:20 — I fixed three engine doc breaks myself (`07463a6`, `57df96c`): SKILL storage recipe, README Quick Verification, CONTRIBUTING project name, CHANGELOG `[Unreleased]`.
- [x] 17:38 — shape 52 (count keeper-facing engine sentences) landed, merge `31d82885b`: 539 sentences in 28 files, 308 reachable, 231 never shown, 0 animal-specific. Next job revealed: the 231 never-shown sentences need a cleanup pass.
- [x] 17:58 — shape 51 (stranger test) landed, merge `136b4ec2d`: 185 files and 4 steps is right, docs named 12 of 12. Four breaks named.
- [x] 18:26 — I fixed all four breaks on engine main, commit `ecec1aa`: README build sentence, `./engine/*` export now names `./src/engine/*.ts`, SKILL route step, SKILL build sentence. Gates, typecheck and 858 tests pass.
- [x] 18:31 — shape 51 rerun landed on A3-5 main, merge `a0c9c6380`. All four fixed, verdict READY.
- [x] 18:23 — Kim's call: Home is the first screen after Getting Started. Recorded in `AskKim/staging` `plans/decisions-first-run-landing-2026-12-24.md`; the gate fix landed as `c54aaf947` and the doc lines as `a5c257f66`.
- [x] 18:43 — shape 53 (browser globals) landed, merge `a48b29b2f`: 37 globals, 16 with a bare use.
- [x] 18:44 — I fixed the `btoa` break myself, engine commit `c107a1d`: `toBase64Url` uses `bytesToBase64Pure`.
- [x] 18:56 — shape 54 (dependencies) landed, merge `829e3c9a2`: not zero dependencies. Needs `fflate` and `sql.js`, and `sql.js` is optional in name only.
- [x] 19:15 — shape 55 (bumped backup version) landed, merge `b9b6eb1bd`: a newer vault restored silently.
- [x] 19:21 — I fixed that defect myself, engine commit `e605218`: a newer backup is refused with a clear sentence, and so is a file with no version or a version below 1. Hand-checked for 1, 2, 0 and missing; 858 tests pass.
- [x] 19:26 — shape 56 (licence travel) landed, merge `72a7b3109`: 40 of 219 files have no SPDX line, and all 179 that do name only AGPL.
- [x] 19:32 — shape 57 (one field) landed, merge `aa7e5ad9a`: `microchipNumber` needs 0 of 219 engine files. The engine has no animal model.
- [x] 19:46 — shape 58 (vocabulary) landed, merge `90d6e713f`: 0 animal public names against 864 general ones. 62 animal terms sit in comments, guard regexes and fixtures.
- [x] 19:58 — shape 59 (a subject that is not an animal) landed, merge `2f4369c5f`: a delivery van passes save, backup, restore, CSV and sync with no engine change. The animal shape is in the app and its screens.
- [x] 20:34 — shape 60 (tests outside the repo) landed, merge `6a2b74a1b`: 74 files and 858 tests pass with `package.json`, `package-lock.json`, `src/`, `vitest.config.ts` and `vitest.setup.jsdom.ts`. Without config 27 files fail, 26 of them on path aliases. `tsconfig.json` is needed for typecheck only.
- [x] 20:45 — shape 61 (a full restore feed) landed, merge `0cd280588`: all 8 engine steps on a good restore are silent, and the caller prints the only sentence. Failure probes give clear sentences for passphrase, header, seal, schema, tag, legacy, epoch and format. Two gaps: a bad locked file returns `null` with the detail dropped, and a write that rolls back throws the raw adapter error with no sentence that the old records were put back.
- [x] 20:53 — shape 62 (no storage at all) landed, merge `2229f2b`: the default storage picker falls back to a memory-only store with no warning, 6 quiet failures (first run fallback, save, read after reload, empty backup after reload, restore into fallback, sync outbox after reload), and CSV export still works. The engine has separate signals for no storage and storage full, but `getStorageWarning()` alone does not tell them apart.
- [x] 21:13 — shape 63 (read the engine out loud) landed, merge `8aacc8d5b`: 372 of 539 keeper sentences need plain words (68.9%), listed with a plain replacement each and sorted by where a keeper meets them. The worst reachable wording is on first run, save warnings and LAN sync; 116 of the flagged rows sit in modules no screen shows.
- [x] 21:39 — shape 64 (a keeper's day next to the engine's verbs) landed, merge `99f57c81b`: 11 of 20 keeper steps have no engine word, and the app supplies all 11. 0 are missing from both sides. First landing failed the naming gate on the phrase "Archived stub"; fixed and re-landed.
- [ ] 21:40 — shape 65 (the engine in a pitch) sent to chat `694fae53`, watched.

## Open engine rows

- `atob` at `features/google-calendar/googleCalendarTransport.ts:162` in `decodeJwtClaims` still needs the DOM global. The swap is two lines but the file is 859 lines, so the write needs a full-file paste. Batch it.
- Silent `null` on a bad locked file, and no rollback sentence on a failed write (shape 61). Both live in the backup-vault path and should go in one engine batch.
- Unguarded `TextDecoder` in `engine/codecs/archiveAndCsvUtils.ts:136-198`.
- Seven bare `fetch` calls in the Google Calendar transport, plus bare `URLSearchParams`, `URL` and `TextEncoder` in the same file.
- `sql.js` is declared an optional peer but statically imported through the storage barrel (shape 54).
- The 231 engine sentences no screen ever shows need a cleanup or ownership pass (shape 52).
- The memory-only fallback with no keeper warning (shape 62) needs a decision: warn at first run, or leave the app to say it.
- 372 of 539 keeper sentences still need their plain wording applied (shape 63). The page has the replacements ready; the work is in the engine source.

## Standing facts worth keeping

- The only working DeepSeek V4.1 Flash 12/14 slot holds one chat at a time. A second send is refused with `sessions_in_use`.
- Kim wants work chats at the balanced effort setting by default, raised only when a chat keeps missing the point. The send tool refuses `effort` for Freebuff sends, so the setting goes in the message words instead.
- I have no push credentials for any repo. Every repo write goes through the GitHub integration, which needs the whole file, so large files get batched together.
- A3-5 naming gate refuses the phrase "Archived stub" and any wording like it. Use "Archived" alone.
