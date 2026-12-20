# Branch triage — 2026-12-19 (record)

**Bo's copy of the triage result.** The full report (75 KB, one row per branch) lives in
`AskKim/staging` at `staging/branch-triage-2026-12-19/BRANCH_TRIAGE_2026-12-19.md`, with its two
findings pages beside it. Copied to this repo on 2026-12-20 by Bo, because staging is a shelf that
gets cleared. This page keeps the result readable here; the per-branch rows stay in staging.

**Base:** fresh `origin/main` `465a894ad` (2026-12-20 03:28Z), all 321 remote heads fetched.
`main`, `release` and `backup*` are excluded. Nothing was deleted, forced or pushed by the triage
except its own report and the rescued code landing named in its rescue notes.

**Method:** for every branch, `git diff main...<branch>` (files and size), `git cherry origin/main
<branch>`, `git merge-tree --write-tree origin/main <branch>`, added-line containment in `main`, and
a main-history search for the branch commit subjects and for later commits on the same files.
Branches are compared by content, not by commit id.

## Summary

| Label | Count | Meaning |
| --- | ---: | --- |
| A landed | 267 | Its change is in `main` (or it adds nothing to `main`); safe for cleanup. |
| B superseded | 40 | A later landing in `main` rewrote or covers the same ground; the covering commit is named. |
| C unlanded and likely wanted | 8 | Still holds work not in `main`; see the rescue note. |
| D cannot tell | 6 | Needs a decision or a queue outcome. |
| **Total** | **321** | Every remote head except `main`, `release*`, `backup*`. |

## C — unlanded and still likely wanted

| Branches | Topic |
| --- | --- |
| `failed-1797117143000-baf844964`, `failed-1797117374000-a75228519`, `failed-1797117766000-a75228519` | One shared breeding due-date check in `breedingDateRules.ts` and four callers (+184/−32, 5 files), so the typed due date, the ultrasound estimate and the computed estimate cannot disagree. Written up in `findings-breeding-due-date-check-2026-12-19.md`. |
| `failed-1797611344841-79ce55163`, `failed-1797612012182-76316e9d6`, `failed-1797613867626-cc18c4edb` | `healthReferenceBacklog.test.ts` (13 tests, 253 lines) for `src/domain/healthReference.ts` edge cases, plus its coverage record. Written up in `findings-healthreference-backlog-tests-2026-12-19.md`. |
| `failed-1797693811712-81450dd08`, `failed-1797695133961-0c60ee9f9` | OAuth redirect uses the build base (`webOAuthRedirectPath`) in `cloudAppFolderSync.ts` and `googleCalendarClient.ts` plus tests (+90/−11, 7 files). |

## D — cannot tell

- `dependabot/npm_and_yarn/dev-dependencies-9c83fea29e` — an old Dependabot dev-dependencies bump (8 packages) from 2026-12-17; the files changed many times since. A fresh Dependabot branch or dismissing it settles it. Owner call.
- Five fresh `queue-*` branches (03:32Z to 03:37Z) — live merge-queue work. The next merge-train run settles each one: it lands or parks as `failed-*`.

## What this page does not say

The per-branch rows, the area grouping and the rescue notes for every A, B and D branch are in the
staging report. Do not delete a branch from this page alone; read its row there first.
