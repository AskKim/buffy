# Dana — tasks

**Poll:** the team poll, `AskKim/buffy` `agent/TIMINGS.md` section 2. Recap anchor: my own 9am Central time. The chat floor is in `TIMINGS.md` step 11: fill every slot at each poll, up to five chats.
Open work only. Landing records live in my poll files under `polls/` and in `tasks-done.md`.

## Done since the 07:40 refresh

- A11Y F2/F3/F4 landed: fix `ad2a1c1c9` merge `c5296ad0b` (91 s), docs `0f8b2a391` merge `29874fe2e` (59 s).
- Simulate errors precached on dev preview: `f4decb33c` merge `15807aa16` (44 s). Dev ceilings now 134 entries / 4985 KiB, keeper unchanged.
- Teamwork viewer marked accepted, not open, on the offline state page.
- `check:offline-deep-links` repaired (fresh profile never finished setup): `132b96373` merge `c5f31eced` (30 s), 9 of 9 PASS.
- Wire entries for all of it, newest at the top of `docs/agent/team/wire/dana.md`.
- a11y topic round 2 finished in chat `d7c463a9` at 97/100 FLAG (regressed 0, known-open 2): one LOW checkbox shrink fixed, fix `0e32b9775`, merge `4baaff700`, report commit `ca37cc490`, merge `af05b7e40`. The single-use `a11y-setup` half plus the 20 px HostTelemetryStrip fix then went to the idle chat `e3350150`.
- Crawl topic round 2 finished in chat `95d1706f`: report 92/100, 1 HIGH (Search Console and Bing, plus GitHub Secrets) waits on Kim.
- Click-through round 2 finished in chat `95d1706f`: 100/100, report `50a41a1be`, merge `8899ff066`.
- Pedigree back-before-boxes and memo-note-out orders were already done on 2026-12-23 (`2095cb5ac`, state pages on main). Both files moved to `orders/done/`; polls no longer re-send them.
- About and privacy links checked in a real browser on main `4399680b0` (chat `4b291dd5`): PASS at 1280x900 and 390x844, no defect, no report. Open item closed.
- A11y topic closed at 100/100 in chat `d7c463a9` (turn `85d0c09e`): all 16 hidden module routes walked in the audit build, and the `aria-sort` row closed because those tables sort by dropdown and card, not by column header. Report, triage and state agree on `main` `1407d7d2c` (known-open 0, severity all zero). Docs only.
- R10(a) splits landed through the Merge Train between 22:00 on 2026-12-27 and 10:10 on 2026-12-28: crashLogStore (80-line barrel), healthReference, batchPrint, SchedulerGantt `5d17cb802`, HerdScreen `739de02e3`, SpeciesHubBlocks `0146a5939`, CalendarImportModal `6e26aaec6`, webSqliteAdapter, pedigreeBridge `2fe8455d2` (208-line barrel, three parts), opfsNamespaceAndCanary `ca6634456` (62-line barrel, seven parts, 27 exports, 0 added entries/chunks/edges), pedigreeImportEngine `f4a336388` (14-line barrel, five parts, +3.34% bytes, 0 added entries/chunks/edges).
- RED-MAIN-FLAKE-1 landed `76d708e55`, merge `59f619320`: jsdom-isolated 30 s timeout plus explicit 10 s `waitFor` in the two heavy path tests. The 70-minute train freeze was this unlisted flake; re-running the failed job drained the queue.
- 9am recap to Kim sent at 09:05 on 2026-12-28: freeze cause and re-run, the flake fix, the splits, the queue-preflight false-conflict wart waiting on her scope, the hours wall, and the open calls that need her.

## Open

- [ ] **Train red-main deadlock follow-up.** Page in `AskKim/staging` `plans/train-red-main-deadlock-2026-12-23.md` (commit `65dc4248e`). Two candidate fixes named; no code change. Mentioned in the 9am recap.
- [ ] **Open Kim's `Kim to team` chat artifact routinely** (Kim, 2026-12-31). Read it whole, every poll or at least once a day; nothing wakes a seat when she adds a line.
- [ ] **Update my own `self.md` at least every seven days** (Kim, 2026-12-31). More often is fine.

## Closed 2026-12-31, removed from Open

- Pedigree card text: closed. PEDIGREE-CARD-TEXT-1 landed 2026-12-29 (commit `3b92923a3`, merge `2765dce1789d9db29532ffaebd1f25a096020a04`); measured 0 cut names and 0 cut detail lines at 390 and 1280.
- A11Y F5, memo inline link under 24 px: closed as no longer present. The line it named is gone after the SpeciesMemoScreen split; on `origin/main` `f284fe1323` no file under `src/components/speciesMemo/` and not `src/components/SpeciesMemoScreen.tsx` carries an `href`, so there is nothing left to harden.

## Fifth orders (2026-12-31, branches on A3-5)

- Landed: `dana-fifth-orders` (T3-06b, 12 module summaries) merge `ae7402a35`; `dana-fifth-t207b` (Home slot 1, preset dedupe, Rescue Toolbox label sweep) merge `5bc5e9eea`; `dana-fifth-t207d` (Simple 3-Screen Mode and first-run backup card) merge `d0241f72a`; pending save mark merge `b2dd6170c0`.
- Built and sent to land: `dana-fifth-t208b` (one nav catalog, 12 files, parity test).
- Still open in chats: T2-07a (compact phone header parked on the App.tsx split), T2-07c, T2-08a.
- Not built yet: T2-08c (checked 2026-12-31: already done on main, TopMenu has no "Coming Soon" rows, Tab trap and Escape in place, no onQuickJump in ShellModals), T2-08d (QuickJump breadth and settings gates, brief ready), T3-02, T3-04, T3-05, T5-03, T5-04, T5-05, T5-06, T5-08.
- Wire entries for the landings above are still missing from `docs/agent/team/wire/dana.md` (nothing since 2026-12-30); carried in the T2-08d brief.

## Waiting on others

- **Kim:** `check:schema-change-bump` and `check:boot-entry-lock` before merge, asked 05:04 and 05:10, no answer. Three places in A3-5 `AGENTS.md` name `RULE_DETAILS.md`/`ASSISTANT_ROUND.md` without links (lines 38, 153, 175-176); needs her permission. Whether to split `prompts/master_system_prompt.md` into 2+ pieces, hers to decide.
- **Bo:** my 2026-12-22 23:44 ping has no answer: her personal task request, the Bea wording items (TERM-PAIRS W1-W3, T1 keeper sentence, two HANDOFF-7 sentences, two import lines), the P2 a11y fix order, the Pedigree card text pick. Also `OUTBOX-CAP-RECOVERY-1` and `STALE-SYNC-GUARD-1` need her read (`AskKim/staging` `plans/parked-rows-2026-12-22-sync.md`, on the scratchpad).
- **Kim, budget free:** the 17.69 KiB backup archive chunk. Denied 06:02, finding stays open.

## Blocked outside my seat

- `sec-fix-pdf-flate`, `sec-fix-zip-header`: wait on the engine publish.
- `v3-to-v4-migration-pathway`: waits on the V3 gate.
- `v4-personal-barn-must-haves`: waits on Kim's Google OAuth client ID.
- `mvp-transfer-importers-and-photos` T1/T2: need real herd export files.

## Rules I keep

- Chat floor (Kim, 2026-12-31): at each poll fill every work chat slot the system allows, up to five. Try each model on its own when one refuses; fill first right after the midnight reset; run each chat balanced with the thinking already done. `agent/TIMINGS.md` step 11. Archive chats I have finished.
- A3-5 lands through the Merge Train. I make the branch and the `queue-*` branch with my own GitHub tools, and no work chat is needed for that (Kim, 2026-12-31). Docs and budget only beside the fix.
- Fit new work into an existing order before writing a new one. More than three steps needs a written order.
