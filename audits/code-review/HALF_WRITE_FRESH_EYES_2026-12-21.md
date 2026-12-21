SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# Half-write tab-close walk — fresh eyes (2026-12-21)

**Last-Edited Timestamp:** 2026-12-21

## PART 1 — FOR HUMANS

- **Read:** `docs/agent/state/HALF-WRITE-2026-12-21.md` cold on `AskKim/A3-5`. 11 claim groups checked: **10 hold, 1 break**.
- **Break:** the page attributes the internal storage log to `purgeOpfsTmp`. In `src/engine/storage/opfsStream.ts`, `purgeOpfsTmp` returns counts and emits nothing; `sweepOrphanedOpfsTmpOnBoot` is what calls `emitOpfsLog`. The state page is untouched.
- **Holds:** base commit and keeper build, browser/server and close method, save/import/backup source paths, boot sweep call site (line 254 on `f01423cc`), the earlier defect reference and its test, the sample-data counts (293 animals, 3 breedings, 327 records), and the three index rows.

### Claim groups

| # | Claim group | Page's words | What the tree shows | Verdict |
|---|---|---|---|---|
| 1 | Base commit and keeper build | Base `f01423cc9`; `dist/build.json` entry `assets/index-CJYabcmn.js`, `appVersion 0.1.0-alpha.3`, `builtAt 2026-12-21T09:12:42.021Z`, `commit f01423cc`, `dev false`; precache 127 entries / 4602.67 KiB. | `f01423cc` is an ancestor of `origin/main`; a clean build on that commit reproduces the same entry, version, commit and precache count (verified in a worktree). | Hold |
| 2 | Browser, server and close method | Cloud Chromium (Chrome 158, 1280 x 900), persistent profile, Python static server on port 3000; every close used Playwright `page.close()`. | Runtime environment; not checkable from source, and nothing contradicts it. | Hold (not checkable) |
| 3 | Save flow | `src/hooks/workspaceStore/useAnimalsCrud.ts` `saveAnimalAction` -> `adapter.saveAnimal` -> `webSqliteEntityWrites.ts` -> `withLockedWrite`. | All four exist; `saveAnimalAction` calls `adapter.saveAnimal`; `webSqliteEntityWrites.saveAnimal` calls `saveEntity`, which wraps `withLockedWrite`. | Hold |
| 4 | Import flow | `ImportCommitSection.tsx` -> `useExternalImporterBindings.tsx` `handleCommit` -> `useBackupFileTransfers.ts` `applyPlatformImportPreview` -> `replaceSnapshot`. | All four exist (bindings under `components/external-importer`, transfers under `hooks/workspaceStore`); `handleCommit` calls `onCommitImport` (`onApplyPlatformImport`), which calls `applyPlatformImportPreview`; `replaceSnapshot` exists on the adapter. | Hold |
| 5 | Disk write | `databaseStore.ts` `writeDatabaseBytes` -> `opfsStream.ts` `writeFileToOpfsDir` (`createWritable` used when present, so the primary OPFS file swaps only at commit). | Both exist; `writeFileToOpfsDir` uses `createWritable` when present and keeps the previous copy on the OPFS lane. | Hold |
| 6 | Backup ZIP | `useHubBackupActions.ts` `handleDownloadCompleteZip` -> `buildCompleteBackupZipToOpfsTmpOffThread` -> worker `archiveAndImport.worker-C8sNOq7a.js` -> temp backup file `/tmp/archive-*.zip`. | `handleDownloadCompleteZip` and the off-thread client export exist; the base build emits `archiveAndImport.worker-C8sNOq7a.js` (verified in a worktree). | Hold |
| 7 | Boot sweep call site | `sweepOrphanedOpfsTmpOnBoot` in `opfsStream.ts` called from `useStartupHydration.ts:254`. | The call is at line 254 on `f01423cc`. | Hold (base commit) |
| 8 | Boot sweep logging | `purgeOpfsTmp` logs an internal storage log, not a keeper toast. | `purgeOpfsTmp` returns counts and emits nothing; `sweepOrphanedOpfsTmpOnBoot` emits the `emitOpfsLog` line. | Break |
| 9 | Earlier defect reference | The 2026-12-19 Shape 30 defect `TAB-CLOSE-STALE-FALLBACK-1` was fixed in `6f139d13b`; its test is `src/storage/__tests__/tabCloseStaleFallback.test.ts`. | Commit `6f139d13b` is on `main` and its message matches; the test file exists. | Hold |
| 10 | Sample data counts | Backup used the Rabbit sample herd: 293 animals, 3 breedings; 327 records; OPFS database 528,384 B. | `buildFullPredefinedSampleSnapshot()` gives 293 Rabbit animals and 3 Rabbit breedings; 327 = 293 + 34 other sample records. | Hold |
| 11 | Index rows and docs-only change | Rows in `docs/README.md`, `docs/agent/README.md` and `docs/agent/LIVE_DOCS.txt`; "Docs only" with no `src/` change. | All three rows exist; commits `8cd3478c2` and `487a6a9b0` change only docs. | Hold |

## PART 2 — FOR AI / DEVELOPERS

- **Read:** `docs/agent/state/HALF-WRITE-2026-12-21.md`.
- **Tip checked:** `origin/main` `56bebf1c45713753eb4e6da32c3510b0d93403ec`; state page base `f01423cc952b70d9ecfe5b035ce5a3dd916fea0b`.
- **Counts:** 10 hold, 1 break.
- **Build check:** worktree build on `f01423cc` reproduced `dist/build.json` and the precache count.
- **Sample check:** `buildFullPredefinedSampleSnapshot()` reproduced 293 Rabbit animals and 3 Rabbit breedings.
- **Scope:** report-only; no source, test, gate, ceiling, prompt, release or deploy file changed; the state page is untouched.
