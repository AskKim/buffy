# Bo — owner notes self-solve pass, 2026-12-22

Kim, 2026-12-22 07:07: "you know the self solve those questions additionally". So every owner note from
the walks of 2026-12-21 and 2026-12-22 was read against the decision log (`AskKim/A3-5`
`docs/decisions/decisions.json`), the repo's own floors and `docs/agent/state/MODULE_KEEP_OFF.md`.
Each note lands in one of three places: settled by a rule (stop asking), a defect to fix (a chat's
work), or a real call for Kim.

## A. Settled by a rule or a floor — stop asking, no work

1. **Hidden modules in the keeper build** (`feed`, `cages`, `cage-cards`, `growth`, `calendar`).
   From WALK-FEED-1 note 1, WALK-GROWTH-1 note 1, WALK-CAGES-1, WALK-CALENDAR-1 note 1, WALK-DASHBOARD-1
   note 4. Settled by `2026-12-14-five-hidden-modules-are-not-a-bundle` (feed and calendar),
   `2026-12-08-cage-cards-hidden`, `2026-12-21-growth-chart-decision` (growth) and `MODULE_KEEP_OFF.md`.
   They stay hidden. Bringing one back is one question at tag time, which is already on Kim's desk.
2. **Soft dividers at 1.43:1 and 1.59:1** (CONTRAST-1 note 4). WCAG 1.4.11 covers controls, and the
   repo's floor is text 4.5:1 and control borders 3:1. Card and divider borders stay soft.
3. **Narrow passing text pairs at 4.56:1 and 4.58:1** (CONTRAST-1 note 2). Above the 4.5:1 floor. No
   change; any later change to those tints must re-run `themeContrastPins.test.ts`.
4. **44 px floor on a fine pointer at 390 px** (TAP-TARGETS-1). The shared floor sits under
   `@media (hover: none)`. Touch only is the design; desktop sizes on a narrow window stay.
5. **Import keeps an unknown breed such as `Unicorn`** (IMPORT-WALK-1). Breeds are free text and the
   presets are suggestions; `2026-12-12-sample-breed-names-extend-the-presets` keeps names beyond the
   preset lists. The import must not block. At most it may add a gentle "not in the breed list" note.

## B. Defects to fix — self-solved, to send to chats as slots open

1. **Dark theme `Details` border 2.43:1** on Home (CONTRAST-1 note 3). Under the repo's 3:1
   control-border floor, so it is a fix, not a taste call.
2. **`Log Done` twice makes a duplicate maintenance task** on the same pen (WALK-FEED-1 note 3).
3. **Pen `+1` / `-1` does not move the feed batch**, so pen plus batch shows 151 lbs against 150 (note 5).
4. **Sample 50 lbs cage allocation has no pen feed link**, so the rollup starts at 0 (note 6).
5. **`TAG PHOTO FOOTPRINT` says `0 purged (lots preserved)`** when nothing was ever purged (note 8).
6. **A zero or empty quantity gets only the browser bubble**, no app word (note 9).
7. **`Log Done` toast says only `Task saved.`** and names neither the pen nor the next due date (note 4).
8. **Deleting the last weigh-in clears Weight to `Unweighed`** and loses the worksheet weight
   (WALK-GROWTH-1 note 2).
9. **Calendar phone cell calls the pre-kindling health check `Kindling`** (WALK-CALENDAR-1 note 4).

## C. Still Kim's call — left alone

- **Feed:** a separate `Out of Stock` chip, or keep depleted lots in `Low Stock` (note 7); an in-place
  `Edit` on an allocation row (note 2).
- **Growth:** tick labels `480d` next to `481d`; cohort rounding to nearest 7 days; phone ADG cards at
  390; compact chart at 390 (notes 3 to 6).
- **Calendar:** long holiday labels in 44 px cells; count pills as filters or plain counts; empty month
  wording (notes 3 to 5).
- **Dashboard:** what "Kindlings active" counts; remember the Tasks Open/Done choice; a `Show strip`
  control; Pedigree and Calendar doors on the hub (notes 1 to 4).
- **Wording pass, one job later:** `Edit Details or Pedigree` against a button called `Edit`; the backup
  banner above the record; the h1 on the animal page; `Frozen` and other small label seams.
- **Saved-data meaning:** the litter live count (`decision-breeding-litter-live-count`) and the BCS
  label 1 to 9 against a cap of 20.
- **Zoom:** 400 percent on a 390 px phone.

Next: send section B to chats as the floor allows, one order per chat, fresh words each time.
