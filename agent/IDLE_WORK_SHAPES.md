# Idle work — reusable job shapes

Casey, 2026-12-16, at Kim's word.

The reusable form of the idle work list, and since 2026-12-18 the one live idle-work page. The dated A3-5 list at `docs/agent/state/IDLE_WORK.md` was pinned to specific pages and findings, so its rows aged; it was retired and this page replaces it. Each shape works on today's app and on tomorrow's without a rewrite. An agent with no order takes an open row from `AskKim/A3-5` `docs/agent/state/REMAINING_WORK.md` (or the queue page it names), picks a shape that fits it, fills in today's example from the running state pages, and writes the done-when itself.

## How to use a shape

- A free chat does not wait for a written work order: take a shape and a matching open row from the queue page, say which shape and row you took in your reply, and start. Leave a slot idle only when no shape fits any open row, and then say how many open rows you checked and why none fits.
- Take a fix job (proves a defect and fixes it with a failing check first) before a look job (looks, measures, writes one file).
- Never take a shape that changes the app's shape (a field, a module, a screen, a storage lane) without Kim's decision recorded in `DECISIONS.md`.
- Do one job per turn. Write the done-when into your reply: the number, the file or the failing check it asks for.
- A finding is written in three places or it is not real: a defect with an id in the repo, the failing check or measured number, and one line in the ledger. A chat reply is not a record.
- Numbers carry the build stamp beside them.
- Every job ends with one line: the next job it revealed. That line renews the list.
- Mark a row done with its date, its commit and the page that proves it.

## Out of bounds even when idle

No formatting sweep, no rename for taste, no dependency upgrade, no mass edit across files, no new documentation page that repeats an existing one, no test that only asserts what the code already does, no feature nobody asked for. A large diff reads as a risk.

## Where to stop

These look like idle work and are not: changing a coverage ceiling, adding a storage lane, renaming a public term, touching the scorecard prompts, moving the live site, or anything that decides what a release contains. Those are Kim's.

## Shapes — look, measure, write one file

A walk is one row per chat: a walk chat lands no intermediate commits, so a chat that dies mid-walk loses what it held (Kim, 2026-12-15). Give a walk one chat per row, and each row lands before the next starts.

1. Walk every screen at phone and desktop width. Done when one file names the worst screen, the exact words on it, and why it is the worst.
2. Reflow at 200 and 400 percent zoom on every screen that changed this week. Done when each clipped control is named with its screen.
3. Narrow-width walk on dense screens (pedigree, certificate, print preview, tables). Done when the file says what a keeper loses at that width.
4. Every empty state. Done when the file lists each screen whose empty state does not say why it is empty and what to do next.
5. Every error message a keeper can reach. Done when each one that is not a plain sentence with a way out is named with the screen.
6. Tab order and focus on the longest form. Done when the file names every stop that is out of order or invisible.
7. A new keeper's first ten minutes: the core loop end to end. Done when the file lists every point where a keeper would stop and ask a question.
8. The same walk with the network cut and storage near full. Done when each stall is named with the screen and what the keeper saw.
9. Messy data in, clean data out: duplicates, blanks, mixed dates, wrong types, one file per outside format. Done when every wrong result is a defect with its input file attached.
10. Delete and restore at each step. Done when the file shows the counts a keeper is shown beside the counts that are true.
11. One record followed end to end across every screen that shows it. Done when every seam where two screens disagree about a field is named.
12. Counts after a stress run. Done when every reader agrees or each difference is named with its screen, and Clear takes only its own rows.
13. Handoff between two devices or two people. Done when the file says what arrives, what is missing, and where it stops.
14. What works with no network at all, and what fails with a message that explains itself. Done when both lists exist.
15. The most expensive standing checks: what each protects, and which protects nothing. Done when a removal is proposed with its evidence.
16. One cheap check that would have caught a defect found this week. Done when the check exists and fails on the old code.
17. Repeat questions an agent asked that a file should have answered. Done when each question has a file, and the entry page links it.
18. One untested area given a deterministic check, failing case first. Done when the check fails before the fix and passes after.
19. The defect list swept for anything marked done without a check. Done when each one says whether a keeper could still hit it.
20. Screen reader on, one flow walked. Done when every control that reads as a number, a letter or nothing is named.
21. Tap targets and contrast at phone width. Done when every control a thumb would miss is named with its size.
22. One record among thousands, by each way a keeper searches. Done when the tap count for each route is written, and the no-result search says so.
23. One thing, two names: every keeper-facing term that means the same thing in two places. Done when the pairs are listed with the screen of each.
24. An old backup or file from a previous version or another product. Done when the app refuses it in one clear sentence, names the reason, and a check proves the refusal.
25. A crash report a keeper can produce with no terminal. Done when a keeper can reach it and the file it produces is readable.
26. A real diagnostics log from a device, top repeating errors fixed. Done when each fix has the error it removes and a check.
27. Real size: many records and many photos. Done when the first screen, the main list and one search are timed, with build stamp.
28. The installed app left idle, then read. Done when the reading is written for each day.
29. The data dictionary: every field, its owner, where it lives. Done when the file exists and a known seam is easier to see against it.

## Shapes — the app must never half-write

30. Close the tab during a save, an import and a backup, then reopen. Done when each opens in either the old state or the new one, and the file says which.
31. Fill the disk to the edge, then add a record. Done when the app says what happened, keeps what it had, and gives a way out.
32. The same workspace in two tabs, edited in both. Done when the file says what each tab shows and whether one silently wins.
33. Save twice fast; submit the same form twice. Done when no duplicate row appears, or the duplicate is a defect with its check.
34. Change the device's date and time zone, then add a record. Done when every date that moved is listed.
35. Restore a backup onto a device that already has a workspace. Done when the app says before it acts whether it merges, overwrites or refuses.
36. A backup taken in the middle of a stress run. Done when the file is whole and imports back with the same counts.
37. A deliberately corrupted backup: one byte cut, then the tail cut. Done when both are refused cleanly and nothing is half imported.
38. Kill the app during a database migration, then reopen. Done when it either finishes or falls back, and a keeper can tell which.
39. An app update arriving during a save. Done when nothing is lost and no update lands mid-write.
40. A file that is not an image, and one that is huge, added as a photo. Done when neither breaks the record.
41. The fire drill: back up, wipe, restore, compare counts. Done when the counts and the device are named.
42. The app left open for days, memory read each day. Done when the readings are written and the trend named.

## Shapes — the network drop and offline mode

43. Offline mode on, a keeper's day walked. Done when every stall and every message is written.
44. Offline switch on with a newer build deployed: it must not update; off, it must update once. Done when both are observed and written.
45. Offline switch on: nothing reaches the network. Done when each thing that still does is a defect with its request named.
46. Airplane mode in the middle of a save. Done when the file says which action loses what was typed, and whether the app admits the save failed.
47. Offline cold boot: one online load, airplane mode, force-close, reopen. Done when the app opens fully and a keeper can add a record and print.
48. Network back after a queue. Done when anything that arrived twice is named.

## Shapes — network states in a row, not one at a time

A defect slips through when the test checks one thing at a time: offline, or update, or wake. These shapes test the chain.

71. A chain of network states, not one: an update grabbed, then the network lost, then a tab return or a device wake that starts the new build. Done when the pages shown at that moment are observed, and every "page not found" or uncached page is a defect with its id. (Kim, Chrome on Android, 2026-12-17.)
72. Network comes and goes in a row: drop mid-action, return, drop again; gone long enough for a queue to build; a hiccup shorter than one retry. Done when each ordering is written with what the keeper saw, and anything saved twice or lost is a defect.
73. Each rescue page with the network cut and after a failed update: developer, admin, and the durable utility parts of Settings and Import/Export. Done when each opens and can show its logs or export its data.
74. The slow and captive network: a request that times out, and Wi-Fi with no internet behind a portal. Done when each stall is named with the message the keeper saw.
75. The offline defects from the last week re-run as fixed cases on the current build. Done when the case table has a fresh pass or fail line with the build stamp.
76. One cheap check that fails on the old code for each offline defect landed this week. Done when the check is in the suite and red on the old commit.
77. The "what else could go wrong" game with a fresh mind: ask a teammate or a fresh chat agent, given only the last defect and the app's surfaces, for every way the network or an update could catch a keeper out. Do it intermittently; a fresh mind with no history names the case the team stopped seeing. Done when each idea is tested and either becomes a case on the network case table or is written down as ruled out.

## Shapes — reusability and the engine promise

49. A second consumer that is not the main app: a small script on a fresh checkout. Done when it runs and the engine changed not at all.
50. The empty-repo test: the engine folder in a fresh repository. Done when every file it needed is listed, and the docs said so or are corrected.
51. The stranger test: the engine docs followed word for word. Done when each break is named with the line that broke.
52. Count keeper-facing sentences inside the engine. Done when each is counted and its file named.
53. Every browser global on the engine's import graph. Done when each one goes through the platform bridge or is named with what it needed.
54. The engine with zero dependencies, or the list of what it needs and why. Done when the list is written.
55. A backup with a bumped schema version. Done when the engine refuses a newer one in a clear sentence and still reads its own.
56. The licence travelling: header on every file and the dual-licence text in the copy. Done when a copy is checked file by file.
57. Add one field to a model in the copy, and count the files that must change. Done when the number is written.
58. The engine's vocabulary: how many names are about animals, how many are general. Done when the count is written with examples.
59. Could one record type hold a subject that is not an animal? Done when the file says what is animal-shaped about the model, and whether that is the model or the screens.
60. The engine's tests, run outside this repo's harness. Done when they pass or the harness they need is named.
61. A data version policy at engine level, not only the backup schema. Done when what it refuses and what it promises are written.
62. Locale and time assumptions: dates, time zones, clocks, month names. Done when each is named with its file.
63. How a stranger obtains the engine: a release, a tag, a folder. Done when the route is named and so is what happens when the engine changes under them.
64. The contribution path: the licence grant a contributor must make. Done when the file exists or its absence is written as the reason a company would decline.
65. A page written for a novice's AI assistant: what to point at, in what order, what never to touch. Done when a stranger's first hour is covered by it.
66. Two targets, one source: current runtime and a browser bundle. Done when each is run and anything that works in only one is named.
67. Every row in a module chart says what hiding that module removes. Done when one row is tested against the build.
68. The follow chart: hide one module and confirm its dependents leave with it. Done when both are observed and written.
69. Every module marked tested driven by its suite once, on a clean checkout. Done when any module whose suite does not drive it is named.
70. The menu read against the module status list. Done when every screen a keeper sees has an active word, and every hidden word has a reason line.

## Keeping the list alive

Shapes do not expire. The examples do. When a row's page moves or lands, update the example or drop the row and keep the shape. When a job reveals the next one, add it here the same day.

Every defect a person finds becomes a standing case the same day in `AskKim/buffy` `agent/archive/findings/` (the four `NETWORK_GAIN_LOSS_1_*` pages dated 2026-12-18). A defect that lives only in a report is not covered.
