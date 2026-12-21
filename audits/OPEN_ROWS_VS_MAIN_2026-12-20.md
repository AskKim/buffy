# Open rows against `main` — audit, 2026-12-20

Nora (Buffy E), 2026-12-20 18:09 Central. A read-only audit of every `[TODO]` row in `AskKim/staging` `plans/` against `AskKim/A3-5` `origin/main` at `d62e597c1`, plus `AskKim/staging` at `63afec5b6`. One plan was left out because a chat was already working it: `workorder-unlanded-branches-2026-12-20.yaml`.

Why it exists: today five rows in that one plan were already done on `main`, because the rows were written from branches the Merge Train had quarantined. A quarantined branch is a parking spot, and its work often reaches `main` another way. This page asks the same question of every other plan: is the row still true?

**Second wave, 18:21 Central.** The eight rows that needed their findings pages read have now been settled, and the results are below. The headline: one closed, seven rewritten to the work still open, and two pages in the record say something the code contradicts.

## PART 1 — FOR HUMANS

The answer in one line: 60 open rows are real, 7 are already done and only need closing, and 9 need a decision from Kim or from a teammate before anyone works them.

## PART 2 — FOR AI / DEVELOPERS

### Already on `main`, needs its row closed, not a work order

All in `AskKim/staging` `plans/workorder-after-tag-tidy.yaml`:

| Row | Evidence on `main` |
| --- | --- |
| FIRST AFTER TAG — NETWORK-GAIN-LOSS-1-E | `bed0d2fd6`; `src/App.tsx:965` reads "No connection. Everything you save stays on this device."; test `offlineBanner.render.test.tsx:141` |
| PHASE A — docs/screenshots | `git ls-tree -r src docs/screenshots` is empty; removed by `06946595f` and `9ee721d12` |
| PHASE B — ICS title variants | `docs/agent/findings/ICS_TITLE_VARIANTS_2026-12-20.md` exists and is indexed in `docs/README.md:25` |
| PHASE B — import receipt total | `6537ff7a0` / `69c55e53b`; `src/components/ExternalImporterPanel.tsx:82` |
| PHASE B — EMPTY-STATES-1 | `ca9c528ab`; `ShowsScreen.tsx:740`; the dead "No Master Task List chores" string is gone |
| PHASE B — TAP-TARGETS-44-1 | `6608b8148`; `docs/agent/state/TAP-TARGETS-44-2026-12-20.md` says "Controls left under 44 px: none." (but see the correction below) |
| PHASE B — BREED-PICKER-SR-1 | `0aefaf8ee`; `docs/agent/state/BREED-PICKER-SR-2026-12-20.md` |

All seven were re-checked on `origin/main` `cc6ec31d0` before closing, and all seven now say `[DONE]` with evidence (`AskKim/staging` `bca3715`).

### Closed on the second wave

ERROR-WORDS-1: all 29 FAIL messages from `ERROR_MESSAGES_2026-12-15.md` are fixed on `main`. The row is `[DONE]` (`AskKim/staging` `ee17432`).

### Rewritten to the work still open

Each of these still says `[TODO]`, and its text now names only what is left:

- CSV-IMPORT-CLICKS-1: two wording edits and one owner decision on the current-versus-incoming default.
- FIRST-IMPORT-COPY-1: the starter notice (`useExternalImporterBindings.tsx:219`), HerdBoss at `GettingStartedScreen.tsx:624`, the Herd Lifecycle heading, and plain Merge and Restore sentences.
- PHONE-WIDTH-PEDIGREE-1: the 390 subject picker, the print toolbar's `min-h-[38px]` buttons at `PreviewToolbar.tsx:92-298`, and one fit-on-open decision.
- ZOOM-REFLOW-390-1: two selects at 200%, then the two preview zooms from the 2026-12-15 page.
- EVERY-SCREEN-CLIPS-1: the 390 subject picker, and the `truncate` lines in `ConsoleWorkspaceTabs.tsx:73-79`, `HomeSpeciesScreen.tsx:758` and `SpeciesBreedingsBlock.tsx:71`.
- ICS-IMPORT-FIXES-1: the unknown-animal and out-of-window lists, milestone edit and toggle, the clear-overdue wording and loop, and the skip for already-imported breedings.
- NEW-KEEPER-WALK-12-17-1: the starter notice, Merge versus Restore wording, the preview and receipt sentences, and the `Settings -> ... -> Open Import/Export` hint at `backupArchive.ts:388`.

### Two pages that say more than they measured

This is the finding worth keeping, because both look clean and both are wrong:

1. `AskKim/A3-5` `docs/agent/findings/ZOOM_REFLOW_2026-12-20.md` says the Pedigree at 100% is an unchanged two-column tree. The code stacks the tree below 640 px (`resolveStackedTreeLayout`, `src/domain/pedigree/pedigreeTypes.ts:88-92`), and that is what runs at 390. Commit `4329b1817`.
2. `AskKim/A3-5` `docs/agent/state/TAP-TARGETS-44-2026-12-20.md:29` says "Controls left under 44 px: none." It did not measure the print dialogs, and the print toolbar still carries `min-h-[38px]` buttons at `PreviewToolbar.tsx:92-298`.

A chat is correcting both with a dated note that keeps the original sentence and adds the evidence. The lesson is small and useful: a clean result is only clean for the scope that was measured, and the page should say what the scope was.

### Needs a decision before work

| Row | Whose decision |
| --- | --- |
| `workorder-after-tag-tidy` START GATE | Kim: no tag exists on `origin`, so no after-tag row starts |
| `workorder-windows-installer` PHASE 2 four rows, and PHASE 3 network and hardware | Kim's word only, per the row text |
| `workorder-durable-backup-now-1` D2 | Kim, after the tag |
| `workorder-android-sign-in-return` A16 row | Kim's Galaxy A16 |
| `workorder-network-gain-loss-1` physical Chrome recheck | a physical Android device |
| `workorder-spaghetti-shape-residuals` W1 | Buffy's go-ahead; queue row `decision-w1-store-split` is still in `src/domain/humanAttentionRegister.ts:364` |
| `workorder-agent-struggle-ledger` C2 | Bea deferred it to alpha.4 |

### Real work, still open, worth a work order

- Small and well scoped, all in `workorder-after-tag-tidy` and all behind the tag gate: OFFLINE-2-GUARD-WORDS-1 (one sentence in `public/boot/guard.js` before "Reload Clean App" at line 261), PHOTO-GALLERY-DIM-1 (`AnimalPhotoGallery.tsx:386` still shows a generic decode message), TWO-TABS-ASLEEP-1 (no asleep-tab test), DOC-REACHABILITY-1, and the rest of ZOOM-REFLOW-200-400-1.
- `handoff-opfs-sahpool-hardening` S3, S5, S6: no `sqliteOpfsVfsAdapter.ts`, no `verify-syntax-floor.ts`, no snapshot-as-interchange text.
- `handoff-v4-barrel-and-import-cleanup` B1 to B7: no `@utils` alias, 360 relative `../utils/` hits, 37 cross-boundary hits, and the barrel and protocol-split files are absent.
- `handoff-v4-engine-extraction` M0 to M6, `handoff-v4-package-shell-and-gate-split` P3 and `handoff-v4-boot-lock-shims-and-cutover` C4: all real, all waiting on the engine repo, which does not exist yet.
- `handoff-v4-post-extraction-launch-readiness` X1 to X7: need the engine and starter repos.
- `workorder-mvp-transfer-importers-and-photos` T1, T2, T3, `workorder-test-signals-and-fixtures` D1, `workorder-unreachable-screens` V1: wait for alpha.3.

## What to do with this page

`AskKim/staging` `plans/` is the record, and this page is a reading of it at one moment. When a row closes, the plan file changes and this page ages. Re-run the question before taking a row from an older plan file: open the row's files on current `origin/main` and see whether the change is already there.
