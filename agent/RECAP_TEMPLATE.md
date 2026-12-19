SPDX-FileCopyrightText: 2024-2026 AskKim
SPDX-License-Identifier: AGPL-3.0-or-later

# Dev — Recap template

Shared recap template. Moved here from `AskKim/A3-5` `docs/agent/team/RECAP_TEMPLATE.md` on 2026-12-17 and merged with the earlier copy in this repo. The ten-section shape below is the newest A3-5 copy, including the alignment fix `c7fa81ed4` (it already had the timer and cold-file sections from `8d66ba4af3`), plus the Platform Quick Actions section added on 2026-12-17. On 2026-12-17 the scope was narrowed: a Recap covers only the work the writer landed and the work from the chat the writer oversees. Sanitize before appending: this repo is public.

## PART 1 — FOR HUMANS

What shape is a Recap. A Recap is the short dated page that says what your work and your supervised chat's work landed, what was learned about the site, what tests a keeper can ask for, what each platform needs next, and where the next run starts.

A Recap is titled `Dev — Recap (YYYY-MM-DD)`, the dates it covers. The word Queue never goes in that title: the queue is a different thing, and a Recap is not about it.

Keep this template, the newest Recap and the one before it. When a third is written, the oldest goes. First in, first out.

The ten sections below are the whole shape. Do not add an eleventh.

**Agent churn and needs clarity go in the two shared ledgers.** Agent churn is a chat that stalled, failed, went quiet, hit a limit or wasted a turn. Needs clarity is a rule that is unclear, missing or in conflict, or guidance that did not fire. Both go in the two shared ledgers in `AskKim/buffy`: `agent/AGENT_CHURN.md` and `agent/NEEDS_CLARITY.md`. At recap time, write each item into its ledger, not as a section of the Recap; the Recap names the items and points there. All three assistants add entries with their own name, and Casey works the repairs.

## PART 2 — FOR AI / DEVELOPERS

Copy the block below into a new page, fill it in, and keep the ten sections in this order.

Scope: report only the work you landed and the work from the chat you oversee. Other assistants report their own landings, so the same work is not written three times.

Agent churn and needs clarity are written to the two shared ledgers, not as sections of the Recap: `AskKim/buffy` `agent/AGENT_CHURN.md` and `agent/NEEDS_CLARITY.md`. At recap time, put those items there in the entry shape the file gives; the Recap names them and points there. Do not add them as sections here.

### The title line

    Dev — Recap (YYYY-MM-DD)

### 1. What Landed

One bullet per landing you landed or the chat you oversee landed. Leave other assistants' landings for
their own Recaps. Say what changed in the keeper's terms first, then the numbers if there are
numbers. Name the commit only if it matters. Keep every bullet worth reading on its own.

### 2. Architecture and Reusable Systems

What was built that a later piece of work will reuse: a rule with one name, a test that guards it, a
fixture set, a harness, a gate. Say the pattern, not the files.

### 3. Documentation for Agents and Other Buffies

What was written, where it lives, and what it lets the next agent skip rediscovering. One line each.

### 4. What I Learned About the Site

The things that were only found by doing the work. These are the most valuable lines in the Recap,
because they stop the next agent from learning them again.

### 5. Tests You Can Ask For

Each line: what the test is, what it proves, and the words to say to have it run. Plain words, no
command names.

- Full sweep. Runs every check the project has. Say: "run a full sweep".
- The gates. The standing checks that stop bad work landing. Say: "check the gates".
- Budgets. Boot size, chunk sizes, precache size, against their ceilings. Say: "check the budgets".
- Coverage. How much of the code the tests touch. Say: "what is coverage".
- Reflow. Every shipped keeper screen with a link or door at 400% and 200% zoom. Hidden modules and
  no-door screens such as the calendar are named and not measured. Say: "check the reflow".
- The fixture labels. Every import sample is named in the samples README with its origin and the
  "not real software" sentence. Say: "check the fixture labels".
- The edge-case data sets. The 22 JSON test barns, read by the messy-import and legacy-v4 restore
  tests. Say: "run the edge cases".
- The import round trip. Export a herd, import it back, compare. Say: "run the import round trip".
- The sync harness. Thousands of conflicting edits through the real merge. Say: "run the sync harness".
- The security scan. No key or `.env` file tracked in git, and no high-severity dependency advisory. Say: "check for secrets".

### 6. Waiting on You

Three groups, never one long list.

- Settled since the last Recap, so no action.
- In your queue already, so not repeated here.
- Needs your hands, with the path into the app, so you can go straight to it. Each item is also a
  row in `src/domain/humanAttentionRegister.ts`, the single owner queue, with its id, path or state.

### 7. Where It Stopped

What was running, what it was on, and what is first in line next. If the account hit a limit, say when
it resets.

### 8. Timer and watcher check

Proof the timer system is alive. Each assistant, at recap time, checks its own wake card: the wire
mark (main tip and time last seen), the next step, and the proof line. The channel page
(`AskKim/buffy` `agent/team/CHANNEL.md`) names three wake ways: a scheduled wake every 20 minutes, an event
watcher, and a background command. Timer state, next fire and last-fired times are platform-only and
are not recorded in the tree. If a known timer is off, missing, or overdue, say so plainly at the top
of this section. Do not read or write another assistant's wake card or timers; each assistant checks
only its own.

One line each:

- Wire mark. The main tip and the time last seen, from your wake card.
- Channel read timer. The wire and the Dev chat box are read on a timer, a couple of times a day.
- Wake ways. Scheduled wake every 20 minutes, event watcher, or background command.
- Watchers. Chat and app watcher counts and last-fired times are not recorded in the tree.

### 9. Where I was cold

Files from the reading schedule that I found I was not warm on: got wrong in the recall test, had
drifted in memory, or had not opened in a long time. One line each: the file, and what I had wrong or
forgot. If the reading schedule is not running yet, say so.

### 10. Platform Quick Actions

One line per combination that matters right now. Name the device or operating system, the browser,
and whether the app is installed or only open in the browser. Do not list the whole matrix: include
only the combinations in play now; the longer list is for later. Each combination is its own line:
Android Chrome not installed is a different line from iOS Safari not installed, from iOS Safari
installed, from iOS Chrome installed, from Windows PC Chrome, from Windows PC Firefox, and from
Android Firefox installed. For each line, give the one quick item or action needed most right now,
in the keeper's words. If a combination needs nothing, say installed or working. Keep each line to
one item.

- Android Chrome, not installed: open the app in Chrome and add it to the home screen.
- iOS Safari, not installed: open the app in Safari and add it to the home screen.
- iOS Safari, installed: check the data survives closing the tab.
- Android APK, installed: install the newest APK on the test phone.
- Windows PC Chrome: run the installer and sign in.
- Windows PC Firefox: sign in in Firefox and check the window stays.
- Android Firefox, installed: check the update notice shows once.
