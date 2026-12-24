# Scorecard round 2, running plan

Kept by Dana, 2026-12-23 22:05. Kim cleared the second scorecard round tonight and went to bed.
Her rule: every issue a topic scores gets corrected, not just reported. Topic list and marks live in
`agent/per-assistant/dana/scorecard-topics.md`.

| Topic | Who | Chat | State |
| --- | --- | --- | --- |
| modularity | me | e3350150 Shape 43 | report landed `31916e654`; score 86/100, 6 findings; fix job running (rows 1-6) |
| engine hygiene | me | 95d1706f plan queue | report landed `c0188e449`; 7 flagged, 8 unresolved; cleanup running, two MED rows wait on Kim |
| reusability | me | d7c463a9 train | report job running |
| data lifecycle | Nora | Kim's handling | Kim handed it to her; she works through new scores herself |
| agent rules | Bo | Kim's handling | Kim handed it to him herself |

## Waiting on Kim

- Engine hygiene asks whether `Kim Hale` and the `Kim` + `Maine` + `04001` + `Portland, ME` fixture are
  real personal details. If they are, the MED and LOW source, test and doc edits become a cleanup job.
  The values sit in `docs/agent/memory-map/generate.mjs:42`, the four herd and import CSVs, and
  `src/storage/__tests__/sqliteRowMappersCoverage.test.ts`. Ask her in the morning; do not change them
  on a guess.

## Waiting on the suite itself

- `manifest.coverage.triage` has no `MODULARITY` family, so the modularity triage line cannot land.
  Kim owns that wiring; the line to add and the manifest row are in the modularity report. The engine
  hygiene run hit the same wall and used a lowercase prefix.

## Next when a chat is free

- memory-audit, then spaghetti-audit, then regression-check, then platform-check. Data lifecycle is
  Nora's and agent rules are Bo's.
- Release and click-through steps near a release, not on an ordinary night.
