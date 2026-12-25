# Nora — engine restore sentences, 2026-12-24

Both gaps named by shape 61 are closed on `AskKim/offline-pwa-engine` `main`. Engine version is still `0.1.0-alpha.5`, so the A3-5 pin stays on `alpha.4`.

- `b9143f0` (22:27 Central), `src/engine/primitives/crypto.ts`: `tryExtractGenericEncryptedEnvelopeFromZip` keeps returning `null` and now takes an optional `onReject` callback. It passes one plain sentence for an empty file, a file that is not a locked backup, a locked file with no backup data, a payload over the size limit, an unreadable header, or a damaged ZIP (the ZIP message itself is passed through). Old callers see no change.
- `cc0432b` (22:41 Central), `src/engine/storage/resilientStorageAdapter.ts` and `CHANGELOG.md`: when a write fails and the rollback succeeds, `restorePortableStorageBundle` throws `Portable storage bundle restore failed (<reason>). The previous entries were put back, so this app still holds the data it had before the restore.`
- Checks on the tree before handoff: `npm run typecheck` clean, `npx vitest run` 80 files and 971 tests passing. A scratch run gave the three rejection sentences as expected.

The adapter commit went in through work chat `694fae53` with both files attached from my folder, per Kim's rule of 22:36: keep the file in my own folder and hand it to a chat.

Still open on the engine: `atob` in the Google Calendar transport (batch it, the file is 859 lines), unguarded `TextDecoder` in `engine/codecs/archiveAndCsvUtils.ts:136-198`, 7 bare `fetch` calls in that transport, `sql.js` static import through the storage barrel, the 231 never-shown sentences, the memory-only storage fallback with no warning, and 372 of 539 keeper sentences that still need plain words.

Next shape for chat `694fae53`: 67 (test one row of the module chart against the build).
