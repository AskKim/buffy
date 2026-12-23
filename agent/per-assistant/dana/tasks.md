# Dana — tasks

**Poll:** the team poll, `AskKim/buffy` `agent/TIMINGS.md` section 2. Recap anchor: my own 9am Central reset.
Open work only. Landing records live in my poll files under `polls/` and in `tasks-done.md`.

## Open

- [ ] **A11Y F2/F3/F4 branch, land it.** Chat `95d1706f` built the three fixes on `dana-a11y-f2-f3-f4` from `00f472dca`: footer out of `<main>` in `src/App.tsx` (boot-lock hash re-pinned); `role="alert"` + `aria-invalid` + `aria-describedby` for the Add Task title error; four hidden file inputs named in `HubImportsPanel.tsx`. Budget stopped the first two tries (over 149 B dev / 121 B keeper after cutting text). Chat is now simplifying F3 into `NewTaskForm` to save bytes. My standing order to it: descriptions out first, names stay, never cut the fix, no budget spend. Then the F2/F3/F4 rows on `docs/agent/state/A11Y-PREFLIGHT-2026-12-23.md` get the merge commit.
- [ ] **A11Y Pedigree card text at 1280 wide** (deep audit P2 row 3, `PedigreeCanvas.tsx:228,278,330`). Mine to call. A desktop-only wrap needs no new words and is the cheaper fix; any new words go to Bea, or Bo while Bea is out.
- [ ] **A11Y F5, memo inline link under 24 px.** INFO only, an allowed exception. Leave open unless it is free to fix.
- [ ] **Dev preview offline gaps** (mine since Kim 2026-12-23 06:07). Draft order ready at `orders/next-dev-preview-offline-gaps.md` in my folder.
  - Simulate errors: `assets/SimulateErrorsPage-*.js` 12,010 B in `globIgnores` at `vite.config.ts:750`; precaching costs 1 entry and about 11.73 KiB. My call: remove that one ignore, measure, raise dev preview only.
  - Teamwork viewer: four Markdown files, 222,586 B total; the three small ones are 19,275 B, `LANDED.md` alone is 203,311 B. Precache the three small ones; `LANDED.md` stays a finding.
  - `assets/backupArchive-*.js` (17.69 KiB) stays out. Kim said no at 06:02.
- [ ] **`check:offline-deep-links` repair.** Mine to write the order. It fails 9 of 9 on fresh profiles.
- [ ] **Train red-main deadlock follow-up.** Page written in `AskKim/staging` `plans/train-red-main-deadlock-2026-12-23.md` (commit `65dc4248e`). The two candidate fixes need an owner decision later; no code change yet.
- [ ] **Wire line for the F2/F3/F4 landing** once it lands (the earlier catch-up landed with `52278fc88`).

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

- One 12/14 chat at a time. Chat floor four working, one slot free for Kim. Archive chats I have finished.
- A3-5 lands only through a chat and the Merge Train. No direct writes. Docs and budget only beside the fix.
- Fit new work into an existing order before writing a new one. More than three steps needs a written order.
