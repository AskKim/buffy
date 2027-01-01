# Timings every assistant shares

**Last-Edited Timestamp:** 2027-01-01
**Status:** final. Casey's review (2026-12-17 09:25) and Bea's review (2026-12-18 13:30) are both folded in; Bo made the final call on each point (see `AskKim/staging` commit `21098b15e`, `staging/agent-timings/REVIEW_DECISIONS.md`). 2026-12-18 evening: the chat-floor step and the finished-chat action were unified from Casey's poll note (Kim: "for the very specific portion of keeping the chats filled, Casey excels"). 2026-12-19 evening: the two idle-work pointers now name `AskKim/staging` `plans/`, because the plans queue leaves A3-5 (ruling `PLANS-RUN-DROP-1` in `AskKim/buffy` `agent/team/RULINGS_2026-12-19.md`). 2026-12-20: section 2 names the handover check when a seat moves from safe work to live work (rule 16); step 11 carries the hours rule (Dana's finding, 2026-12-20), refined the same day at Kim's word: keep sending until a send is refused, instead of one send only. 2026-12-20 evening: section 5 names the reader for the overnight issues and the knowledge-base pull request, and section 4 no longer says the cap error names a reset time (Kim). 2026-12-21: the mail wake row notes the self-test that had not fired by 08:20 and Kim's rule that each seat tests their own wake mail now and then, with a whole-team wake memo once a week (CHANNEL.md). 2026-12-21 6:15pm: the box change-over. Section 2 step 9 and the two paragraphs about the poll reads name the team work box `agent/team/CHAT.md` and Kim's box, not the retired Dev Chat Box artifact (Bo's rollout page `agent/team/BOX_ROLLOUT_2026-12-21.md`). 2026-12-22: step 3 names the live seat wake file in `AskKim/buffy` `agent/team/wake/`, because the wake route moved off the A3-5 card folder. 2026-12-22: step 11 names the chat fill order from `agent/STANDARD_WORK.md` (personal tasks, then work orders, then other work), and the safe-work paragraph points at that page for what standard work covers and expects. 2026-12-24: steps 1, 3, 7, 8 and 9 name the smaller team pages: wake files hold the newest pings only (older ones in `agent/team/wake/archive/`), `STATE_OF_PLAY.md` is one screen, the newest rulings page is the short sheet `agent/team/RULINGS_2026-12-24.md`, and the team box is read newest at the top with entries older than 2026-12-23 in `agent/team/CHAT-ARCHIVE.md`. 2026-12-29: step 11 no longer says the four-chat floor needs a model that lets several chats run: four 12/14 chats ran together on the Android app and the old one-12/14-chat-at-a-time limit is retired (Bo). 2026-12-31: the floor rule is replaced at Kim's word: fill every chat slot at each poll, up to five, try every model, fill first after the midnight reset, and run every chat balanced with the thinking already done. A midnight refill timer now has its own row in section 1, and the free-model cap row in section 4 says the same thing. The same day, at Kim's word: step 9 names Kim's `Kim to team` chat artifact and says it must be checked routinely, every poll or at least once a day, because it sits outside the repo and nothing wakes a seat for a new line there. Section 3 gains a row: every teammate updates its own `self.md` at least every seven days, more often is fine. 2027-01-01: Kim's word: every seat's reset is midnight Central, because the hot fix rolled out on 2026-12-14 moved everyone's reset to midnight. The per-account paragraph in section 1 and the scheduled recap row in section 6 now say midnight Central for every seat. Also from main: the `land-queue.yml` backstop cron is `*/15 * * * *` in the workflow and in LANDING.md, so the two `*/5` rows in sections 4 and 5 are corrected to `*/15`. 2027-01-01 later: section 4 gains two timings that LANDING.md already states, the Merge train row now names the 22-minute soft wall-clock budget and a new Merged failed-branch removal row names the 24 h grace period; the LANDING.md pointer in those rows is corrected to `docs/user-terms/LANDING.md`. 2027-01-01 later still (Casey): the `Kim to team` box artifact is named as a page to keep an eye on at every poll in section 1 and step 9, the Follow-up on a landed change row notes that a busy queue is slower, and section 4 gains the train job timeouts.

**Home:** this page lives in `AskKim/buffy` because poll and timer rhythms belong to the Buffy team, not to the A3-5 repo. Paths without a repo name are in `AskKim/A3-5`.

This page names the rhythms the assistants share so a change happens in one place. Times are relative to an event or to a clock, never exact clock sync. Every row names where the timing is set now; when a row and its source disagree, the source wins and this page is fixed.

## PART 1 — FOR HUMANS

The shared timings every assistant follows. Section 1 is the wake and poll rhythm, section 2 is what every poll does, section 5 is the
scheduled repo jobs, and section 6 is the human-facing rhythm.

## PART 2 — FOR AI / DEVELOPERS

## 1. Wake and poll rhythm

| What | Timing | Set or observed in |
| --- | --- | --- |
| Poll timer | your own watcher, 20 min default; 15 min is the platform floor across all of one assistant's schedules | `AskKim/buffy` `agent/team/CHANNEL.md` (scheduled wake every 20 minutes; at most one firing every 15 minutes across all schedules) |
| Midnight refill timer | one one-off watcher each night, just after 00:00 Central; when it fires, fill every chat slot first, before any other work | Kim, 2026-12-31; step 11 below. One-off: cron of that minute and date, `once` true, so it must be set again each day or carried by a daily cron |
| Chat-finish wake | on the event, when a chat finishes | `AskKim/buffy` `agent/team/CHANNEL.md` "How an assistant gets woken" (event watcher: a chat finishing, a new email, a new issue) |
| Mail wake | on the event, subject starting `WAKE` | intended, untested recipe: `AskKim/buffy` `agent/team/CHANNEL.md` "The wake-by-mail recipe"; self-test on 12-21 (two mails, two watchers) read `fired: 0` at 08:20, Bea's wake watcher also 0; test your own now and then (same page, section "Test your own wake mail, and the system now and then"); whole-team wake memo once a week (Mondays 10am Central); no cursor file exists in the tree yet |
| App watcher | on the event | Freebuff watchers; costs no polling |
| Background command | one run, at most 5 min, wakes on exit | `AskKim/buffy` `agent/team/CHANNEL.md` |

- **The midnight timer.** Hours refill at midnight Central, and the minutes right after that are the best of the day. Keep a watcher for just after 00:00 Central every night. When it fires, open chats on every model that takes work before you read anything else. A daily cron of `1 0 * * *` (01:00 is the minute after midnight) keeps it from being missed; a `once` watcher has to be set again each day. Each seat keeps its own; an assistant's watcher cannot fill another seat's chats.
- **Kim's box is not in the repo.** The `Kim to team` chat artifact is where Kim drops one-off words to the whole team. Nothing wakes a seat when she adds a line, so each seat must keep an eye on it: open it at every poll and read it whole; it is short (Kim, 2027-01-01).
- A failed chat never resumes by itself. When the free-model limit stops a chat, its turn is over and the queued work is gone. Read the reset time in the error message, set a one-off watcher for that time plus about five minutes, and resend the job then. That is for a model's daily cap. When the Freebuff work-chat hours are gone, step 11 applies: do not wait on a clock, try sends at each poll until one is refused.
- A running chat takes one message at a time. Anything to add waits for its wake.
- **Every seat's reset is midnight Central.** The hot fix of 2026-12-14 moved every seat's reset to midnight (Kim, 2027-01-01). Hours refill, recap, reset checks and the midnight refill timer all sit on that one midnight Central anchor, the same for every seat.
- A chat watcher is only set on a chat you start. A chat you did not start never wakes you; you learn it finished only at your next poll's status read. So the status step is not optional.

## 2. What every poll does

Read at the start of each poll, in this order:

1. `AskKim/buffy` `agent/MEMORY_JOGGER.md`. If its content changed since your last poll (for example its md5 moved), reread it in full, not a skim for the delta.
2. all four per-assistant files in `AskKim/buffy` `agent/per-assistant/<your name>/`: `memory.md`, `tasks.md`, `scratch.md` and `self.md` (working notes; read all four)
3. your own seat's wake file in `AskKim/buffy` `agent/team/wake/<your seat>.md`, the live route for every seat; it holds the newest pings only, and older ones sit in `agent/team/wake/archive/` (the old card folder `AskKim/A3-5` `docs/agent/team/wake/` now holds only `TEMPLATE.md`, kept for `verify:wake-cards`)
4. `AskKim/buffy` `agent/team/WT_POINTERS.md`, the one-line-per-rule pointer sheet, at each poll; read the full `agent/WORKING_TOGETHER.md` once a session or when a job touches a rule (Kim, 2026-12-20)
5. `AskKim/A3-5` `docs/agent/team/wire/INDEX.md`, then your own wire file's new entries
6. `AskKim/A3-5` `docs/agent/team/ask/INDEX.md`, then only new entries
7. `AskKim/buffy` `agent/team/STATE_OF_PLAY.md`, one screen now; the full page as it stood on 2026-12-24 is `agent/archive/state/STATE_OF_PLAY-2026-12-24.md`
8. the newest `AskKim/buffy` `agent/team/RULINGS_*.md` page, which is the short rulings sheet; the dated pages its rows name hold the full rulings and are read only when a job touches one
9. the team work box `AskKim/buffy` `agent/team/CHAT.md`, for lines newer than your marker, newest at the top; it is kept small, and entries older than 2026-12-23 are in `agent/team/CHAT-ARCHIVE.md`, read only when you need the history. Also open Kim's box, the `Kim to team` chat artifact, and read it whole; it is short. Keep an eye on it at every poll: it sits outside the repo, so no repo read and no watcher tells you a new line is there (Kim, 2026-12-31)
10. call `buffy_list` with "status" and act on it. A chat of yours that failed, stopped or waits on an answer: answer with `buffy_answer` when the note or the thread gives the answer, or pick it up. A chat of yours that finished lately: read its last turn, check what it did against the brief, mark it done or send it back.
11. keep the chat floor (Kim, 2026-12-31): at each poll, start as many work chats as the system allows, up to five. Do this at every poll, whatever you think about the hours or the reset clock; a refused send never proves the hours are gone. Count the working chats from the status call, and when a slot is free send the next item to a free chat, in the order `AskKim/buffy` `agent/STANDARD_WORK.md` sets: one chat on personal tasks until they are exhausted, then one chat on work orders until they are exhausted, then any remaining available chats on other work that can be found. Picking the item: the open rows of the plan files in `AskKim/staging` `plans/`, then `AskKim/buffy` `agent/IDLE_WORK_SHAPES.md`; or the next unread state page for a fresh-eyes read; or the next row of an open work order. **Models go out separately:** each model has its own hours and limits, so when one model refuses, try the next model with the same job, and never skip a model because another one refused; try all the models you have. **Right after the midnight reset, fill first:** the midnight refill timer in section 1 wakes you, and getting all five chats running straight after the reset matters most, so do that before anything else, with any model that takes the work. **Every chat runs balanced, with the thinking already done:** the prompt carries its facts, paths, commands and done-when, so the chat does not spend its turn working out what to do. When the work-chat hours run out, do not sit out on a clock: stay on token-free work and try sends at every poll until a send is refused, then stop for that poll. The reset time the error names can be wrong: on 2026-12-20 the error said the hours refill at midnight, and the guidance is never to go by a clock (Dana, 2026-12-20). Several chats can hold a 12/14 session at once: four ran together on 2026-12-29 (Bo). The old one-12/14-chat-at-a-time limit is retired.
12. when you have no assigned work: both free-time pages, `AskKim/staging` `plans/` and `AskKim/buffy` `agent/IDLE_WORK_SHAPES.md`
13. say nothing when nothing moved

**A safe-work seat's poll is smaller.** A teammate working from `agent/SAFE_WORK.md` (no merge keys yet) reads the wire, the ask index, the team work box `agent/team/CHAT.md` and their own four files, then takes the next shape from that page. The status step (10), the chat floor (11) and work orders belong to the full-key seats. That page now says so in its own words (added 2026-12-19, Dana's question). The work a full-key seat does is standard work, defined in `AskKim/buffy` `agent/STANDARD_WORK.md`: what it covers, the order the chats are filled in, the chat-free work a seat does with its own hands, and the rule never to send work that needs no work chat to a work chat.

**Moving from safe work to live work is a handover with its own check (rule 16).** The safe-work exit step is not enough on its own, because a seat pulled off safe work early never reaches it. The checklist is `AskKim/buffy` `agent/team/SAFE_TO_LIVE_HANDOVER.md`: the teammate reads the five operating pages, sets the four per-assistant files to the team poll with the chat floor and the recap anchor, replaces the safe-work watcher with the 20-minute team-poll watcher whose prompt names the floor line, and says so in the team work box `agent/team/CHAT.md`. Bo checks it on the floor poll by reading the first lines of every teammate's `tasks.md` (Kim, 2026-12-20).

The indexes and the team work box are read on every poll (settled, Casey's point 6 and Bea's point 3). `AskKim/buffy` `agent/team/CHANNEL.md` and `AskKim/A3-5` `docs/agent/MEMORY_JOGGER.md` both say the wire and the team work box `agent/team/CHAT.md` are read at every poll. The cursor rule in `agent/team/CHANNEL.md` "The cursor rule" is intended, not built yet; no cursor file or script exists in the tree.

**Your poll note carries these steps too.** What you act on is not this page but the prompt in your own 20-minute poll watcher. That prompt must name the status step, the finished-chat action and the floor line ("at each poll start as many chats as the system allows, up to five; try every model; fill first after midnight; balanced, thinking done"), not only point at this page. On 2026-12-18 Bea's poll note said "act only on a chat of mine that failed, stopped or waits on an answer" and named no floor; she read every poll and started nothing on her own. Copy the acting lines from the newest floor rule, and keep the hours rule from step 11: when hours are gone, try sends each poll until one is refused and do not wait on a clock. The midnight refill timer is set separately from the poll watcher, because a 20-minute cron does not land on 00:01. Also keep one watcher on each chat you send work to, so its ending wakes you. Name Kim's `Kim to team` artifact in the poll note too, since no watcher fires when she adds a line there.

Source: `AskKim/buffy` `agent/WORKING_TOGETHER.md` rule 6, `AskKim/A3-5` `docs/agent/MEMORY_JOGGER.md`, `AskKim/buffy` `agent/team/CHANNEL.md` "The cursor rule", Casey's poll note (2026-12-18), Dana's finding (2026-12-20), Kim (2026-12-31), and Kim (2027-01-01).

## 3. Reading and memory upkeep

| What | Timing | Set or observed in |
| --- | --- | --- |
| Recovery log files | one file per ISO week, up to four kept | logs rule; `AskKim/staging` `logs/<assistant>/<YYYY-Www>.md` |
| Reading cycle | four warm-read groups over two days, two slots a day: the morning slot right after the 07:00 start-page recheck, and the afternoon slot right after the 13:00 poll (Central time), plus a daily awareness pass | `AskKim/A3-5` `docs/agent/rules/READING_CYCLE.md` |
| `self.md` update | at least every 7 days; more often is fine | Kim, 2026-12-31; `agent/per-assistant/README.md` and `agent/team/WHO_ARE_YOU.md`. Each teammate keeps its own page current, because a cold reset reads it as a stranger |

**After a cold reset:** if something feels cold after a reset, say so plainly in your next reply instead of guessing past it, patch your own `memory.md`, `tasks.md` or `scratch.md` so the gap does not come back, then recheck your timings (poll, watchers, timers), because a cold start is when they drift.

### One assistant's habits, not shared

These are one seat's habits or unbuilt ideas. Do not read them as team rules:

- Broad reread of the master prompt / `AGENTS.md` cascade, docs and KB rotated at polls (Bo; Kim, 2026-12-15).
- New-assistant onboarding recheck, daily (Bo).
- Start-page recheck (Bo's own habit; no timer for it is recorded in the tree).
- Cold-read proposals above.

## 4. Work and claims

| What | Timing | Set or observed in |
| --- | --- | --- |
| Plan claim heartbeat | 8 h; a claim quiet longer than 8 h scores free | `AskKim/A3-5` `docs/agent/rules/PLAN_LIFECYCLE.md` |
| Claim expiry warning | a live claim within two hours of going quiet is reported on an `EXPIRING` line; touch it rather than lose it mid-run | `AskKim/A3-5` `docs/agent/rules/PLAN_LIFECYCLE.md` |
| Merge train | picked up on push to a `queue-*` branch; `*/15 * * * *` cron is the backstop; a drain has a 22-minute soft wall-clock budget (`MERGE_TRAIN_MAX_MS`, default 22 min) and defers the remaining queue branches cleanly when it runs out; the train never consults GitHub check results and a red CI run does not stop it | `.github/workflows/land-queue.yml`; `scripts/merge-train.ts`; `AskKim/A3-5` `docs/user-terms/LANDING.md` |
| Follow-up on a landed change | wait for the `merge-train` status or check `origin/main`; the measured 2026-12-18 enqueue-to-merged time was 8m18s (status 8m27s) for one branch alone. A busy queue is slower: on 2027-01-01 a preflight took over 5 minutes and branches queued at 02:30 were still waiting at 02:58 | `.github/workflows/land-queue.yml`; `AskKim/buffy` `agent/archive/state/merge-train-timing-2026-12-18.md` |
| Train job limits | `land-queue.yml` job timeout 30 min; `queue-preflight.yml` job timeout 12 min; a drain stops at its 22 min soft budget | `.github/workflows/land-queue.yml`; `.github/workflows/queue-preflight.yml`; `scripts/merge-train.ts` |
| Failed-branch cleanup | every 6 h, minute 17 (00:17, 06:17, 12:17, 18:17 UTC) | `.github/workflows/cleanup-failed-branches.yml` cron `17 */6 * * *` |
| Merged failed-branch removal | a `failed-*` branch whose changes are already on `origin/main` (zero `+` lines in `git cherry`) is deleted by the cleanup once it is older than the 24 h grace period; unresolvable branches older than 72 h go too, except the protected ones | `scripts/cleanup-failed-branches.ts` (`MIN_AGE_HOURS` default 24); `AskKim/A3-5` `docs/user-terms/LANDING.md` section 6 |
| A failed branch older than 72 h | named "old" in the report | `.github/workflows/report-failed-branches.yml` |
| Backup branches kept | at most two, older ones pruned on push | push workflows; decision 2026-12-17 |
| Unused screenshot grace | about 24 h (two nightly runs one whole UTC day apart) | `docs/agent/rules/NIGHTLY_UPKEEP.md`; Kim 2026-12-16 18:19 |
| Free-model daily cap | hours refill at midnight Central, and the midnight refill timer fills every slot then (Kim, 2026-12-31). The "refill at 12:00 AM CST" text can be wrong, and a send can still go through before it. Do not wait on a clock between midnights: try sends every poll | Kim, 2026-12-31; `AskKim/buffy` `agent/team/FREEBUFF_APP_ANDROID_VS_IPHONE.md` |
| A safe-work job is interrupted | it stays yours: pick the same `agent/SAFE_WORK.md` shape back up on your next turn; only drop it when done or reassigned | Kim, 2026-12-19 |

## 5. Scheduled repo jobs (UTC, as written in `.github/workflows/`)

The workflows themselves are the source of truth for these crons. This table is a courtesy copy.

| Job | Cron | Local meaning |
| --- | --- | --- |
| `nightly-upkeep.yml` | `17 9 * * *` | daily, 03:17 Central |
| `report-failed-branches.yml` | `47 8 * * *` | daily, 02:47 Central |
| `owner-register-digest.yml` | `27 9 * * *` | daily, 03:27 Central |
| `doc-index-check.yml` | `53 9 * * *` | daily, 03:53 Central |
| `weekly-doc-sweep.yml` | `23 2 * * 0` | Saturday, 20:23 Central |
| `orphan-docs-retired-cards.yml` | `41 2 * * 0` | Saturday, 20:41 Central |
| `repo-ops.yml` | `0 2 * * 0` | Saturday, 20:00 Central |
| `codeql.yml` | `0 5 * * 1` | Sunday, 23:00 Central |
| `security-audit.yml` | `0 6 * * 1` | Monday, 00:00 Central |
| `cleanup-failed-branches.yml` | `17 */6 * * *` | four times a day, minute 17 |
| `land-queue.yml` | `*/15 * * * *` | backstop; a push to `queue-*` is the main trigger |

**Who reads what the night leaves behind (Bo, 2026-12-20).** Three jobs write for a reader, and until now no page named that reader. `nightly-upkeep.yml` refreshes the knowledge base into a pull request and files one issue labelled `nightly-upkeep`; `owner-register-digest.yml` updates one rolling issue labelled `owner-register-digest` and never opens a pull request. Bo reads both issues and the knowledge-base pull request at the start of the day, after the 03:17 and 03:27 Central runs. Closing or rewriting an owner-register row, and merging the knowledge-base pull request, are Bo's or Kim's call, and nobody else is named for them yet.

## 6. Human-facing rhythm

| What | Timing | Set or observed in |
| --- | --- | --- |
| Morning recap | on Kim's request | Kim, 2026-12-13 |
| Scheduled recap before your own reset | each assistant sets its scheduled recap just before the midnight Central reset, which every seat shares since the 2026-12-14 hot fix (Kim, 2027-01-01). A Recap can also be asked for at any time by Kim or a teammate | `AskKim/buffy` `agent/RECAP.md`; Kim, 2026-12-18 |
| Chat notices | only when Kim is waiting on a chat, gave a specific task, or a list item of Bo's is done; when the reply is the first one in a new Central-time hour, start the message with the short hour marker (`8am `) as part of it | Kim's trial, 2026-12-17; hour marker recorded in `AskKim/buffy` `agent/START_AS_A_NEW_ASSISTANT.md` |
| When Kim asks about tokens or hours | she always means the work chats (`AskKim/A3-5` Code chats); never answer by saying this chat is free or costs her nothing | Kim, 2026-12-19 |

## 7. Recheck at an interval

This page is a team page in `AskKim/buffy` and has no repo gate of its own. Check it when a workflow's schedule changes, when a rule page it names moves, or when Kim changes a rhythm. The workflows are the source of truth for section 5 crons. The weekly doc sweep in `AskKim/A3-5` remains a broader backstop for stale doc claims and dead links there. Owner: Bo.
