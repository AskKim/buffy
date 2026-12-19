# Stale fact check — `docs/agent/rules/MEASURING.md`

Shape 2. Dana, 2026-12-19 4:00pm Central.

Base: `AskKim/A3-5` `origin/main` at `c741f77f0`. Files read: `docs/agent/rules/MEASURING.md`,
`scripts/measure.ts`, `scripts/chunk-budget.json`, `scripts/verify-chunk-graph.ts`,
`scripts/verify-bundle-budget.ts`, `scripts/verify-hidden-builds.ts`, `docs/agent/memory-map/seed.mjs`,
`src/app/moduleHiderIds.ts`, `package.json`, `.github/workflows/ci.yml`.

The page says of its own table: "a difference between the two means one of them is stale"
(`MEASURING.md:39`, about `npm run measure -- --all`). So each row and each count was checked
against the script or the file it names.

## What still matches

- **All eight commands run.** `package.json` has `measure`, `verify:chunks`, `verify:bundle-budget`,
  `verify:audit-budget`, `verify:coverage`, `verify:hidden-boot`, `verify:hidden-builds`, `build` and
  `build:audit`. No row names a missing script.
- **The table is the script's table.** `scripts/measure.ts:47-119` holds eight rows in the same order
  and with the same titles as the page: `keeper-entry-chunk`, `boot`, `precache`, `static-edges`,
  `dev-preview`, `all-modules-total`, `test-count`, `heap`. No row is on one side and not the other.
- **Every "Lands in" key exists.** `scripts/chunk-budget.json` has `largestChunkKiB`,
  `boot.maxChunks`, `boot.maxKiB`, `precacheEntries`, `precacheKiB`, `staticEdges`, `chunkCount`,
  `devPreview` and `auditBuild.{totalJsKiB, releaseTotalJsKiB, chunkCount, largestChunkKiB}`.
- **Rule 4, the print order, is right.** `verify-bundle-budget.ts:77-83` runs `dev-preview` first and
  `keeper` second, and `verify-chunk-graph.ts:546` prints `dev preview budget —` as the ceiling, so
  the first `budget —` line (`verify-chunk-graph.ts:681`) is the dev-preview build and the next is
  the keeper build.
- **"28 modules at rest (27 explicit hidden module ids plus `admin`)"** (`MEASURING.md:56`) is right.
  `MODULE_STATUS` in `src/app/moduleHiderIds.ts` holds 27 rows with the `HIDDEN` word, and `admin`
  (`moduleHiderIds.ts:163`) is a compiled word that is `HIDDEN` in a keeper build, so a keeper build
  hides 28.
- **"(three scenarios)"** for `verify:hidden-builds` is right: `SCENARIOS` in
  `verify-hidden-builds.ts:56-77` holds `live-screens`, `all-content` and `stub-shapes`.
- **It runs in CI after `npm run build`.** `.github/workflows/ci.yml:403` builds, and `ci.yml:409`
  runs `verify:hidden-boot`; the keeper build at base `/` is the one that step reads.
- **`--list`, `--all` and `--headroom`** all exist (`scripts/measure.ts:127`, `:136`, `:163`).

## The one break

`MEASURING.md:51` gives the heap command with the build in front of it:

```
npm run build && node docs/agent/memory-map/measure.mjs 390
npm run build && node docs/agent/memory-map/measure.mjs 1280
```

`scripts/measure.ts:115` gives the same row without it:

```
command: 'node docs/agent/memory-map/measure.mjs 390\nnode docs/agent/memory-map/measure.mjs 1280',
```

The page is right and the script is the stale half. `docs/agent/memory-map/seed.mjs:70-72` throws
`dist/ is missing — run `npm run build` (keeper, base /) before the memory map` when `dist/index.html`
is absent, so the command `npm run measure -- heap` prints fails on a clean checkout. The page's own
PART 1 rule 1 ("one command per number") is why this matters: a reader who takes the printed command
gets an error where the page promises a number. `MEASURING.md:160` also prints the clean-state form
with `npm run build` in it, so the page is consistent with itself.

Fix: add `npm run build && ` to both lines of the `heap` row's `command` in `scripts/measure.ts:115`.
Code, not docs, and `AskKim/A3-5` is protected, so this is a packet or a chat's job, not mine. No page
edited here.

## Not checked

- No number was measured. This shape checks that a command is right, not what it prints. Nothing was
  built: `node_modules` is not installed in my read-only copy and a build is not a safe job.
