# Code review chunks — how to split A3-5 for cleanup reviews

Casey, 2026-12-19. All numbers measured on `origin/main` `e8a5b9dbd` with `git ls-tree -r -l`.

Kim's ask: the code base is too big to review in one go, so break it into chunks for
optimization-type reviews. The lens: common code optimization, token cost, deduplication,
broken links, unnecessary files, and a lot of tests to remove.

This page is the chunking plan. It does not review anything.

## The size we are dealing with

- 4,595 files, 302.8 MB in the working tree.
- `docs/` 2,362 files, 263 MB. Of that, `docs/agent/state` images are 140.1 MB, `docs/screenshots`
  86.2 MB, and `docs/agent/findings` images 26.5 MB. Text in `docs/agent` is only 2.21 MB.
- `src/` 1,654 files, 20.4 MB. 885 of those files are tests (9.9 MB): domain 261, components 258,
  storage 127, hooks 116, app 48, engine 33, utils 20, features 9, native 5, `src/__tests__` 3.
- `scripts/` 176 files, 1.94 MB. `prompts/` 126 files, 0.87 MB. `public/` + `out/` + `scratch/`
  78 files, 14.1 MB. Wrappers 75 files, 0.9 MB. `.github/` 62 files, 0.4 MB.
- 95 groups of byte-identical files: 124 extra copies, 11.2 MB. Most are screenshots.

So 84% of the bytes are images, and 54% of the source files are tests.

## What a chunk has to be

- One boundary an agent can write down without arguing: a folder, or a named set of folders.
- Small enough for one review pass in one chat: aim for under about 400 files and 5 MB of text,
  except the image chunks, which are counted in folders.
- Its findings stand alone: judging a row in one chunk never needs another chunk's results.
- Read-only. A review names candidates with evidence. Fixes are separate small work orders
  after Kim picks from the findings.

## The chunks

### Application code (`src/`)

| Id | Boundary | Files | Tests | Size | Why the cut is here |
| --- | --- | --- | --- | --- | --- |
| R1 | `src/domain/` | 439 | 261 | 5.30 MB | The rules and data shapes; the biggest single test pile. |
| R2 | `src/storage/` | 176 | 127 | 2.35 MB | Save, load, backup parsing; its own test pile. |
| R3 | `src/hooks/` | 187 | 116 | 2.03 MB | State wiring for the screens. |
| R4 | `src/components/__tests__/` | 253 | 253 | 3.35 MB | All screen tests in one place; the one chunk to judge which tests earn their keep. |
| R5 | `src/components/` root screen files (the 117 non-test files at the top of the folder, e.g. `BenchScreen.tsx`, `HerdScreen.tsx`, `AnimalEditorModal.tsx`, `GrowthAndSurvivalLab.tsx`, `StorageStressPage.tsx`) | 117 | 0 | 2.45 MB | The big screens, each one large on its own. |
| R6 | `src/components/` feature folders (22 folders: herd, hub, settings-sync, speciesDashboard, breeding, feed-ledger, development, external-importer, client-crm, judge, pedigree, diagnostics, print-preview, economics, animalEditor, routes, facility, dev, routeViews, bench, calendar, importExport) | 201 | 5 | 2.4 MB | Screen pieces a screen owns. |
| R7 | `src/app/` plus the shell: `src/App.tsx`, `src/main.tsx`, `src/sw.ts`, `src/index.css`, `src/virtualModules.d.ts` | 121 | 48 | 0.85 MB | The frame the app boots from. |
| R8 | `src/engine/` + `src/features/` + `src/utils/` + `src/native/` | 156 | 67 | 1.57 MB | Shared helpers and the engine piece. |

### Tooling and surroundings

| Id | Boundary | Files | Size | Notes |
| --- | --- | --- | --- | --- |
| T1 | `scripts/` root files | 144 | 1.67 MB | Checks, generators, gates; the helper library is T2. |
| T2 | `scripts/lib/` + `scripts/fixtures/` | 32 | 0.27 MB | |
| T3 | `.github/` + `.githooks/` + the `scripts` block of `package.json` | 66 | 0.40 MB | Workflows, gates, command names. |
| T4 | Wrappers: `android-wrapper/`, `desktop-wrapper/`, `apple-wrapper/`, `fastlane/` | 75 | 0.90 MB | |
| T5 | `prompts/` + `KNOWLEDGE_BASE.md` | 127 | 1.0 MB | `prompts/` holds two old master prompts (`master_system_prompt_old_v1.md`, `_old_v2.md`). |
| T6 | `public/` + `out/` + `scratch/` | 78 | 14.1 MB | `public/ocr` 7.0 MB in 3 files, `out/rt-export.json` 5.07 MB in 1 file, `scratch/bulk-3000.csv` 0.46 MB. |

### Docs inside A3-5

| Id | Boundary | Files | Size | Notes |
| --- | --- | --- | --- | --- |
| D1 | `docs/screenshots/` | 731 images | 86.2 MB | Screenshot folders by walk and date. |
| D2 | `docs/agent/state/` image folders | 1,220 images | 140.1 MB | The biggest single block in the repo. |
| D3 | `docs/agent/findings/` images | 207 images | 26.5 MB | Plus 9 text pages. |
| D4 | The text agents read: `docs/agent/rules/` 40, `team/` 24, `state/` 14, `findings/` 9, `platforms/` 8, root 6 | 101 md | 2.21 MB | This is token cost, not disk: what a new agent must read to boot, and how much of it repeats. |
| D5 | App-side docs: `docs/app/` 14 md, `docs/knowledge/`, `docs/decisions/`, `docs/fixtures/` | 66 | 5.2 MB | `docs/fixtures` is 4.66 MB of sample data. |
| D6 | Repo root files | 38 | 0.94 MB | Includes `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `FREEBUFF.md`, `.clinerules`, `.roorules`, `.windsurfrules`, `.aider.conf.yml`, `EXTRACTION_INVENTORY.md`, `MODELS.md`, `ROADMAP.md`, `CHANGELOG.md`. |

Out of scope for these chunks: `AskKim/buffy`, `AskKim/staging`, the private repos, and the live
repo's deploy files.

## What each review looks for

The same six questions on every chunk:

1. **Duplicates.** Same logic in two or more places that should be one. Near copies count.
2. **Unused files.** Nothing imports them and nothing reads them.
3. **Broken links.** Paths, names or commands inside the chunk that no longer exist.
4. **Tests.** How many there are; which prove a fact; which only prove a file or name exists;
   which are copies of each other. List candidates to remove or merge.
5. **Token cost.** What an agent must read to work in this area, and how much of that repeats
   another page.
6. **Leftovers.** Old versions, scratch data, build output, backups.

## The findings format

One page per chunk: `AskKim/buffy` `audits/code-review/CHUNK-<id>.md`.

Each page is a table with these columns:

| Path or pattern | Issue type | Evidence | Size or token saved | Risk | Proposed action |
| --- | --- | --- | --- | --- | --- |

End the page with the three highest-value cuts. No edits in the review pass.

## Suggested order for the first pass

1. **T6 and D1 to D3, the images.** 253 MB of the 302.8 MB sits in four blocks. The 95 exact
   duplicate groups alone are 11.2 MB of copies.
2. **R4, the screen tests.** 253 files in one folder, the biggest test block, and where the
   removal candidates are easiest to judge.
3. **D4, the text agents read.** The biggest token cost in the repo.
4. **R1 to R3 and R5 to R8**, one chunk per review.
5. **T1 to T5, D5, D6**, one chunk per review.
