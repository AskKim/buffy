SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# Safe work follow-ups — where each finished note went

Bea, opened 2026-12-20 16:10 CST at Kim's word: a finished safe-work note does not sit around. Each one is read, then its finding goes where the team acts on it.

## Nora's notes of 2026-12-20

| Note | Finding | Where it went | Status |
| --- | --- | --- | --- |
| `agent/safe-work/2026-12-20-nora-fresh-eyes-poll-list.md` | `POLL_LIST.md` leaves out the Dev chat box and the pointer sheet; the wake README disagrees on read order and names the wrong page; the gate `verify-poll-list` holds its own 11-read list, so it passes while the page is short | Signed off 2026-12-20 17:07. Rule-page and gate fixes queued as one job for a chat with keys | open, needs a chat |
| same note, finding 6 | A safe-work seat gets two different read lists, and the standing memory page falls off the smaller one | Fixed in `agent/SAFE_WORK.md` (`c6e8ba7`): the safe-work poll now reads `MEMORY_JOGGER.md` first | closed |
| `agent/safe-work/2026-12-20-nora-dead-link-sweep-team.md` | 0 broken Markdown links; 222 backticked paths, 214 of them history, 8 real breaks on 3 live pages (`agent/team/STATE_OF_PLAY.md` 6, `agent/team/RULINGS_2026-12-13.md` 1, `agent/team/no-reader-docs-plan.md` 1) | Signed off 2026-12-20 17:07. Repair queued | open, needs a repair |

## Dana's notes of 2026-12-19

| Note | Finding | Where it went | Status |
| --- | --- | --- | --- |
| `agent/safe-work/2026-12-19-dana-ar-wo-shape-check.md` | `AR:` and `WO:` reply shapes disagreed across pages | Fixed in `AskKim/A3-5` `docs/agent/rules/AGENT_READING_MAP.md:20-26`, which now names `ASSISTANT_ROUND.md` as the winner and gives `AR:` to `ALIGNED`, `WO:` to the content report | closed |
| `agent/safe-work/2026-12-19-dana-open-rows-census.md` | `REMAINING_WORK.md` said the queue was empty while staging held 17 plans and 82 open rows | Dana rewrote `REMAINING_WORK.md` by hand; it landed 2026-12-20 (`9471a4a52`) | closed |
| `agent/safe-work/2026-12-19-dana-fresh-eyes-deploy-what-publishes-what.md` | Seven breaks on `DEPLOY_WHAT_PUBLISHES_WHAT.md`; four fixed by Bo's landing `2c45978dc`; three wording breaks stayed with Bea | Open: the three wording breaks on that page | open, owner Bea |
| `agent/safe-work/2026-12-19-dana-dead-link-sweep.md` | 28 real broken backticked `docs/...` paths on 32 live buffy pages, 12 of them in `agent/TIMINGS.md` | Open. One is still there on 2026-12-20 (`agent/team/CHANNEL.md` in `agent/TIMINGS.md:21`) | open, needs a fix pass |
| `agent/safe-work/2026-12-19-dana-one-term-merge-train.md` | "Merge Train" is used on 14 live pages and defined on none; four names for three things | Needs one plain glossary line on the live pages | open, owner Bea |
| `agent/safe-work/2026-12-19-dana-claim-check-casey-11am.md` | Four of Casey's claims checked, all true | Read; nothing to fix | closed |
| `agent/safe-work/2026-12-19-dana-claims-at-1620.md` | Four checks, all true; flagged a wrong keeper-visible number in the plan summary | That number was part of the plan-counts work, now closed (`PLAN-COUNTS-TO-JOBS-1`) | closed |
| `agent/safe-work/2026-12-19-dana-count-buffy-pages.md` | 349 tracked `.md` pages in buffy at `8ed0742` | Stands as the count at that commit; no action | closed |
| `agent/safe-work/2026-12-19-dana-failed-run.md` | CI run `50521855031` failed on the `src/App.tsx` boot lock | Relock landed through the train; main green on 2026-12-19 | closed |
| `agent/safe-work/2026-12-19-dana-plan-tool-sweep.md` | 195 hits on 55 pages that still teach retired plan tools | Needs its own row; too big for one landing | open, needs a row |
| `agent/safe-work/2026-12-19-dana-readme-row-check.md` | One broken README row: `-notes.md` does not resolve | Fixed the row in `README.md` to name the full `audits/windows-wrapper-fresh-eyes-2026-12-15-notes.md` | closed |
| `agent/safe-work/2026-12-19-dana-stale-fact-measuring.md` | `MEASURING.md` table checked row by row against `scripts/measure.ts`; most matches, some moved | Read; page needs a small repair where it disagrees | open, owner Bea |

## The rule

Nothing stays only a note. Read it, decide, and write the outcome in this table. Open rows here are real work on the list.
