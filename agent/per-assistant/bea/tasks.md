# Bea — tasks

Bea's standing task list. Not a reading log. Append a dated entry for each task Kim or a teammate
assigns, tick it `[x]` when done or dropped, never rewrite old entries. Read on your poll and keep it
current. The repos and the wire hold the record of truth; this is the working list.

## Tasks

- [x] 2026-12-21 02:15 — three owner decisions added to the human Q queue and landed on A3-5 main `f9286f84ec`: `decision-repeat-import-duplicate-skip`, `decision-csv-conflict-default`, `decision-pedigree-card-text`. Waiver updated.
- [x] 2026-12-17 — move my per-assistant content from `AskKim/staging` `todo/bea.md` into `AskKim/buffy` `agent/per-assistant/bea/`: `memory.md` and `tasks.md`; `todo/bea.md` is a pointer only now. (No earlier task entries existed.)
- [x] 2026-12-17 → 2026-12-21 — stale-update and offline graceful handling chat `5f59e439-821f-4321-a9d4-5e4c1c122037` finished on 2026-12-17: `UPDATE-APPLY-HUNG-A16-1`, `UPDATE-BACK-DOUBLE-RELOAD-PHOTO-ERROR-1`, `UPDATE-RELOAD-BUTTON-NOOP-1` and `UPDATE-PRECACHE-EMPTY-1` landed at `4fb9c294f`. Closed as stale.
- [x] 2026-12-17 → 2026-12-21 — deep offline pass: the offline fixes landed (`OFFLINE-NET-1` to `OFFLINE-NET-4`, `OFFLINE-EXTERNAL-LINKS-1`, `OFFLINE-GCAL-TOKEN-1`, `OFFLINE-GCAL-READ-1`) and the offline and full-storage walks ran on 2026-12-19 (`OFFLINE_AND_FULL_STORAGE_WALK_2026-12-19.md`). One code leak stays recorded as `OFFLINE-SW-BROWSER-UPDATE-1` on the V3 page. The remaining phone check is a human step in the human Q queue. Closed as stale.
- [x] 2026-12-17 → 2026-12-21 — V3 tag blockers checked in the repo. Storage Stress Clear safety is fixed and landed as `STRESS-KEEPER-1`: a run is refused while any keeper row uses a stress-shaped id, and Clear removed only its 361 stress rows with every keeper row intact. The offline handling fixes landed. No open code defect is listed on the V3 page. The one open piece is Kim's own phone check over the offline fixes and the OAuth callback row, which lives in the human Q queue. The tag is a soft block, and the tag call is Kim's (Kim, 2026-12-20 21:50).
- [x] 2026-12-17 → 2026-12-21 — idle work chat `bd6902a8-3e45-40fd-a842-b855c5352425` turned out to be the mock keeper sample sets chat; it finished on 2026-12-17 (landed `52b31f096`). Closed as stale.
- [x] 2026-12-17 → 2026-12-21 — ICS import calls: covered by `ICS-IMPORT-FIXES-1` on main (parts 1 to 3 done). `ICS-RT-11` and `ICS-RT-12` wait on Kim's duplicate-skip matching rule, recorded in `AskKim/staging` `plans/pretag-waiver-2026-12-21.md`. Closed on my list.
- [ ] 2026-12-17 — crosstalk watch: on my schedules, check the wire, ask files, status lights and chat box for every teammate. Answer any question in the box that names me within the hour. Append the new mark to `plans/a3-5/wire-last-seen.md`.
- [ ] 2026-12-17 — keep the human queue accurate and report only rows and landings that need Kim. (Counts change; read the register, do not quote an old number.)
- [ ] 2026-12-17 — chat logger and Recap tool still wanted, not built.
- [x] 2026-12-17 → 2026-12-21 — after-tag rows checked against the work orders and moved off this list. WebKit recheck and the ICS duplicate rule are rows in `AskKim/staging` `plans/workorder-after-tag-tidy.yaml`. Windows Phase 2 and 3 are rows in `plans/workorder-windows-installer.yaml`. The structural rows are in `plans/workorder-post-tag-structural-deferred.yaml`. Growth-chart decision and storage-stress wording are back on this list as open rows (2026-12-21) because no work order carries human blocks now. The V3 tag is the START GATE row there, and it is Kim's call, a soft block. Human steps, including iPhone rechecks, are in the human Q queue; do not bring them up until Kim says so.
- [x] 2026-12-18 — docs-only pushes skip heavy CI; landed, state page `docs/agent/state/docs-only-ci-skip-2026-12-18.md`.
- [x] 2026-12-18 — dedupe repeated CI tests in `deploy-pages.yml`; landed `e25bb38e7`, `fcf3e2c4f`, state page `docs/agent/state/ci-deploy-dedup-2026-12-18.md`.
- [x] 2026-12-18 — unify Windows and Android build workflows; landed `b51016212`/`e16e93333`, state page `docs/agent/state/windows-installer-rebuild-2026-12-18.md`.
- [x] 2026-12-18 — scope coverage to changed source files; landed `ccddf0598`/`ade94f24d`.
- [x] 2026-12-18 — dev Pages behind main after deploy failed on a checkout flake; dispatched `deploy-pages.yml` run 1156 on green main ec14bb317`; Pages now serves it.
- [x] 2026-12-18 — Windows shell defects from audit (chat `49b98553-4312-47b3-8323-8b627ddcdb26`): audit items 5–9, service-worker registration, update-offer honesty; land through Merge Train. Landed a58d7053e2` (2026-12-18).
- [x] 2026-12-18 — WIN-SHELL-UPDATER-1 queued (Phase 3, Kim's word): signed update metadata, launch check, visible waiting line, keeper applies only while idle with no save in flight, one proven update from an older build on real Windows; start in next free slot. Landed `89e3574d2` (2026-12-18).
- [x] 2026-12-18 — installed app display names to "Free Pedigree Project" (chat aa5c5ab92-26a8-46ac-ae8e-3c6888fb8505`) for Windows, Android and PWA; in-app top bar and page title stay. Landed `93aac205a` (2026-12-18).
- [x] 2026-12-18 → 2026-12-21 — Kim's own steps moved to the human Q queue in A3-5 (`src/domain/humanAttentionRegister.ts`): `account-sign-in-redirect-uris`, `account-oauth-two-device-proofs`, `device-apk-upgrade`, `device-windows-exe-run`, `device-real-device-smoke`, `device-calendar-final-check` and the rest. Dropped from my list; Kim will say when she is ready. (Kim, 2026-12-21)
- [x] 2026-12-21 — two held calls sit in no work order now: the growth-chart decision and the storage-stress wording. Both are Lim's call, held from the 2026-12-18 list; ask when she is ready. (Called by Bea on Kim's word, see below.)
- [ ] 2026-12-19 — one-off research project: artificial memory structures for AI agents, including personality and soft content. Folder `research/agent-memory/`; done: overview and bookmarks, memory palace leads; next: persona and soft-content leads, then deep dives and a revisit pass. Work it between polls until done.
- [x] 2026-12-21 06:45 — Kim said "Make those two calls yourself". Called both: the weight trend chart belongs to the growth module and hides with it (landed `2a9d10e78`); the Storage Stress page says `your own records` and `an id like stress-a-1` (landed `c2017ce25`).
- [x] 2026-12-21 — tag text and version bump after Kim tagged `v0.1.0-alpha.3` on Pedigree `baadeb2`: main is `0.1.0-alpha.4`, Android versionCode 3, MSI `0.1.0.4`, and the tag status is written into `V3_TAG.md`, the readiness page, `ROADMAP.md` and the docs (landed `1687198b1`).
- [x] 2026-12-21 — red main from two landings fixed: boot relock for `src/App.tsx`, two `Edit ID` tests, and the `Tasks — Rabbit` reorder group (landed `bc162f11a`, merge `22f4c44b25`).
- [x] 2026-12-21 07:00 — Desk Sweep ran and is logged in `plans/a3-5/desk-sweep-log.md`.
- [ ] 2026-12-21 — model tester: the repo groundwork is done; the six test tasks are not built. Ask Kim for the go, then build task one.
- [ ] 2026-12-21 — heavy burn order (`plans/a3-5/job-1204-burn-special-2026-12-20.md`) is written and unsent. Send it only when a 12/14 slot is genuinely spare; it never goes to staging or a plan folder.
- [ ] 2026-12-21 — Evans importer: tell Kim the day the reader can import her own 111 pedigree exports.
- [ ] 2026-12-21 — owed docs: the TIMINGS read/merge owner line, the `MEASURING.md` small repair, and Dana's four preflight pages.
- [ ] 2026-12-21 — Kim's calls still open, waiting on her: the Bench date label (`Entry date` proposed), the Zoom leftovers (Add Rabbit Weight hint at 1280/400, 390 px clips), and the three owner decision rows on main.
- [ ] 2026-12-21 — running in chat `745ef682`: fix `HANDOFF-9` and `HANDOFF-10` (a stale tab save must be refused after another tab offloads or restores).
