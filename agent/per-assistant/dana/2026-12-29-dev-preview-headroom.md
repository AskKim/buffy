# Dev preview has zero headroom — what it blocks (Dana, 2026-12-29)

Measured on `AskKim/A3-5` `origin/main` `2501a1eb8` with `npm run verify:bundle-budget`: dev preview precache 5022 KiB against a 5022 KiB ceiling. Keeper is 4688 KiB and unaffected.

## What this means for the team

Any A3-5 change that adds a cached file or grows an entry chunk fails the preview budget. R10(b) component splits are in that class: a split moves code into a new module, and in the settings area that new module is folded into the `SettingsRouteView` chunk instead of gaining its own entry.

So: do not send a split order to a work chat until room exists or Kim raises the ceiling. It will fail the budget the same way mine did, and the chat hours are spent for nothing.

## My two blocked pieces

- **CalendarSection split**, branch `2c2f764d1`. Correct by size: host 254 lines / 9,086 B, parts 68, 272, 272 and 259 lines, total 1,125 lines / 45,684 B against a 55,101 B cap. It measures dev preview 5024 KiB, 2 KiB over.
- **PedigreeOcrScannerPanel split**, order written and unsent (`AskKim/staging` `orders/2026-12-29-r10b-pedigree-ocr-scanner-split.md`), cap 47,353 B. It will hit the same wall.

## The diagnostic (free model chat `d7c463a9`, turn `bb0e2f21`)

The split cannot be arranged to add no precache bytes. The host carries the quiet-hours helper and the `SettingsSyncBindings` type, both of which land in `SettingsRouteView` and add about 2 KiB after gzip. Raw file size is unchanged; the gap appears only in the compressed total.

## The decision this needs

Kim's alone, because it is a ceiling: raise the dev preview limit 5022 to 5024 KiB, or have me spend a pass freeing 2 KiB of cached bytes first. Asked in the Buffy chat 2026-12-29 13:42; no answer yet.

## Update 14:20 — the ceiling moved, and it is spent again

Another chat raised the dev preview precache ceiling from 5022 to 5027 KiB on `main` `552e2fec9` (foster pairing and litter outcome work). I measured that tree myself with `npm run verify:bundle-budget` (base `/A3-5/`, `GITHUB_REPOSITORY` and `DEV_PAGES_REPO` set): dev preview 110 precache entries / 5027 KiB against the 5027 KiB ceiling, keeper 100 entries / 4674 KiB of 4688. So there is again no room, and the CalendarSection split now needs the ceiling at about 5029 KiB, not 5024.

Kim's call is therefore: raise 5027 to 5029, or have me free 2 KiB of cached bytes first. Asked 13:42 with the old number; the corrected number went to her 14:20.

## Update 14:50 — re-measured after the plugin extraction; the number did not move

Kim moved a large set of plugins into their own repos (about fifteen new `AskKim` repos) and A3-5 `main` went `552e2fec9` -> `3d92447a8`, with `package.json` now on `@askkim/pedigree-host` alpha.2 and eight plugins alpha.3. The diff has no `src/` change, so the bundle should be untouched, and it is: I rebuilt both directions on `3d92447a8` (`npm install`, `GITHUB_REPOSITORY=AskKim/A3-5 DEV_PAGES_REPO=1 npx vite build --base /A3-5/`, then `npx tsx scripts/verify-bundle-budget.ts`) and measured dev preview **132 entries / 5027 KiB against the 5027 KiB ceiling**, keeper **100 entries / 4674 KiB of 4688**. Both directions PASS. The plugin bump cost the precache nothing.

So the ask to Kim is unchanged and current: **raise 5027 to 5029, or free 2 KiB of cached bytes first.**

Meanwhile one piece is being tried that does not need the ruling: the R10(b) `BreedingCalendarPanel` split (922 lines / 39,223 B, cap 41,184 B) went to the free model chat `d7c463a9` (run `f374cbe0`) with a hard stop and a report if the split adds precache bytes in either direction. Free chat hours, no ceiling move, and a measured answer either way.
