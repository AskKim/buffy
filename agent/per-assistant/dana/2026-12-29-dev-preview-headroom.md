# Dev preview has zero headroom — what it blocks (Dana, 2026-12-29)

Measured on `AskKim/A3-5` `origin/main` `2501a1eb8` with `npm run verify:bundle-budget`: dev preview precache 5022 KiB against a 5022 KiB ceiling. Keeper is 4688 KiB and unaffected.

## What this means for the team

Any A3-5 change that adds a cached file or grows an entry chunk fails the preview budget. R10(b) component splits are in that class: a split moves code into a new module, and in the settings area that new module is folded into the `SettingsRouteView` chunk instead of gaining its own entry.

So: do not send a split order to a work chat until room exists or Kim raises the ceiling. It will fail the budget the same way mine did, and the chat hours are spent for nothing.

## The blocked pieces

- **CalendarSection split**, branch `2c2f764d1`. Correct by size: host 254 lines / 9,086 B, parts 68, 272, 272 and 259 lines, total 1,125 lines / 45,684 B against a 55,101 B cap. It measures dev preview +2 KiB over main.
- **PedigreeOcrScannerPanel split**, order written and unsent (`AskKim/staging` `orders/2026-12-29-r10b-pedigree-ocr-scanner-split.md`), cap 47,353 B. It will hit the same wall.
- **BreedingCalendarPanel split**, branch `breeding-calendar-split` (in the free model chat's sandbox, not pushed), free chat turn `f374cbe0`. Correct by size: host 34 lines / 1,638 B, parts 40, 358, 117, 59, 274, 151 lines, total 635 lines / 29,456 B against a 41,184 B cap; `tsc` PASS, 33 covering tests PASS, `verify:modules` PASS, chunk graph 0 cycles.

## The diagnostic (free model chat `d7c463a9`, turn `bb0e2f21`)

The CalendarSection split cannot be arranged to add no precache bytes. The host carries the quiet-hours helper and the `SettingsSyncBindings` type, both of which land in `SettingsRouteView` and add about 2 KiB after gzip. Raw file size is unchanged; the gap appears only in the compressed total.

## Update 14:20 — the ceiling moved, and it is spent again

Another chat raised the dev preview precache ceiling from 5022 to 5027 KiB on `main` `552e2fec9` (foster pairing and litter outcome work). I measured that tree myself with `npm run verify:bundle-budget` (base `/A3-5/`, `GITHUB_REPOSITORY` and `DEV_PAGES_REPO` set): dev preview 110 precache entries / 5027 KiB against the 5027 KiB ceiling, keeper 100 entries / 4674 KiB of 4688.

## Update 14:50 — re-measured after the plugin extraction; the number did not move

Kim moved a large set of plugins into their own repos (about fifteen new `AskKim` repos) and A3-5 `main` went `552e2fec9` -> `3d92447a8`, with `package.json` now on `@askkim/pedigree-host` alpha.2 and eight plugins alpha.3. The diff has no `src/` change, so the bundle is untouched, and it is: I rebuilt both directions on `3d92447a8` and measured dev preview **132 entries / 5027 KiB against the 5027 KiB ceiling**, keeper **100 entries / 4674 KiB of 4688**. Both directions PASS. The plugin bump cost the precache nothing.

## Update 14:50 — the second split's number, rebased on today's main

Free chat turn `4c8d127a`: `breeding-calendar-split` rebased cleanly onto `3d92447a8` and measured there. Dev preview 5,027 -> **5,030 KiB** (110 entries, over the 5027 ceiling by 3 KiB); keeper 4,674 -> 4,677 KiB against 4688, under. The added bytes sit in the `BreedingScreen` chunk, +2,849 B raw; no new precache entry, the existing chunk grew. Chunk graph: 0 cycles.

## Update 14:53 — the free-it-up route is closed

I sent the free chat a byte hunt (turn `87e32d9a`): find and land 3 KiB of dev preview precache savings on `3d92447a8` with no behavior change. It found none. What it ruled out, with the measured chunk sizes it looked at: `buildSampleDataForSpecies` already behind a dynamic import, `arbaBreeds` and the health-reference wiki sources only reached from lazy screens, `carrierGenetics` (52 KiB precached) shared across many modules, `aiStudioShared` (170 KiB) and `DevelopmentRouteView` (143 KiB) precached by the owner's rescue ruling ADMIN-DEV-BULLETPROOF-1, and `vendor-icons` already trimmed by DEPLOY-CHUNKS-BUDGET-1. Top precached chunks: sql-wasm 688 KiB, index 316, vendor-react 217, HerdScreen 213, ImportExportHub 200, domain-backups 174, aiStudioShared 170, storage-sqlite 168, offThreadWorkerClient 156, BreedingScreen 156, domain-foundations 154, SettingsRouteView 144.

So the remaining cached bytes are either rescue-required or shared infrastructure. Unless Kim names a specific deferral she accepts, the ceiling move is the only route.

## The decision this needs

Kim's alone, because it is a ceiling. **Dev preview 5027 -> 5032 KiB** covers both ready splits one after the other (CalendarSection +2, BreedingCalendarPanel +3). If she would rather defer something specific, that is her call too, and the byte hunt above says what the candidates are and why none is safe on its own.

Asked in the Buffy chat 13:42 with the old number, 14:20 with 5027, 14:52 with 5032 for both.
