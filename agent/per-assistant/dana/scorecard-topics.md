# Scorecard topics, and which ones remain

Kept by Dana, started 2026-12-23. Internal working file, not on my memory list. Round 2 status is in
`agent/per-assistant/dana/scorecard-round-2.md`.

Where the scorecard lives: `AskKim/A3-5` `prompts/preflight/uni/`. The topic list is
`manifest/preflight.manifest.json` (31 steps). Each step writes a report in `reports/` and one line in
`reports/_triage.md`. The triage family for a step must be listed in `manifest.coverage.triage`.

## Marked off in round 2

| Topic | Step | Who | State (2026-12-23 night) |
| --- | --- | --- | --- |
| Accessibility | `a11y-check` | me | done 2026-12-23, score 72/100, fixes landed |
| Security | `security-check` and the deep audit | Nora | done 2026-12-23 |
| Modularity | `modularity-check` | me | report landed `31916e654`, score 86/100, 6 findings, all 6 fixed and landed |
| Engine hygiene | `engine-hygiene` | me | report landed `c0188e449`, 7 of 8 rows closed; one LOW blocked: `support@everbreed.com` needs a source change in buffy and a new pin |
| Reusability | `reusability-check` | me | report landed `230498885`, score 90/100, 7 findings, fixes landing one row at a time |
| Agent rules | `agent-optimization-audit` | Bo | done |
| Spaghetti | `spaghetti-audit` | Bo | done |
| Memory | `memory-audit` | me | report landed `bfc3e7ba8`, FLAG flagged=1 unresolved=1; the one MED (whole photo table held in memory) fixed and landed, tip `54c970385` |

## In flight

| Topic | Step | Who |
| --- | --- | --- |
| Platform | `platform-check` | Bo, starting shortly |
| Data lifecycle | `data-lifecycle` | Nora, running |
| Regression | `regression-check` | Nora, next after data lifecycle or a hard block |

## Remaining, unclaimed

| Topic | Step | Last run | Report |
| --- | --- | --- | --- |
| Hardening | `hardening-check` | 2026-12-03 | `reports/hardening-audit.md` |
| Attribution | `attribution-audit` | 2026-12-03 | `reports/attribution-audit.md` |
| Crawl | `crawl-guide` | 2026-12-03 | `reports/crawl-audit.md` |
| CI health | `ci-guide` | 2026-12-03 | `reports/ci-health.md` |
| Backup | `backup-check` | 2026-12-03 | `reports/backup-check.md` |
| Scripts lint | `scripts-lint-setup` | 2026-12-03 | `reports/scripts-lint.md` |
| Version update | `ver-update` | 2026-12-12 | `reports/ver-update.md` |
| Release checks part 1 | `release-check-p1` | 2026-12-12 | `reports/release-check-p1.md` |
| Release checks part 2 | `release-check-p2` | 2026-12-12 | `reports/release-check-p2.md` |
| Release plan | `release-plan` | 2026-12-12 | `reports/release-plan.md` |
| Release recovery | `release-recovery` | 2026-12-12 | `reports/release-recovery.md` |
| Click-through | `click-through` | 2026-12-12 | `reports/click-through.md` |
| AI baseline | `ai-baseline` | 2026-12-03 | `reports/ai-baseline.md` |
| Seed handshake | `seed-handshake` | 2026-12-03 | `reports/seed-handshake.md` |

The release and click-through steps belong near a release, not on an ordinary night. `ver-update` runs
on every release.

## Suite wiring Kim needs to add

`manifest.coverage.triage` has no `MODULARITY` or `REUSABILITY` family, so those triage lines cannot
land. Exact lines are in each report. Kim owns that wiring; no work chat edits the manifest.
