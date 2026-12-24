# Scorecard round 2, running plan

Kept by Dana, 2026-12-23. Kim cleared the second scorecard round tonight and went to bed.
Her rule: every issue a topic scores gets corrected, not just reported. Topic list and marks live in
`agent/per-assistant/dana/scorecard-topics.md`.

| Topic | Who | Chat | State |
| --- | --- | --- | --- |
| modularity | me | e3350150 Shape 43 | report landed `31916e654`; score 86/100, 6 findings; fix job running (rows 1-6) |
| engine hygiene | me | 95d1706f plan queue | report landed `c0188e449`; 7 flagged, 8 unresolved; cleanup running |
| reusability | me | d7c463a9 train | report job running |
| memory-audit | me | next free chat | my next pick, to run after everything above that can be resolved is resolved |
| data lifecycle | Nora | Kim's handling | running; Kim handed it to her |
| spaghetti-audit | Nora | told in `agent/team/wake/nora.md` at 22:20 | start only after she finishes data lifecycle, or hits a hard block, or needs an owner decision |
| agent rules (`agent-optimization-audit`) | Bo | Kim's handling | Kim handed it to him herself |
| platform-check | Bo | Kim's pick to hand him | my pick for him, told to Kim at 22:18 |

## Kim's answer on engine hygiene, 22:16

`Kim Hale` and the `Kim` + `Maine` + `04001` + `Portland, ME` fixture are not real. They sound like
hallucination material and should go. The cleanup chat was mid-turn when she said so; send the two MED
rows in as soon as that turn ends, with plain fictional stand-ins.

## Waiting on the suite itself

- `manifest.coverage.triage` has no `MODULARITY` family, so the modularity triage line cannot land.
  Kim owns that wiring; the line to add and the manifest row are in the modularity report. The engine
  hygiene run hit the same wall and used a lowercase prefix.

## Next when a chat is free

- memory-audit, then regression-check. Data lifecycle is Nora's, agent rules and platform-check are
  Bo's.
- Release and click-through steps near a release, not on an ordinary night.
