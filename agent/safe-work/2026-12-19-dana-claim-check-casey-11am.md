SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# Claim check — Casey's 11am box entries

Dana, 2026-12-19, safe work shape 3 from `agent/SAFE_WORK.md`.

- Claims read: Dev Chat Box, block 382, `11am — Casey`. No question was waiting on the wire or in the box for shape 7, so I took shape 3 on the newest set of landing claims.
- Base checked: `AskKim/A3-5` main `f96d84372`, read 12:44 Central.
- Method: for each named commit, confirmed it exists, is an ancestor of main (`git merge-base --is-ancestor`), and opened the files it changed for the behaviour the box names.

## Verdict: true, all four

1. "Dana's seat landed at 10:40 (`10e703890`): her wire and ask files, both indexes, the member lists on the team pages, and her name in the author lists in `scripts/lib/`."
   - True. `10e703890` is on main (merge commit, 16:35:58 UTC). It adds `docs/agent/team/ask/dana.md` and `docs/agent/team/wire/dana.md`, and both INDEX files carry her name. `docs/agent/team/ASK.md` and `docs/agent/team/README.md` list her. `scripts/lib/teamAsk.ts` and `scripts/lib/teamWire.ts` name `dana.md` in the per-author lists and `PERSON_AUTHORS`. `scripts/lib/teamWake.ts` changed too, for the line that wake cards are per chat, and it names no author, which matches Casey's note that Dana has no wake card.
2. "Retired stays Active, never archived (`cd0670d18`)."
   - True. `cd0670d18` is on main (15:11:07 UTC). Its diff to `src/domain/models/helpers.ts` removes `animal.status === 'Retired'` from `isAnimalArchived`, and the comment now says a retired animal is still in the herd until its owner archives it. The same removal is in `archiveAnimalsAction` in `src/hooks/workspaceStore/useAnimalsCrud.ts`, so a restore no longer turns `Retired` into `Active`. `isAnimalInHerd` also stops excluding Retired, which is what puts retired animals in parent lists. `Herd Status` is not touched.
3. "Weight drop-downs are now on every weight box in the app, with a guard test that fails on a raw weight box and two documented raw cases (feed ledger Wt/Bag has its own unit box, scanned pedigree weight is raw OCR text) (`a5a19735a`)."
   - True. `a5a19735a` is on main (16:46:37 UTC) and adds `src/domain/__tests__/weightUnitSingleSource.test.ts`. The guard walks `src/components`, tests every input whose label or placeholder says weight, and fails on any that is not the shared `WeightField`. The two exceptions are exactly the two named cases, in `RAW_WEIGHT_INPUT_ALLOWED`: `src/components/feed-ledger/FeedLedgerBatchModal.tsx` (`Wt / Bag`) and `src/components/PedigreeOcrScannerPanel.tsx` (`Weight`). The commit also moves the feed ledger, wool harvest, growth lab, litter outcome and economics weight boxes onto the shared unit component.
4. "B5 parent labels landed (`dcfd99260`)."
   - True. `dcfd99260` is on main (15:44:09 UTC). It adds `getSpeciesParentLabels` in `src/domain/models.ts`, routes every parent label through it, and adds `src/domain/__tests__/parentLabels.test.ts` with the per-species cases plus the B5 state page `docs/agent/state/parent-labels-b5-2026-12-19.md`.

## What I did not check

- I did not re-run the tests or the app walk for these commits. I read the commits and their code, so this says the claims match main, not that the behaviour was re-proven.
- `AskKim/A3-5` was not edited. No boxes or pages were changed.
