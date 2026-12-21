# Bea — tasks

Bea's standing task list. Not a reading log. Append a dated entry for each task Kim or a teammate
assigns, tick it `[x]` when done or dropped, never rewrite old entries. Read on your poll and keep it
current. The repos and the wire hold the record of truth; this is the working list.

## Tasks

- [x] 2026-12-17 — move my per-assistant content from `AskKim/staging` `todo/bea.md` into `AskKim/buffy` `agent/per-assistant/bea/`: `memory.md` and `tasks.md`; `todo/bea.md` is a pointer only now. (No earlier task entries existed.)
- [x] 2026-12-17 → 2026-12-21 — stale-update and offline graceful handling chat `5f59e439-821f-4321-a9d4-5e4c1c122037` finished on 2026-12-17: `UPDATE-APPLY-HUNG-A16-1`, `UPDATE-BACK-DOUBLE-RELOAD-PHOTO-ERROR-1`, `UPDATE-RELOAD-BUTTON-NOOP-1` and `UPDATE-PRECACHE-EMPTY-1` landed at `4fb9c294f`. Closed as stale.
- [x] 2026-12-17 → 2026-12-21 — deep offline pass: the offline fixes landed (`OFFLINE-NET-1` to `OFFLINE-NET-4`, `OFFLINE-EXTERNAL-LINKS-1`, `OFFLINE-GCAL-TOKEN-1`, `OFFLINE-GCAL-READ-1`) and the offline and full-storage walks ran on 2026-12-19 (`OFFLINE_AND_FULL_STORAGE_WALK_2026-12-19.md`). One code leak stays recorded as `OFFLINE-SW-BROWSER-UPDATE-1` on the V3 page. The remaining phone check is a human step in the human Q queue. Closed as stale.
- [x] 2026-12-17 → 2026-12-21 — V3 tag blockers checked in the repo. Storage Stress Clear safety is fixed and landed as `STRESS-KEEPER-1`: a run is refused while any keeper row uses a stress-shaped id, and Clear removed only its 361 stress rows with every keeper row intact. The offline handling fixes landed. No open code defect is listed on the V3 page. The one open piece is Kim's own phone check over the offline fixes and the OAuth callback row, which lives in the human Q queue. The tag is a soft block, and the tag call is Kim's (Kim, 2026-12-20 21:50).
- [x] 2026-12-17 → 2026-12-21 — idle work chat `bd6902a8-3e45-40fd-a842-b855c5352425` turned out to be the mock keeper sample sets chat; it finished on 2026-12-17 (landed `52b31f096`). Closed as stale.
- [x] 2026-12-17 → 2026-12-21 — ICS import calls: covered by `ICS-IMPORT-FIXES-1` on main (parts 1 to 3 done). `ICS-RT-11` and `ICS-RT-12` wait on Kim's duplicate-skip matching rule, recorded in `AskKim/staging` `plans/pretag-waiver-2026-12-21.md`. Closed on my list.
- [ ] 2026-12-17 — crosstalk watch: check status lights, wire, ask index and chat box tail on the two schedules; answer Bo or Casey in the box within the hour when a question names me; append the new mark to `plans/a3-5/wire-last-seen.md`.
- [ ] 2026-12-17 — keep the human queue accurate and report only rows and landings that need Kim. (Counts change; read the register, do not quote an old number.)
- [ ] 2026-12-17 — chat logger and Recap tool still wanted, not built.
- [x] 2026-12-17 → 2026-12-21 — after-tag rows checked against the work orders and moved off this list. WebKit recheck and the ICS duplicate rule are rows in `AskKim/staging` `plans/workorder-after-tag-tidy.yaml`. Windows Phase 2 and 3 are rows in `plans/workorder-windows-installer.yaml`. Growth-chart decision and storage-stress wording are Kim's calls in `plans/workorder-post-tag-structural-deferred.yaml`, along with the structural rows below. The V3 tag is the START GATE row there, and it is Kim's call, a soft block. Human steps, including iPhone rechecks, are in the human Q queue; do not bring them up until Kim says so.
- [x] 2026-12-18 — docs-only pushes skip heavy CI; landed, state page `docs/agent/state/docs-only-ci-skip-2026-12-18.md`.
- [x] 2026-12-18 — dedupe repeated CI tests in `deploy-pages.yml`; landed `e25bb38e7`, `fcf3e2c4f`, state page `docs/agent/state/ci-deploy-dedup-2026-12-18.md`.
- [x] 2026-12-18 — unify Windows and Android build workflows; landed `b51016212`/`e16e93333`, state page `docs/agent/state/windows-installer-rebuild-2026-12-18.md`.
- [x] 2026-12-18 — scope coverage to changed source files; landed `ccddf0598`/`ade94f24d`.
- [x] 2026-12-18 — dev Pages behind main after deploy failed on a checkout flake; dispatched `deploy-pages.yml` run 1156 on green main `ec14bb317`; Pages now serves it.
- [x] 2026-12-18 — Windows shell defects from audit (chat `49b98553-4312-47b3-8323-8b627ddcdb26`): audit items 5–9, service-worker registration, update-offer honesty; land through Merge Train. Landed `58d7053e2` (2026-12-18).
- [x] 2026-12-18 — WIN-SHELL-UPDATER-1 queued (Phase 3, Kim's word): signed update metadata, launch check, visible waiting line, keeper applies only while idle with no save in flight, one proven update from an older build on real Windows; start in next free slot. Landed `89e3574d2` (2026-12-18).
- [x] 2026-12-18 — installed app display names to "Free Pedigree Project" (chat `a5c5ab92-26a8-46ac-ae8e-3c6888fb8505`) for Windows, Android and PWA; in-app top bar and page title stay. Landed `93aac205a` (2026-12-18).
- [x] 2026-12-18 → 2026-12-21 — Kim's own steps moved to the human Q queue in A3-5 (`src/domain/humanAttentionRegister.ts`): `account-sign-in-redirect-uris`, `account-oauth-two-device-proofs`, `device-apk-upgrade`, `device-windows-exe-run`, `device-real-device-smoke`, `device-calendar-final-check` and the rest. Dropped from my list; Kim will say when she is ready. (Kim, 2026-12-21)
- [ ] 2026-12-19 — one-off research project: artificial memory structures for AI agents, including personality and soft content. Folder `research/agent-memory/`; done: overview and bookmarks, memory palace leads; next: persona and soft-content leads, then deep dives and a revisit pass. Work it between polls until done.
