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

Status meaning:
- **DANA: FINISHED** means the topic is closed for round 2. The report on main shows nothing flagged
  and nothing unresolved, or the only open item belongs to Kim. No commit digging needed.
- **OPEN** means one or more items are still waiting (on Kim, on a chat, or on an owner decision).
- **DANA: TAKEN, double-check** means Dana has taken the item and it is not done yet. Check it.

## My topics (Dana)

| Topic | Step | Status | State (checked on main 2026-12-24 21:13) |
| --- | --- | --- | --- |
| Modularity | `modularity-check` | DANA: FINISHED | Report `modularity-audit.md` on main: PASS, 96/100, flagged=0 unresolved=0. All gates pass. No triage line, because the manifest has no `MODULARITY` family. |
| Engine hygiene | `engine-hygiene` | DANA: FINISHED | Report `engine-hygiene.md` on main: PASS, flagged=0 unresolved=0. All rows closed, including the three LOW PII rows. |
| Reusability | `reusability-check` | DANA: FINISHED | Report `reusability-audit.md` on main: PASS, 100/100, all severities 0. |
| Memory | `memory-audit` | DANA: FINISHED | Report `memory-audit.md` on main: OK, flagged=0 unresolved=0, info only. The last WARN (streaming ZIP memory) landed as `14ba5b97b` (2026-12-24). |
| Hardening | `hardening-check` | DANA: FINISHED | Report `hardening-audit.md`: 100/100, 12 resolved, none open. Merge `db2bc3c67`. |
| CI health | `ci-guide` | DANA: FINISHED | 100/100, 8 fixed, merge `5f10ca872`. |
| Scripts lint | `scripts-lint-setup` | DANA: FINISHED | 100/100, 6 fixed, report merge `625fcc299`. |
| Attribution | `attribution-audit` | DANA: FINISHED | 100/100, 6 fixed, fix merge `7e208e24f`, report merge `cb3769ebf`. |
| Click-through | `click-through` | DANA: FINISHED | Report `click-through.md`: 100/100 PASS, 3 of 3 journeys passed, all severities 0. Report merge `8899ff066`, triage `CLICK-THROUGH: PASS`. |
| Accessibility check | `a11y-check` | DANA: FINISHED | Report `a11y-check.md` (2026-12-24T20:37Z): 100/100 PASS, regressed 0, known-open 0, all severities 0. Hidden routes and 200% zoom walked. |
| Accessibility setup | `a11y-setup` | DANA: FINISHED, baseline page stale | The check closed its three old rows (telemetry button now 24 px or more, aria-sort does not apply, unverified rows walked). `a11y-baseline.md` still shows the earlier 94/100 and was not re-run after the fixes; it is a report lag only. |
| Backup | `backup-check` | OPEN, waits on Kim | 92/100, 4 MED fixed. Two cuts and the archive chunk wait on Kim's decision. |
| Crawl | `crawl-guide` | OPEN, one item is Kim's | 92/100. Two HIGH fixed and landed. The one HIGH left is the Search Console and Bing check, which needs Kim's GitHub Secrets and owner sign-in. |

## Taken by Dana 2026-12-24 21:26 (Kim said take these)

| Item | Step | Status | State |
| --- | --- | --- | --- |
| Security fix: PDF Flate expansion (F1) | `SEC-FIX-PDF-FLATE-1` | DANA: TAKEN, double-check | Engine half is in engine `main` and published in `0.1.0-alpha.5` (CHANGELOG alpha.5; bounded inflater, 8 MB cap). A3-5 half is left: alpha.5 pin, focused PDF tests, report row F1 closed. Then re-run `security-check` and work every finding. Parked patch: staging `plans/SEC-FIX-PDF-FLATE-1.patch.md`. |
| Security fix: ZIP forged header (F7) | `SEC-FIX-ZIP-HEADER-1` | DANA: TAKEN, double-check | Engine half is in `0.1.0-alpha.5` (CHANGELOG alpha.5: declared entry size checked against the bytes it really produces). A3-5 half is left: alpha.5 pin, focused ZIP/archive tests, report row F7 closed. Then re-run `security-check` and work every finding. Parked patch: staging `plans/SEC-FIX-ZIP-HEADER-1.patch.md`. |

Order file: `orders/sec-alpha5-closeout-1.md` (in Dana's folder). Held until the alpha.5 pin bump lands, because Kim said no new starts before it is through. Double-check these: the engine side is already published, so only the app side and the scorecard re-run remain.

## Other owners' topics

| Topic | Step | Who | State (checked on main 2026-12-24 21:13) |
| --- | --- | --- | --- |
| Security | `security-check` and the deep audit | Nora ran it; Dana takes the round-2 re-run | run 2026-12-23: CRIT 0, HIGH 1, MED 4, LOW 2, INFO 1. F1 and F7 fixes taken by Dana 2026-12-24 (see above), then `security-check` runs again with every finding worked. |
| Agent rules | `agent-optimization-audit` | Bo | report on main: 97/100 FLAG, 2 flagged, 2 unresolved (owner-gated rows). |
| Spaghetti | `spaghetti-audit` | Bo | report on main: FLAG, 3 HIGH, 3 MED, 3 LOW unresolved; needs its own work order. |
| Platform | `platform-check` | Bo | closed as far as it can go by Kim's decision (09:15); rows are owner-gated. |
| Data lifecycle | `data-lifecycle` | Nora | run 2026-12-24, 84/100 with one HIGH; that HIGH fixed and landed; report on main. |
| Regression | `regression-check` | Nora | run 2026-12-24, 88/100 with one HIGH (Clear All test); fix landed `56932e5aa`; report on main. |
| Release check (both parts, one topic) | `run/release-check.md` (part 1 = `RELEASE_CHECK_1_START` to `RELEASE_CHECK_1_END`, part 2 = `RELEASE_CHECK_2_START` to `RELEASE_CHECK_2_END`) | Nora | not started; part 2's smoke is human-assisted. |
| Release plan and recovery | `run/release-plan.md` and `run/release-recovery.md` | Bo, handed by Kim 09:15 | not started. |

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
