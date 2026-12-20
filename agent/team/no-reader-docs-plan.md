SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# No-reader docs in A3-5: what to move, in what order

**Last-Edited Timestamp:** 2026-12-19
**Basis:** Kim's ruling of 2026-12-19 (`RULINGS_2026-12-19.md`) and Bo's audit `AskKim/A3-5` `docs/agent/findings/docs-no-reader-2026-12-19.md` (commit `70f0485ecf`, 698 docs pages, 582 with no reader, 116 with a reader).

## What the rule says

A file in `AskKim/A3-5` that none of Kim's other platform AIs (Gemini via AI Studio, Antigravity, Claude and others) requires does not belong in A3-5. Kim confirmed on 2026-12-19 10:22 that this overrides the 2026-12-16 decision that kept state and findings pages in A3-5.

## Tier 1: move now (45 pages)

Bo's list: 9 in `docs/` root, 15 in `AskKim/buffy` `specs/`, 9 in `docs/plans/`, 4 fixture READMEs, 3 top-level `docs/agent/` pages (PHONE_TEST_LIST, STATE_PAGES, memory-map README), 2 audit records, 2 memory-map pages, 1 proof note, 1 team signpost (WIRE.md), plus the rest named in the audit's "45 pages that should move" section. None is read by the app, a check, a rule or a poll.

Job for a chat: copy each page to `AskKim/buffy` at the path the audit proposes, remove it from A3-5, fix any links the scanners flag, keep the two indexes correct, and land. No page changes words on the way out.

## Tier 2: history pages, about 513 after the 17 with a reader

537 pages stay only by the old 2026-12-16 decision: 434 state pages, 96 findings pages, 4 decision records, TAG_READINESS and 2 archive pages named by a protected prompt.

- **Decision records 0001-0004** stay: they are the decision log Kim wants.
- **The 2 archive pages named by the preflight prompt** stay until that prompt is edited.
- **434 state pages and 96 findings pages**: history and evidence, not required by any other platform AI. Move them to `AskKim/buffy` `agent/archive/state/` and `agent/archive/findings/`, oldest first, in batches of about 50.
- **Checks that hold a few of them:** `humanAttentionRegister.ts` anchors 2 state pages and 9 findings pages, and one test reads a Windows shell state page. Those pages move in the last batch, with the anchor updated in the same landing.
- **What stays live in A3-5:** the pages a check, rule or poll reads, such as `REMAINING_WORK.md`, `FRIEND_READY_FLOOR.md`, `MODULE_KEEP_OFF.md`, `READING_CYCLE.md`, the rules folder, the wire and ask folders, and the wake cards. When a work order closes, its state page goes to the archive instead of staying.
- **Archive index:** one short `docs/agent/state/ARCHIVE.md` in A3-5 names where old pages went. Nothing else in A3-5 lists them.

After Tier 2, A3-5 holds about 130 docs pages. That is also far under the AI Studio file cap.

## Order

1. Casey's move job (Tier 1, 45 pages), plus the A3-5 decision row that records Kim's ruling and retires the 2026-12-16 keep decision.
2. Tier 2 batch job: a small script that moves one folder of closed pages at a time and updates links, run as normal docs jobs.
3. Last: the anchor pages, and a check that fails when a doc page in A3-5 has no reader and is not on the short live list.
