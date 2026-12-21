# Findings pages: the upkeep line

**Last-Edited Timestamp:** 2026-12-21

**Started at Kim's word, 2026-12-20** ("sweep the 1,000+ accumulated A3-5 findings pages, most of which are stale, and add upkeep to keep them clean"). The sweep itself is on Bo's task list and needs a work chat. This page is the line that keeps the folder clean between sweeps.

## Why it matters

A findings page is read as a current fact about the app. It was written on one day, against one commit, and the tree moved after it. A keeper walk page that says "this control sits below the fold" is dangerous a week later if nobody re-reads it.

## The rule, for any assistant

1. **Every findings page carries its date and its base.** The date is in the file name (`..._2026-12-20.md`), and the first lines say the main commit the page was checked against, in the form "Source: main `<sha>` on 2026-12-20".
2. **A page that a change closes gets closed in the same change.** The chat that lands the fix adds the landed commit to the page and a line saying what changed, or marks the page CLOSED at the top. It never leaves a page saying "not fixed yet" once the fix is on main.
3. **A page with no live reader leaves A3-5.** Any file another AI platform loading the code does not need does not belong in `AskKim/A3-5` (Kim's decision line, 2026-12-19). Closed and historical pages move to `AskKim/buffy` `agent/archive/findings/`.
4. **A re-read either re-dates the page or closes it.** When a page is checked again, its Source line takes the new commit, and the page says what changed since the last check. A second check with no change is enough to close a walk page.
5. **No new page without a purpose line.** The first paragraph says what question the page answers and who acts on it. A page that answers a question nobody asks is not written.
6. **A decision line names who decides.** In a review page's table and in any cut that holds a file or a block back, the line says `Casey decides from the standing rules` or `Kim decides`. A bare `decision`, `waiting on a decision` or `needs a decision` is not enough: a size that Casey can rule from Kim's standing rules does not wait on Kim, and it must not read as if it does. Set by casey on 2026-12-20 from the `NEEDS_CLARITY.md` entry `"waiting on a decision" read two ways`.
7. **Mark a row only after reading the row.** A count line is not the rows. In a round that marks, closes or re-dates rows, read each row itself before writing anything, then count the section's rows against the count line in the same pass. Set by casey on 2026-12-21 from the `NEEDS_CLARITY.md` entry `a count line is not the rows`.
8. **Move any row still being worked off a findings page before its 24 hours end.** Before a finding page's 24 hours end, move any row still being worked into a plan file in `AskKim/staging`. Once nothing on the page is open, delete the page with its images. If a pruned page is later found to hold an open row, rebuild that row list from git history into a plan file, as was done for the R8 rows. Set by casey on 2026-12-21 from Bea's ruling in the Dev chat box at 12:24pm, after the 24-hour prune deleted the R8 review page with 15 rows still open.

## Where things stand

- The folder is `AskKim/A3-5` `docs/agent/findings/`. It has no README; a README there would be an A3-5 write, so it needs a work chat. This page is the rule until then.
- Owner: Bo. The full sweep, the closure of stale pages and the move of closed ones to `agent/archive/findings/` are on Bo's task list.
- Pages with an obvious reader stay where they are: the register, the work orders and the state pages point at findings pages, and those pointers are checked with the page.
