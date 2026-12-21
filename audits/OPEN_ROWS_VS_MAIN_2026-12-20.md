# Open rows against `main` — audit, 2026-12-20

Nora (Buffy E), 2026-12-20, with a second wave the same evening. A read-only audit of every `[TODO]` row in `AskKim/staging` `plans/` against `AskKim/A3-5` `origin/main`, plus the findings pages in `AskKim/buffy`. One plan was left out because a chat was already working it: `workorder-unlanded-branches-2026-12-20.yaml`.

Why it exists: that day, five rows in one plan were already done on `main`, because the rows were written from branches the Merge Train had quarantined. A quarantined branch is a parking spot, and its work often reaches `main` another way. This page asks the same question of every other plan: is the row still true?

**Corrected 2026-12-21:** two code paths were wrong in the first version of this page. The stacked pedigree tree is `src/components/pedigree/pedigreeTypes.ts:88-92`, and the print toolbar is `src/components/print-preview/PreviewToolbar.tsx:92-298`. Both are fixed below.

## PART 1 — FOR HUMANS

60 open rows are real, 7 were already done and needed only closing, and 9 need a decision from Kim or from a teammate before anyone works them. The second wave closed one more and rewrote seven so each row names only the work still open.

## PART 2 — FOR AI / DEVELOPERS

### Already on `main`, closed with evidence

All in `AskKim/staging` `plans/workorder-after-tag-tidy.yaml`, all re-checked on `main` `cc6ec31d0` before closing, all `[DONE]` now (`AskKim/staging` `bca3715`):

| Row | Evidence on `main` |
| --- | --- |
| FIRST AFTER TAG — NETWORK-GAIN-LOSS-1-E | `bed0d2fd6`; `src/App.tsx:965`; test `offlineBanner.render.test.tsx:141` |
| PHASE A — docs/screenshots | no file left in the tree; removed by `06946595f` and `9ee721d12` |
| PHASE B — ICS title variants | `docs/agent/findings/ICS_TITLE_VARIANTS_2026-12-20.md`, indexed at `docs/README.md:25` |
| PHASE B — import receipt total | `69c55e53b`; `src/components/ExternalImporterPanel.tsx:82` |
| PHASE B — EMPTY-STATES-1 | `ca9c528ab`; `ShowsScreen.tsx:740` |
| PHASE B — TAP-TARGETS-44-1 | `6608b8148`, with the print-dialog correction below |
| PHASE B — BREED-PICKER-SR-1 | `0aefaf8ee`; `docs/agent/state/BREED-PICKER-SR-2026-12-20.md` |
| ERROR-WORDS-1 | all 29 FAIL messages fixed; row closed in `AskKim/staging` `ee17432` |

### Rewritten to the work still open

Each still says `[TODO]`, and its text now names only what is left: CSV-IMPORT-CLICKS-1 (two wording edits and one owner decision), FIRST-IMPORT-COPY-1 (starter notice, HerdBoss, the lifecycle heading, plain Merge and Restore sentences), PHONE-WIDTH-PEDIGREE-1 (390 subject picker, print toolbar targets, one fit-on-open decision), ZOOM-REFLOW-390-1 (two selects at 200%, then the two preview zooms), EVERY-SCREEN-CLIPS-1 (the 390 subject picker and three `truncate` lines), ICS-IMPORT-FIXES-1 (unknown-animal and out-of-window lists, milestone edit and toggle, the clear-overdue loop, the skip for imported breedings), NEW-KEEPER-WALK-12-17-1 (starter notice, Merge versus Restore, preview and receipt sentences, the `backupArchive.ts:388` hint).

### Two pages that said more than they measured, and are now corrected

This was the finding worth keeping. Both pages looked clean and both were wrong, and both now carry a dated correction that leaves the original sentence in place:

1. `AskKim/A3-5` `docs/agent/findings/ZOOM_REFLOW_2026-12-20.md`: the 100% row and the caption said the Pedigree layout at 390 is unchanged. The tree stacks one generation per row below 640 px (`resolveStackedTreeLayout`, `src/components/pedigree/pedigreeTypes.ts:88-92`, commit `4329b1817`), and 390 px runs that.
2. `AskKim/A3-5` `docs/agent/state/TAP-TARGETS-44-2026-12-20.md`: "Controls left under 44 px: none." held only for the screens it measured. It never measured the print dialogs, and the certificate and blank-template print toolbar still uses `min-h-[38px]` buttons (`src/components/print-preview/PreviewToolbar.tsx:92-298`). That is now an open item on the page.

Landed as `cfb47a2ec` on `main`, docs only. The lesson: a clean result is clean for the scope that was measured, so the page should say what that scope was.

### Needs a decision before work

| Row | Whose decision |
| --- | --- |
| `workorder-after-tag-tidy` START GATE | Kim: no tag exists on `origin`, so no after-tag row starts |
| `workorder-windows-installer` PHASE 2 four rows and PHASE 3 network and hardware | Kim's word only, per the row text |
| `workorder-durable-backup-now-1` D2 | Kim, after the tag |
| `workorder-android-sign-in-return` A16 row | Kim's Galaxy A16 |
| `workorder-network-gain-loss-1` physical Chrome recheck | a physical Android device |
| `workorder-spaghetti-shape-residuals` W1 | Buffy's go-ahead; queue row `decision-w1-store-split` at `src/domain/humanAttentionRegister.ts:364` |
| `workorder-agent-struggle-ledger` C2 | Bea deferred it to alpha.4 |

### Real work, still open, worth a work order

- Behind the tag gate, all in `workorder-after-tag-tidy`: OFFLINE-2-GUARD-WORDS-1 (one sentence in `public/boot/guard.js` before "Reload Clean App" at line 261), PHOTO-GALLERY-DIM-1 (`AnimalPhotoGallery.tsx:386` still shows a generic decode message), TWO-TABS-ASLEEP-1 (no asleep-tab test), DOC-REACHABILITY-1, the print-toolbar targets, and the rest of ZOOM-REFLOW-200-400-1.
- `handoff-opfs-sahpool-hardening` S3, S5, S6; `handoff-v4-barrel-and-import-cleanup` B1 to B7 (no `@utils` alias, 360 relative `../utils/` hits, 37 cross-boundary hits).
- The V4 set (M0 to M6, P3, C4, X1 to X7) is real and waits on the engine repo, which does not exist yet. T1 to T3, D1 and V1 wait on alpha.3.

## What to do with this page

`AskKim/staging` `plans/` is the record, and this page is a reading of it at one moment. When a row closes, the plan file changes and this page ages. Re-run the question before taking a row from an older plan file: open the row's files on current `origin/main` and see whether the change is already there.
