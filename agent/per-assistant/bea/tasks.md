# Bea — tasks

Bea's standing task list. Not a reading log. Append a dated entry for each task Kim or a teammate
assigns, tick it `[x]` when done or dropped, never rewrite old entries. Read on your poll and keep it
current. The repos and the wire hold the record of truth; this is the working list.

## Tasks

- [x] 2026-12-17 — move my per-assistant content from `AskKim/staging` `todo/bea.md` into `AskKim/buffy` `agent/per-assistant/bea/`: `memory.md` and `tasks.md`; `todo/bea.md` is a pointer only now. (No earlier task entries existed.)
- [ ] 2026-12-17 — oversee stale-update and offline graceful handling fix chat `5f59e439-821f-4321-a9d4-5e4c1c122037`; after its current turn, send Kim's later asks: audit every page in the stale state, atomic precache-before-activate update, sessionStorage note to reopen the pending screen after reload, and the network-back retry notice; then run an aggressive offline and update test pass.
- [ ] 2026-12-17 — after the offline fix lands, run a deep aggressive pass over all offline handling and hybrid in/out network cuts (cold open offline, navigation offline, missing route chunk offline and online, update while offline and on return, saves/import/export/print/photo cut mid-action, tab close/reopen, reload during a cut, queue/sync on return, every page in stale/offline state), with re-passes on each fix. No V3 tag until clean.
- [x] 2026-12-17 → 2026-12-21 — V3 tag blockers checked in the repo. Storage Stress Clear safety is fixed and landed as `STRESS-KEEPER-1`: a run is refused while any keeper row uses a stress-shaped id, and Clear removed only its 361 stress rows with every keeper row intact. The offline handling fixes landed. No open code defect is listed on the V3 page. The one open piece is Kim's own phone check over the offline fixes and the OAuth callback row, which lives in the human Q queue. The tag is a soft block, and the tag call is Kim's (Kim, 2026-12-20 21:50).
- [ ] 2026-12-17 — oversee idle work chat `bd6902a8-3e45-40fd-a842-b855c5352425` job 48 (network back after a queue).
- [ ] 2026-12-17 — collect Kim's calls from the ICS auto-add to CSV walk: Auto add animals/tasks, name/sex/placeholder/dedupe rules, 4-month window meaning, repeated imports and own-CSV idempotence, whether herd CSV should carry tasks, breedings and parentage.
- [ ] 2026-12-17 — crosstalk watch: check status lights, wire, ask index and chat box tail on the two schedules; answer Bo or Casey in the box within the hour when a question names me; append the new mark to `plans/a3-5/wire-last-seen.md`.
- [ ] 2026-12-17 — keep the human queue accurate: 64 open owner-register rows (10 hard, 54 soft); report only rows and landings that need Kim.
- [ ] 2026-12-17 — chat logger and Recap tool still wanted, not built.
- [ ] 2026-12-17 — after the tag: growth-chart decision, WebKit ruling, storage-stress wording, V3 tag, Phase 2/3 wait. (iPhone rechecks are a human step in the human Q queue, moved 2026-12-21; do not bring them up until Kim says so.)
- [x] 2026-12-18 — docs-only pushes skip heavy CI; landed, state page `docs/agent/state/docs-only-ci-skip-2026-12-18.md`.
- [x] 2026-12-18 — dedupe repeated CI tests in `deploy-pages.yml`; landed `e25bb38e7`, `fcf3e2c4f`, state page `docs/agent/state/ci-deploy-dedup-2026-12-18.md`.
- [x] 2026-12-18 — unify Windows and Android build workflows; landed `b51016212`/`e16e93333`, state page `docs/agent/state/windows-installer-rebuild-2026-12-18.md`.
- [x] 2026-12-18 — scope coverage to changed source files; landed `ccddf0598`/`ade94f24d`.
- [x] 2026-12-18 — dev Pages behind main after deploy failed on a checkout flake; dispatched `deploy-pages.yml` run 1156 on green main `ec14bb317`; Pages now serves it.
- [x] 2026-12-18 — Windows shell defects from audit (chat `49b98553-4312-47b3-8323-8b627ddcdb26`): audit items 5–9, service-worker registration, update-offer honesty; land through Merge Train. Landed `58d7053e2` (2026-12-18).
- [x] 2026-12-18 — WIN-SHELL-UPDATER-1 queued (Phase 3, Kim's word): signed update metadata, launch check, visible waiting line, keeper applies only while idle with no save in flight, one proven update from an older build on real Windows; start in next free slot. Landed `89e3574d2` (2026-12-18).
- [x] 2026-12-18 — installed app display names to "Free Pedigree Project" (chat `a5c5ab92-26a8-46ac-ae8e-3c6888fb8505`) for Windows, Android and PWA; in-app top bar and page title stay. Landed `93aac205a` (2026-12-18).
- [ ] 2026-12-18 — remaining pre-tag structural work: batch queue (one train run several branches), group small verify scripts.
- [ ] 2026-12-18 — post-tag/V4 deferred: two-shard unit suite (2 workers max), move non-durable notes out of main repo, per-chat claims.
- [x] 2026-12-18 → 2026-12-21 — Kim's own steps moved to the human Q queue in A3-5 (`src/domain/humanAttentionRegister.ts`): `account-sign-in-redirect-uris`, `account-oauth-two-device-proofs`, `device-apk-upgrade`, `device-windows-exe-run`, `device-real-device-smoke`, `device-calendar-final-check` and the rest. Dropped from my list; Kim will say when she is ready. (Kim, 2026-12-21)
- [ ] 2026-12-19 — one-off research project: artificial memory structures for AI agents, including personality and soft content. Folder `research/agent-memory/`; done: overview and bookmarks, memory palace leads; next: persona and soft-content leads, then deep dives and a revisit pass. Work it between polls until done.
