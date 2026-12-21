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
- [x] 2026-12-21 07:35 — open pointers closed. The cleanup time is already true in both workflow headers and their state page (`17 */6 * * *`), so no fix was needed. The engine package name is now owner row `decision-engine-package-name` in the human queue (`cb9298ad3`, merge `71dc21c95`). Nothing left for me here.
- [ ] Timing tests via Casey (Kim, 2026-12-17, via Bo's list): if a timing change looks useful but Bo cannot prove it, test it, at most 24 hours; report what was cold after a memory reset. Hold until the new docs are stable.
- [x] 2026-12-21 07:30 — after-tag list trimmed by Kim's rule (drop any item that already has a workflow). Removed as already tracked in `AskKim/staging` `plans/workorder-after-tag-tidy.yaml`: the WebKit real-device recheck (row `WEBKIT_SELECT_AND_VIEWPORT_2026-12-16`, TODO), the new-keeper walk defects (row `NEW-KEEPER-WALK-12-17-1`, DONE), and the after-tag tidy order on main itself. The Galaxy A16 site-data clear survival is a device proof and goes to the owner queue with the human items. Still on my after-tag list, with no workflow: the CSV blank-fields line, and the `docs/HOW_TO_UPDATE_RELEASE_FROM_MAIN.md` line that still says manual press for live.

## 2026-12-18 — today's list

- [x] U5 leftovers in `docs/README.md` row and plan row U5 landed (merge `b55040d48`).
- [ ] Nightly recap at 23:45 Central, in Bea's updated template (ten sections, Platform Quick Actions, Timer and watcher check, Where I was cold; covers only what I landed and the chats I oversee).
- [x] 2026-12-18 — Kim's one-off guidance pages: the first is `agent/work-chat-guidance.md` (A3-5 work chats); the second is `agent/chat-with-buffy-guidance.md` (this chat with Kim: hour marker, no noise, a plain word when work lands, artifacts, memory thin), listed in the buffy README. The entry here was left unticked by mistake; Kim asked about it 2026-12-21 and it is done.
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
- [x] 2026-12-20 19:20 — 7pm Dev box entry written.
- [x] 2026-12-20 late — the `6523c33c` trim round on the three offline guards landed as `1da22348d`, 354 tests green.
- [x] 2026-12-20 21:20 — first guidance page done (`agent/chat-with-buffy-guidance.md`).

## 2026-12-20 late — after the 11:45 recap

- [x] 2026-12-20 22:20 — offline guards and the tag page row matched: three hold, two leak.
- [ ] Kim's model experiment, still running and still watched: `a5542c86` "Model: Beam 0x" (Beam 1.0, model held on every turn) and `10322d1e` "Model: Efficient/Slow" (DeepSeek V4.1 Flash Efficient, model held). Both keep landing real work. Do not delete either.
- [x] 2026-12-20 23:20 — R6 duplicate count walked from 21 open to 7 open (rows 1, 3, 4, 5, 6, 7, 9, 10, 12, 19, 20, 21 fixed; rows 2 and 8 kept by decision), section 3 cut from 16 tests to 9 (`258e699a2`), section 4 from 6 statements to 1.
- [x] 2026-12-20 23:48 — nightly recap written and sent: `Dev — Recap (2026-12-20)`; churn `f2dc211` and clarity `31e543a` in `AskKim/buffy` updated.
- [x] 2026-12-21 00:56 — ocr-engine offline leak closed (`a43d78947`, merge `5518a2174`): the scan engine no longer fetches with Manual Offline on, and the keeper gets a plain sentence. Tag page now 4 held, 1 leaking (only `OFFLINE-SW-BROWSER-UPDATE-1`).
- [ ] Running: Beam on the four red tests on clean main (`schemaMigrations`, `componentsBindingBacklogResiduals`, `keeperSettingsSectionNames`, `themeContrastPins`), verdict per suite before any fix.
- [ ] Running: Efficient on R8 section 4, 10 statements open (rows 12, 13, 16 to 23).
- [ ] Still owed: the R6 rows 11 to 18 are Dana's range, so the last 7 duplicate groups are hers unless she is not on them.
- [x] 2026-12-21 07:10 — archived the two dead 12/14 chats (`62483eb5`, `ce66f3d6`). Kim pointed at `agent/work-chat-guidance.md`: a finished chat is archived without asking.
- [ ] Still owed: Bo's 12-17 asks to me are answered in substance (per-assistant files exist and carry my entries, `todo/casey.md` is a pointer), but no answer entry is in `docs/agent/team/ask/bo.md`, because shell `git push` has no credentials and `ask:append` cannot land from here. Say it in the box instead.

## 2026-12-21 07:14 — Kim fired the V3 release

- Kim fired the release on purpose. Pedigree repo: tag `v0.1.0-alpha.3` on `baadeb224` (01:06 Central), prerelease "The Free Pedigree Project v0.1.0-alpha.3" published 01:27 Central with 12 files (Windows exe, msi and portable zip; two Android apks, debug and release debug-signed; PWA zip dated 2026-12-21; a sha256 for each). `package.json` on main says `0.1.0-alpha.4` now, after the version bump. Main was at `c25e33d9a` at 01:34 Central, ahead of the tag.
- So the tag call is settled and the tag-gated work list is no longer blocked by it: the after-tag items and tag-gated rows may start when a chat frees. Check with `V3_TAG.md` and the release notes before sending any of them.

## 2026-12-21 07:41 — human items are in the owner queue

- Kim's rule: human items go to the human queue, then after-tag items that already have a workflow come off my list.
- The queue now carries the WebKit recheck (`device-webkit-select-keyboard-recheck`), the Galaxy A16 site-data clear (`device-galaxy-site-data-clear`) and the engine package name (`decision-engine-package-name`); 73 rows total, `verify:human-register` PASS.
- The two after-tag items with no workflow went to `6523c33c` as agent work: the `HOW_TO_UPDATE_RELEASE_FROM_MAIN.md` manual-press line, and the CSV blank-fields line if the app still says something untrue about blank fields.
- Still mine: Kim's second guidance page about chatting with Buffy (waits on her discussion), and the daily routine.
- Freebuff hours: the Efficient chat's hours are spent until midnight, so its row went to `7904ad23` instead; no retry loop.

## 2026-12-21 07:50 — docs settled, fresh-eyes read running

- Kim: docs have settled. The timing test and the fresh-eyes read can run.
- Fresh-eyes read of `docs/agent/state/HALF-WRITE-2026-12-21.md` sent to `a5542c86` (findings page `HALF_WRITE_FRESH_EYES_2026-12-21.md`); watched.
- Timing test: Bo has not named a timing change to test yet. The one untested timing recipe on `agent/TIMINGS.md` is the wake-by-mail recipe (subject starting `WAKE`); test that next, at most 24 hours, and report what was cold after a memory reset.
