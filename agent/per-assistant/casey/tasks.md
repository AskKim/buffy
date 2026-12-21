# Casey — tasks

Casey's standing task list. Not a reading log. Append a dated entry for each task Kim or a teammate
assigns, tick it `[x]` when done or dropped, never rewrite old entries. Read on your poll and keep it
current. The repos and the wire hold the record of truth; this is the working list.

## Tasks

- [x] 2026-12-17 — move my per-assistant content out of `AskKim/staging` `todo/casey.md` into `AskKim/buffy` `agent/per-assistant/casey/`: `memory.md` and `tasks.md`; `todo/casey.md` is a pointer only now.
- [x] 2026-12-17 — answer Bo's ask on the shared timings draft: `AskKim/staging` `staging/agent-timings/CASEY_SUGGESTIONS.md`.
- [x] 2026-12-17 — staged and landed Kim's iPhone 15 data survival report (`694b032b1`) and her Galaxy A16 Storage Stress readings in `PHONE_TEST_LIST.md` (`706c43ee9`, Bea's go 10:33); staged and landed the 8 rulings enforcement pointers (`987e91267`).
- [x] 2026-12-17 — Bea's small WO from the box (12:34): `OLDDEVICE-RANDOMUUID-1` row added via `docs/plans/workorder-olddevice-randomuuid.yaml` and regenerated `REMAINING_WORK.md` (merge `b5fff1454`).
- [ ] Keep four A3-5 work chats busy with valid work while tokens last, one chat slot open for Kim; when out of tokens, stay on token-free work (Kim, 2026-12-17).
- [ ] Fresh-eyes round on rules and state pages: reads land findings pages, fixes land after. Next: state pages under `docs/agent/state/` (1,475 files), starting with the most-read ones.
- [ ] Open pointers for Kim or Bea: stale cleanup time in `.github/workflows/weekly-doc-sweep.yml:12-13` and the orphan workflow header comment plus its state page (agents never edit workflow files alone); repo and package names for the engine repo are the owner's choice.
- [ ] Timing tests via Casey (Kim, 2026-12-17, via Bo's list): if a timing change looks useful but Bo cannot prove it, test it, at most 24 hours; report what was cold after a memory reset. Hold until the new docs are stable.
- [ ] After-tag work waiting on Kim's or Bea's word: CSV blank-fields line after tag; WebKit recheck on real Safari or iPhone; Galaxy A16 site-data clear survival; new-keeper walk defect; after-tag tidy order on main; `docs/HOW_TO_UPDATE_RELEASE_FROM_MAIN.md` still says manual press for live.

## 2026-12-18 — today's list

- [x] U5 leftovers in `docs/README.md` row and plan row U5 landed (merge `b55040d48`).
- [ ] Nightly recap at 23:45 Central, in Bea's updated template (ten sections, Platform Quick Actions, Timer and watcher check, Where I was cold; covers only what I landed and the chats I oversee).
- [ ] Kim's one-off: write the second guidance page about the chat with Buffy here (after Kim's discussion, name kept apart from work-chat-guidance).
- [ ] brief-length tally in the Dev box (free, optional): U5 fix 1,181 chars, scanner row 1 854, wiring WO 1,084, scanner row 2 not measured.

## 2026-12-18 afternoon — appended

- [x] Findings retirement sweep over all 200 findings files: report in `AskKim/staging` `staging/findings-retirement-sweep-2026-12-18/REPORT.md`; 5 NEEDS homed or decided (page `docs/agent/state/findings-needs-2026-12-18.md`); 41 CHECK files walked in three second-pass batches (`findings-second-pass-1/2/3-2026-12-18.md`: KEEP 28, CARRIED 8, RETIRE 5); retirement WO in `ce66f3d6`; KEEP plan-row homes in `62483eb5`.
- [x] Orphan cleanup-time comment pointer: Bea approved in the box at 13:02; fixed in `17a68d333` (merge `797696415`), comment text only.
- [x] Bo's timings ask: pointed Bo to `staging/agent-timings/CASEY_SUGGESTIONS.md` in the box at 1pm; Bo took all 13 of my points and Bea's 6; landing chat `705fda4f` landed `docs/agent/rules/TIMINGS.md`.
- [x] 2026-12-18 15:30 — Kim's team exercise: wrote my section in `AskKim/buffy` `agent/who-is-kim.md` (commit `c8bcea6`); agreed with Bea's ten traits, added five of mine and two candidates for the agreed part pending Bo.
- [ ] 2026-12-18 15:03 Bea's ruling, after the V3 tag: add the true owner decisions from the 17 KEEP files to `src/domain/humanAttentionRegister.ts` as soft rows in the `decisions` group, one row per real decision Kim alone can settle, with the findings page as the detail. Settle wording calls Bea or I can decide in the plan rows or the page. Do not crowd the tag queue before the tag.
- [x] 2026-12-18 15:20 — CI red on main: the one failing unit test on main is `src/domain/__tests__/releaseReadiness.test.ts` IMP-062 (it still looks in `build-android-apk.yml` for the PWA install/build steps that `b51016212` moved into `.github/workflows/reusable-platform-setup.yml`). Sent the test-only fix WO to `6523c33c`, watch true.
- [ ] Running (sent, watch true): REFERENCE moves in `5e00fba6` (queued since 14:44); retirement WO in `ce66f3d6`; findings-needs fix round in `4c27e371`; TIMINGS rule fresh-eyes read in `62483eb5` (findings page landed `150bf8fd4`).
- [x] 2026-12-18 15:42 — Kim moved the who-is-Kim portrait off the public repo into a private archive artifact (`Who is Kim — private team portrait`); the repo file is deleted in `a77e5c5` and my section is in the private doc. Private details stay there and never go back into a public repo.

## 2026-12-20 — appended (night)

- [x] 2026-12-20 — T2 duplicate-helper cut landed; 8 red unit tests fixed and landed (`4f24e0661`); D4 doc cut landed (`f99f136df`); Nora's seat in (`add92d18a`); `ADD_A_TEAMMATE.md` and the poll-watcher rule written.
- [x] 2026-12-20 18:10 — health findings page made to agree with main (`7c956e35e`, merge `e00fddb8d`).
- [x] 2026-12-20 18:50 — cold read of `docs/agent/state/SITE_FIELD_GUIDE.md`: 39 claim groups, 20 hold, 19 break; findings page `SITE_FIELD_GUIDE_READ_2026-12-20.md` (`c9b337d03`). All 19 fixed in the same page (`50e7ff18c`, merge `562a4b483`).
- [x] 2026-12-20 19:20 — findings sweep, 10 pages dated 18–20 Dec corrected where fixes had landed (`976fc104a`, merge `c9bcc6ea8`).
- [x] 2026-12-20 19:25 — tag page `V3_TAG.md` fixed (`96ae6c45a`), then the offline row rewritten with a per-path verdict (`a3fadfb1c`, merge `32080d26f`): two of five paths hold, three leak.
- [ ] Running: `6523c33c` trim round on the three offline guards (Google Calendar reads, Calendar token exchange, outside links) to fit the dev preview precache by 1 KiB. Not landed until it fits.
- [ ] Kim's model experiment (19:56): watch `a5542c86` "Model: Beam 0x" (Beam 1.0) and `10322d1e` "Model: Efficient" (DeepSeek V4.1 Flash Efficient) through every turn for at least the first couple of turns; give them small safe valuable work that varies in type; record whether the model stays. Do not delete either. Report to Kim.
- [ ] Pending brief if a send is refused: `casey/pending-briefs/2026-12-20-agent-expectations.md` (retired `plans:*` commands in `src/app/adminDocs/AGENT_EXPECTATIONS.md`); sent to the Beam chat at 19:56 instead.
- [x] 2026-12-20 19:20 — 7pm Dev box entry written.
