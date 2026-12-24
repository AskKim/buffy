# Scorecard topics, and which ones remain

Kept by Dana, started 2026-12-23. Internal working file, not on my memory list. Round 2 status is in
`agent/per-assistant/dana/scorecard-round-2.md`.

Where the scorecard lives: `AskKim/A3-5` `prompts/preflight/uni/`. The topic list is
`manifest/preflight.manifest.json` (31 steps). Each step writes a report in `reports/` and one line in
`reports/_triage.md`. The triage family for a step must be listed in `manifest.coverage.triage`.

Kim's rule for round 2, 2026-12-24: walk the run files by hand, both files of each topic, and run the
single-use setup file too after re-arming it. Stay out of the launcher.

## Marked done in round 2

| Topic | Step | Who | State (2026-12-24) |
| --- | --- | --- | --- |
| Security | `security-check` and the deep audit | Nora | done 2026-12-23: CRIT 0, HIGH 1, MED 4, LOW 2, INFO 1; `reports/security-check.md`, `docs/agent/state/SECURITY-AUDIT-2026-12-23.md`. Nora still owns the follow-up fixes. |
| Modularity | `modularity-check` | me | report landed `31916e654`, score 86/100, 6 findings, all 6 fixed and landed |
| Engine hygiene | `engine-hygiene` | me | report landed `c0188e449`, 7 of 8 rows closed; one LOW blocked: `support@everbreed.com` needs a source change in buffy and a new pin |
| Reusability | `reusability-check` | me | closed at 100/100 |
| Agent rules | `agent-optimization-audit` | Bo | run 2026-12-24, score 93/100, 0 HIGH, report on main |
| Spaghetti | `spaghetti-audit` | Bo | run 2026-12-24, report on main (`spaghetti-audit.md`, 3 HIGH at the run) |
| Memory | `memory-audit` | me | report landed `bfc3e7ba8`; the one MED fixed and landed, closed |
| Hardening | `hardening-check` | me | closed at 100/100, 12 fixed, merge `db2bc3c67` |
| CI health | `ci-guide` | me | closed at 100/100, 8 fixed, merge `5f10ca872` |
| Scripts lint | `scripts-lint-setup` | me | closed at 100/100, 6 fixed, report merge `625fcc299` |
| Attribution | `attribution-audit` | me | closed at 100/100, 6 fixed, report merge `cb3769ebf` |
| Backup | `backup-check` | me | closed at 92/100, 4 med fixed; two cuts and the archive chunk wait on Kim |
| Crawl | `crawl-guide` | me | done 2026-12-24, score 92/100, 1 HIGH open: the Search Console and Bing check is Kim's (needs GitHub Secrets and owner sign-in). Two HIGH fixed and landed (`9a73e26ae`, `a23e73c33`), report merge `92a46b522`, triage line on main |
| Accessibility check | `a11y-check` | me | done 2026-12-24, 97/100 FLAG (regressed 0, known-open 2); one LOW checkbox shrink fixed (`4baaff700`), report `ca37cc490`, merge `af05b7e40` |
| Data lifecycle | `data-lifecycle` | Nora | run 2026-12-24, score 84/100 with one HIGH, that HIGH fixed and landed; report on main |
| Regression | `regression-check` | Nora | run 2026-12-24, score 88/100 with one HIGH (red-main Clear All test); the Clear All fix landed `56932e5aa`; report on main |

## In flight

| Topic | Step | Who |
| --- | --- | --- |
| Accessibility setup | `a11y-setup` | me. The baseline was refreshed and landed `10882c77e`; the 20 px HostTelemetryStrip fix is running in chat e3350150 with the setup half. |
| Platform | `platform-check` | Bo. Not yet run in round 2: the report on main is still the 2026-12-19 one and `_triage.md` has no 2026-12-24 PLATFORM line. |

## Remaining, unclaimed

| Topic | Step | Last run | Report |
| --- | --- | --- | --- |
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
