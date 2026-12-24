# Scorecard topics, and which ones remain

Kept by Dana, started 2026-12-23. Internal working file, not on my memory list. Round 2 status is in
`agent/per-assistant/dana/scorecard-round-2.md`.

Where the scorecard lives: `AskKim/A3-5` `prompts/preflight/uni/`. The topic list is
`manifest/preflight.manifest.json` (31 steps). Each step writes a report in `reports/` and one line in
`reports/_triage.md`. The triage family for a step must be listed in `manifest.coverage.triage`.

Kim's rule for round 2, 2026-12-24: walk the run files by hand, both files of each topic, and run the
single-use setup file too after re-arming it. Stay out of the launcher. A topic is two prompt files
in the run folder; the companion readmes in `run/read/` do not count. Where a topic has two parts of
one step, `release-check-p1` and `release-check-p2`, both parts go to the same seat (Kim, 2026-12-24
09:06).

## Marked done in round 2

| Topic | Step | Who | State (2026-12-24) |
| --- | --- | --- | --- |
| Security | `security-check` and the deep audit | Nora | done 2026-12-23: CRIT 0, HIGH 1, MED 4, LOW 2, INFO 1; `reports/security-check.md`, `docs/agent/state/SECURITY-AUDIT-2026-12-23.md`. Nora still owns the follow-up fixes. |
| Modularity | `modularity-check` | me | report refreshed and landed `13a8ca935` (merge `1dbac096f`): score 86 to 94/100, five findings closed (`414a2bff7`, `4502ff331`, `59a307758`, `0898a0de3`, `2bbba3123`, `b7cf1c93f`, `443e1dd30`), one LOW stays open: `EXTRACTION_INVENTORY.md:5` still says 106 + 693 = 799 modules and pin `d211728` while `MODULES.md` says 109 + 697 = 806 and the submodule is `9dc381f`; `verify:inventory` does not read that sentence. Kim said yes 09:15 to fixing that line and extending the gate, on one limit: A3-5 docs and the gate only, no engine source edit and no engine pin bump. No triage line until the manifest gets a `MODULARITY` family. |
| Engine hygiene | `engine-hygiene` | me | report landed `c0188e449`, 7 of 8 rows closed; one LOW blocked: `support@everbreed.com` needs a source change in buffy and a new pin |
| Reusability | `reusability-check` | me | closed at 100/100 |
| Agent rules | `agent-optimization-audit` | Bo | run 2026-12-24, score 93/100, 0 HIGH, report on main |
| Spaghetti | `spaghetti-audit` | Bo | run 2026-12-24, report on main `3989b32c1`; FLAG 3 HIGH, 3 MED, 3 LOW all unresolved (needs its own work order). Triage line `SPAGHETTI: FLAG (3 HIGH) — 2026-12-24`. |
| Platform | `platform-check` | Bo | closed 2026-12-24 as far as it can go, by Kim's decision (09:15); Kim hands Bo the next topic |
| Memory | `memory-audit` | me | report landed `bfc3e7ba8`; the one MED fixed and landed, closed |
| Hardening | `hardening-check` | me | closed at 100/100, 12 fixed, merge `db2bc3c67` |
| CI health | `ci-guide` | me | closed at 100/100, 8 fixed, merge `5f10ca872` |
| Scripts lint | `scripts-lint-setup` | me | closed at 100/100, 6 fixed, report merge `625fcc299` |
| Attribution | `attribution-audit` | me | closed at 100/100, 6 fixed, report merge `cb3769ebf` |
| Backup | `backup-check` | me | closed at 92/100, 4 med fixed; two cuts and the archive chunk wait on Kim |
| Crawl | `crawl-guide` | me | done 2026-12-24, score 92/100, 1 HIGH open: the Search Console and Bing check is Kim's (needs GitHub Secrets and owner sign-in). Two HIGH fixed and landed (`9a73e26ae`, `a23e73c33`), report merge `92a46b522`, triage line on main |
| Accessibility check | `a11y-check` | me | done 2026-12-24: 97/100 FLAG (regressed 0, known-open 2), one LOW checkbox shrink fixed (`4baaff700`), report `ca37cc490`, merge `af05b7e40`. After the setup half the scored-defect score is 100/100. |
| Accessibility setup | `a11y-setup` | me | done 2026-12-24: re-ran on 11 shipped routes in both themes, baseline refreshed (`10882c77e`, merge `8effaa45f`), Host Telemetry button raised to 24 px (`89d5c3117`, merge `b33215cde`); baseline score 96/100, one scored LOW closed |
| Data lifecycle | `data-lifecycle` | Nora | run 2026-12-24, score 84/100 with one HIGH, that HIGH fixed and landed; report on main |
| Regression | `regression-check` | Nora | run 2026-12-24, score 88/100 with one HIGH (red-main Clear All test); the Clear All fix landed `56932e5aa`; report on main |
| Click-through | `click-through` | me | done 2026-12-24: score 100/100 PASS, all three journeys passed on fresh main `194e1f9e4`. Two HIGH fixed (`b476bdefe`, merge `194e1f9e4`: first run now opens the requested screen; the gate expected the old title `Dashboard` instead of `Species Hub`). Report `50a41a1be`, merge `8899ff066`, triage line `CLICK-THROUGH: PASS (high=0, med=0, score 100)`. `docs/preflight-state.json` left untouched. Two queue quarantines were an unrelated `eLegsScreen` test flake. |

## In flight

| Topic | Step | Who |
| --- | --- | --- |
| Modularity inventory line | `modularity-check` follow-up | me, waiting for a free session and Flash hours (10:38 the free-model chat was busy with Kim's Host Telemetry fix and Flash hours were gone until midnight). Brief is written; send to chat 95d1706f or e3350150. |

## New topics picked 2026-12-24 (Kim hands them to Nora and Bo)

Both prompt files exist on main for each topic, checked 2026-12-24 09:00.

| Topic | Prompt files | Who | Reports | Why this one |
| --- | --- | --- | --- | --- |
| Release check (both parts, one topic) | `run/release-check.md` (part 1 is the `RELEASE_CHECK_1_START` to `RELEASE_CHECK_1_END` block, part 2 the `RELEASE_CHECK_2_START` to `RELEASE_CHECK_2_END` block) | Nora | `reports/release-check-p1.md` and `reports/release-check-p2.md` | Phase A read-only release checks plus the Phase B half with the human-assisted post-merge smoke. Nora does both parts; part 2's smoke is human-assisted. |
| Release plan and recovery | `run/release-plan.md` and `run/release-recovery.md` | Bo, handed by Kim 09:15 | `reports/release-plan.md` and `reports/release-recovery.md` | The last two release steps in one topic: `release-plan` turns prior evidence into the ordered cut plan and the human-only sign-off list, and `release-recovery` gives the rollback anchors, forward-only site/tag/APK routes, the hotfix and backport plan. Planning and doc work is Bo's strength. |

## Remaining, unclaimed

| Topic | Step | Prompt file | Last run | Report |
| --- | --- | --- | --- | --- |
| Version update | `ver-update` | `run/ver-update.md` | 2026-12-12 | `reports/ver-update.md` |

The release steps belong near a release, not on an ordinary night. `ver-update` runs on every release.
`seed-handshake` and `ai-baseline` are first-time single-use steps already recorded in
`docs/preflight-state.json`, so they are not round-2 topics. `a11y-setup`, `crawl-setup`, `ci-setup`,
`hardening-setup`, `scripts-lint-setup`, `backup-setup` and `security-setup` are the single-use setup
halves of topics already done.

## Suite wiring Kim needs to add

`manifest.coverage.triage` has no `MODULARITY` or `REUSABILITY` family, so those triage lines cannot
land. Exact lines are in each report. Kim owns that wiring; no work chat edits the manifest.
