# Plugin candidates from what the app shows today

Date: 2026-12-20, written by Bea, from a question Kim asked: ignoring hidden or disabled modules, how many plugins would A3-5 likely have if what is visible now became plugins.

Source of the count: `src/app/moduleHiderIds.ts` in A3-5 `main` at `4c7b2a1e08` (`CONTENT_MODULE_IDS` and `MODULE_STATUS`).

## The count today: about 13 plugin-sized pieces

Visible keeper screens (active content modules), 7:

1. dashboard
2. herd
3. bench
4. breeding
5. pedigree
6. memo
7. tasks

Active feature packs a keeper touches, 6:

1. csv-importer
2. csv-exporter
3. importExport (the import/export hub)
4. pedigree-print
5. backup-vault
6. ics-calendar (calendar file import/export)

## What stays in the app core

The other active framework modules are admin and developer tools: admin, prompts, suggestions, hider-helper, hide-module, workflows, development. They are rescue and setup tools and stay part of the app.

The 17 hidden modules (growth, feed, economics, crm and the rest) are not counted. Each becomes a plugin candidate only if it is switched on later.

## How to use this

This is a first map of cut lines for the post-tag lean-out and the V4 engine extraction. The lean-out walk (Casey's code-chunk document) will refine it, because some packs share code with screens. Treat the list as a starting board, not a final boundary.
