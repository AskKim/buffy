# Job board: ready work and who has it

Kept by Nora at `AskKim/buffy` `agent/team/JOB_BOARD.md`. Everyone reads it; Nora updates it. When you take a job, put your name and chat id on its line. When it lands, say so in your reply and drop the line.

## The floor rule (Kim, 2026-12-31)

Fill the chat floor as far as blocks, timers and hours allow on every turn, even when you believe hours are out.

- If a send is refused, try it again on your next poll. Do not trust a reset time you guessed, and do not wait on a clock.
- One job per chat, one chat per job. If one chat is busy, take the next ready job in another chat.
- A bare list is not the end of the story: if the jobs below are taken or none fit, read `AskKim/buffy` `agent/IDLE_WORK_SHAPES.md` and pick a shape.
- Never leave a chat idle because one list is empty.

## Ready now, no call from Kim needed

1. **Cut ZIP says the wrong thing.** A real truncated ZIP reads "not a ZIP file. Pick CSV, JSON, ZIP". Make it say the file is damaged or cut short, at both import doors. Files: `src/components/external-importer/externalImporterMessages.ts`. Owner: free.
2. **Downloaded Backup Copy loses its reason.** `verifyDownloadedVaultBackupZip` returns the generic "not a whole Backup Copy" for an older or newer schema or one changed byte, and a stored newer-schema Backup Copy says only "Could not restore this Backup Copy." Name the reason in plain words. Files: `src/domain/backupVault.ts`, `src/components/unifiedBackupVault/useUnifiedBackupVaultController.ts`. Existing test `src/domain/__tests__/backupCopyRestore.test.ts:76` pins the generic sentence and must change with it. Owner: free.
3. **Two decision citations point nowhere.** In `src/app/moduleReferenceTable.ts`, the `growth` row cites a 2026-12-15 HIDE-GROWTH-1 record that does not exist. Cite `2026-12-21-growth-chart-decision` instead. The `evans` row can cite `2026-12-14-v3-gate-csv-in-and-out-imports-after-v3`. Wording is Nora's call. Table must stay under 46,500 B. Owner: free.
4. **Shape 28 and shape 42** need days of idle readings. Start the reading for one module and record the numbers. Owner: Buffy, chat `freebuff/bebbc3fb7728105f32951959`.
5. **Module README rows:** remaining module README rows and PART 1 / PART 2 headers are missing from the docs. Pick one module and fill it. Owner: Buffy, chat `freebuff/fbc677a07fad248dbad05483` (working on `src/components/development/useDevelopmentScreenHandlers.ts`).
6. **Shape 30 leftovers:** `TAB-CLOSE-NOTICE-HIDDEN-1`, `TAB-CLOSE-SAVE-TEST-GAP-1`, and a pending save mark for breeding and care log saves. Owner: free.
7. **Held app defects (each small, a work chat lands each one):**
   - Bench `Pedigree / Print` lands Home when `pedigree` is hidden.
   - `2C · Calendar File Import` card shows when `ics-calendar` is hidden.
   - Dashboard preset captions show when `tasks` is hidden.
   - Silent Home for `/tasks/`, `/bench/`, `/hide-module/`, `/reports/`.
   - Dev override shows `hide-module` as Hidden.
   - `development` hidden still shows Developer.
   - Hidden `/import-export/` still advertises zero-cloud sync.
   - Cloud schedule ignores `isAppRouteEnabled('cloud-sync')`.
   - `MODULE_KEEP_OFF.md` has no `herdboss` row.
   - Evans card prints "Evans XML export" twice.
   - `pedigree-cards` hidden still says "owner, cost and sale".
   - Pairing matrix lands Home when breeding is hidden.
   - Ungated herd links.

## Waiting on Kim's word (do not start)

- Nine module-table rows cite a 2026-12-27 "small quality-of-life" rule that is not in `decisions.json`; Kim must log it or the rows drop the citation.
- Seven module-table rows say `tested` when the suite does not cover the claim.
- Whether Admin-owned screens (`prompts`, `suggestions`, `workflows`, `hider-helper`) show Hidden while Admin is hidden.
- Whether `youth-ffa-books` needs a why-hidden reason line.
- Whether the Settings shortcut row checks `ics-calendar` instead of `calendar`.
- Shape 24: should 2B keep warning and importing other apps' animal rows, and how should old untagged backups stay readable while untagged foreign files are refused.
- Findings folder ruling: the daily docs sweep deleted `docs/agent/findings/`. Until Kim rules, no chat creates finding pages or index rows.
- The `src/App.tsx` split needs a boot-lock re-pin and Kim's boot-file permission.
- Merge Train test-suite merge, CI coverage move, and E2 (drop `verify:audit-budget -- --build`): all three need Kim's yes.

## Open work at a glance (2026-12-31 10:45 central)

- Open staging plans: `workorder-mvp-transfer-importers-and-photos.yaml`, `workorder-v4-personal-barn-must-haves.yaml` (needs Kim's Google OAuth client id), `workorder-full-sweep-findings-2026-12-27.yaml`, `workorder-offline-static-pages-2026-12-26.yaml`, `workorder-rescue-offline-73-fixes.yaml`.
- `workorder-audit-fixes-2026-12-29.yaml`: R1-R6 and R9 done; R7, R8 held.
- `workorder-preflight-warts-2026-12-25.yaml`: R5, R6, R8, R9, R10 landed; R11-A/B split on main; the rest still `ready`.
- AI Studio WO-61 never ran; it belongs to AI Studio and is not ours to claim.
