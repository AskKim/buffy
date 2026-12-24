# Scorecard topics, and which ones remain

Kept by Dana, 2026-12-23. This is an internal working file. It is not saved to my memory list.

Where the scorecard lives: `AskKim/A3-5` `prompts/preflight/uni/`. The topic list is
`manifest/preflight.manifest.json` (31 steps). Each step writes a report in `reports/` and one line in
`reports/_triage.md`. A score sits on the triage line of the report it belongs to.

## Marked off

| Topic | Step | Last run | Where the result is |
| --- | --- | --- | --- |
| Accessibility | `a11y-check` | 2026-12-23 | `reports/a11y-check.md`, score 72/100, FLAG (1 HIGH, 1 MED, 2 LOW, 1 INFO); state page `docs/agent/state/A11Y-PREFLIGHT-2026-12-23.md` |
| Security | `security-check` and the deep audit | 2026-12-23 | `docs/agent/state/SECURITY-AUDIT-2026-12-23.md` (CRIT 0, HIGH 1, MED 4, LOW 2, INFO 1); step report `reports/security-check.md` last ran 2026-12-03 |

## Remaining topics

| Topic | Step | Last run | Report |
| --- | --- | --- | --- |
| Modularity: layers, cycles, boundaries | `modularity-check` | 2026-12-03 | `reports/modularity-audit.md` |
| Spaghetti: duplication, coupling, bloat, dead code | `spaghetti-audit` | 2026-12-13 | `reports/spaghetti-audit.md` |
| Memory: low-RAM leaks, retained media, bloat | `memory-audit` | 2026-12-03 | `reports/memory-audit.md` |
| Agent rules: drift, invariant coverage, context cost | `agent-optimization-audit` | 2026-12-08 | `reports/agent-optimization-audit.md` |
| Reusability: duplication, parameterisation, portability | `reusability-check` | 2026-12-03 | `reports/reusability-audit.md` |
| Engine hygiene: naming purity and PII in committed content | `engine-hygiene` | 2026-12-03 | `reports/engine-hygiene.md` |
| Hardening: egress, HTML sinks, untrusted parsers | `hardening-check` | 2026-12-03 | `reports/hardening-audit.md` |
| Regression: the walk list | `regression-check` | 2026-12-03 | `reports/regression-audit.md` |
| Platform: the shipped platforms | `platform-check` | 2026-12-03 | `reports/platform-audit.md` |
| Data lifecycle: store, export, delete | `data-lifecycle` | 2026-12-03 | `reports/data-lifecycle.md` |
| Attribution: licences and notices | `attribution-audit` | 2026-12-03 | `reports/attribution-audit.md` |
| Crawl: manifest and share metadata | `crawl-guide` (setup `crawl-setup`) | 2026-12-03 | `reports/crawl-audit.md` |
| CI health | `ci-guide` (setup `ci-setup`) | 2026-12-03 | `reports/ci-health.md` |
| Backup | `backup-check` (setup `backup-setup`) | 2026-12-03 | `reports/backup-check.md` |
| Scripts lint | `scripts-lint-setup` | 2026-12-03 | `reports/scripts-lint.md` |
| Version update | `ver-update` | 2026-12-12 | `reports/ver-update.md` |
| Release checks part 1 | `release-check-p1` | 2026-12-12 | `reports/release-check-p1.md` |
| Release checks part 2 | `release-check-p2` | 2026-12-12 | `reports/release-check-p2.md` |
| Release plan | `release-plan` | 2026-12-12 | `reports/release-plan.md` |
| Release recovery | `release-recovery` | 2026-12-12 | `reports/release-recovery.md` |
| Click-through: real clicks on the live site | `click-through` | 2026-12-12 | `reports/click-through.md` |
| AI baseline | `ai-baseline` | 2026-12-03 | `reports/ai-baseline.md` |
| Seed handshake | `seed-handshake` | 2026-12-03 | `reports/seed-handshake.md` |

Twenty-three remain of the thirty-one. The other eight are the two marked off above and their setup
parts (`a11y-setup`, `a11y-baseline`, `security-setup`, `security-baseline`) plus `hardening-setup`,
seen as parts of the same topics.

## Pick order for a new round

New ground first, on what the engine split moved:

1. `modularity-check` and `reusability-check`, because the engine extraction changed every boundary.
2. `engine-hygiene`, because the extraction moved files and the PII rule covers committed content.
3. `memory-audit`, because the bundle and the precache are the thin pots.
4. `agent-optimization-audit`, because the rule files changed a lot on 2026-12-23.
5. `spaghetti-audit`, `regression-check`, `data-lifecycle`, `platform-check`.
6. The release and click-through steps near a release, not on an ordinary night.

`ver-update` runs on every release, so it needs no round.
