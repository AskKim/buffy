# Timings every assistant shares

**Last-Edited Timestamp:** 2026-12-21
**Status:** final. Casey's review (2026-12-17 09:25) and Bea's review (2026-12-18 13:30) are both folded in; Bo made the final call on each point (see `AskKim/staging` commit `21098b15e`, `staging/agent-timings/REVIEW_DECISIONS.md`). 2026-12-18 evening: the chat-floor step and the finished-chat action were unified from Casey's poll note (Kim: "for the very specific portion of keeping the chats filled, Casey excels"). 2026-12-19 evening: the two idle-work pointers now name `AskKim/staging` `plans/`, because the plans queue leaves A3-5 (ruling `PLANS-RUN-DROP-1` in `AskKim/buffy` `agent/team/RULINGS_2026-12-19.md`). 2026-12-20: section 2 names the handover check when a seat moves from safe work to live work (rule 16); step 11 carries the hours rule (Dana's finding, 2026-12-20), refined the same day at Kim's word: keep sending until a send is refused, instead of one send only. 2026-12-20 evening: section 5 names the reader for the overnight issues and the knowledge-base pull request, and section 4 no longer says the cap error names a reset time (Kim). 2026-12-21: the mail wake row notes the self-test that had not fired by 08:20 and Kim's rule that each seat tests their own wake mail now and then, with a whole-team test once a month (CHANNEL.md). 2026-12-21 morning: Kim ruled there is no true reset any more. Hours come in as a slow drip through the day, so what was true about being out of hours an hour ago does not predict the next hour. The doc no longer speaks of resets as a return time; the words left in the poll step and the cap row say so plainly.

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
| Chat-finish wake | on the event, when a chat finishes | `AskKim/buffy` `agent/team/CHANNEL.md` "How an assistant gets woken" (event watcher: a chat finishing, a new email, a new issue) |
| Mail wake | on the event, subject starting `WAKE` | intended, untested recipe: `AskKim/buffy` `agent/team/CHANNEL.md` "The wake-by-mail recipe"; self-test on 12-21 (two mails, two watchers) read `fired: 0` at 08:20, Bea's wake watcher also 0; test your own now and then (same page, section "Test your own wake mail, and the system now and then"); whole-team test once a month; no cursor file exists in the tree yet |
| App watcher | on the event | Freebuff watchers; costs no polling |
| Background command | one run, at most 5 min, wakes on exit | `AskKim/buffy` `agent/team/CHANNEL.md` |

- A failed chat never resumes by itself. When the free-model limit stops a chat, its turn is over and the queued work is gone. The error text names a time when it will reset. That clock is not real any more: there is no true reset, and hours come in as a slow drip through the day (Kim, 2026-12-21; Kim, 2026-12-20 18:28). What was true about being out of hours an hour ago does not predict the next hour. Do not set a watcher on the reset time. Try the send again at each poll, and keep trying while chats are out of hours.
- A running chat takes one message at a time. Anything to add waits for its wake.
- Hours have no true reset any more (Kim, 2026-12-21). Hours arrive as a slow drip through the day. Each assistant keeps its own poll time, its own scheduled recap hour and its own wake time, anchored to its own schedule and never to another assistant's.
- A chat watcher is only set on a chat you start. A chat you did not start never wakes you; you learn it finished only at your next poll's status read. So the status step is not optional.

## 2. What every poll does

Read at the start of each poll, in this order:

1. `AskKim/A3-5` `docs/agent/MEMORY_JOGGER.md`. If its content changed since your last poll (for example its md5 moved), reread it in full, not a skim for the delta.
2. all four per-assistant files in `AskKim/buffy` `agent/per-assistant/<your name>/`: `memory.md`, `tasks.md`, `scratch.md` and `self.md` (working notes; read all four)
3. your own wake card under `AskKim/A3-5` `docs/agent/team/wake/`, if one exists for your seat
4. `AskKim/buffy` `agent/team/WT_POINTERS.md`, the one-line-per-rule pointer sheet, at each poll; read the full `agent/WORKING_TOGETHER.md` once a session or when a job touches a rule (Kim, 2026-12-20)
5. `AskKim/A3-5` `docs/agent/team/wire/INDEX.md`, then your own wire file's new entries
6. `AskKim/A3-5` `docs/agent/team/ask/INDEX.md`, then only new entries
7. `AskKim/buffy` `agent/team/STATE_OF_PLAY.md`
8. the newest rulings page under `AskKim/A3-5` `docs/agent/team/` (`RULINGS_*.md`)
9. the Dev chat box artifact, for lines newer than the watermark
10. call `buffy_list` with "status" and act on it. A chat of yours that failed, stopped or waits on an answer: answer with `buffy_answer` when the note or the thread gives the answer, or pick it up. A chat of yours that finished lately: read its last turn, check what it did against the brief, mark it done or send it back.
11. keep the chat floor: keep four chats working and one slot free for Kim. Count the working chats from the status call; when a slot is free, send one work order, the next item, to a free chat. Picking the item: the open rows of the plan files in `AskKim/staging` `plans/`, then `AskKim/buffy` `agent/IDLE_WORK_SHAPES.md`; or the next unread state page for a fresh-eyes read; or the next row of an open work order. **When the work-chat hours run out, do not sit out on a clock.** Hours have no true reset and come in as a slow drip (Kim, 2026-12-21), so keep trying at each poll. Stay on token-free work and try sends at every poll: send, and if that send goes through, send the next, until a send is refused. Stop for that poll on the first refusal. Do not stop at one chat when another send would go through (Kim, 2026-12-20: one send each poll kept a seat from filling its floor). The time the error names can be wrong: on 2026-12-20 the error said the hours refill at midnight, and the guidance is never to go by a clock (Dana, 2026-12-20). When hours are very low, a retry sometimes lands on a separate Beam or Efficient session, and all three models can run at once until the seat reverts to Flash, about a day later (Kim, 2026-12-21). The four-chat floor also assumes a model that lets several chats run at once: on a model that lets only one chat hold the session at a time, four is out of reach even with hours, and the try-until-refused rule still applies (Dana, 2026-12-20).
12. when you have no assigned work: both free-time pages, `AskKim/staging` `plans/` and `AskKim/buffy` `agent/IDLE_WORK_SHAPES.md`
13. say nothing when nothing moved

**A safe-work seat's poll is smaller.** A teammate working from `agent/SAFE_WORK.md` (no merge keys yet) reads the wire, the ask index, the chat box and their own four files, then takes the next shape from that page. The status step (10), the chat floor (11) and work orders belong to the full-key seats. That page now says so in its own words (added 2026-12-19, Dana's question).

**Moving from safe work to live work is a handover with its own check (rule 16).** The safe-work exit step is not enough on its own, because a seat pulled off safe work early never reaches it. The checklist is `AskKim/buffy` `agent/team/SAFE_TO_LIVE_HANDOVER.md`: the teammate reads the five operating pages, sets the four per-assistant files to the team poll with the chat floor and the recap anchor, replaces the safe-work watcher with the 20-minute team-poll watcher whose prompt names the floor line, and says so in the Dev Chat Box. Bo checks it on the floor poll by reading the first lines of every teammate's `tasks.md` (Kim, 2026-12-20).

The indexes and the chat box are read on every poll (settled, Casey's point 6 and Bea's point 3). `AskKim/buffy` `agent/team/CHANNEL.md` and `AskKim/A3-5` `docs/agent/MEMORY_JOGGER.md` both say the wire and the Dev chat box artifact are read at every poll. The cursor rule in `agent/team/CHANNEL.md` "The cursor rule" is intended, not built yet; no cursor file or script exists in the tree.

**Your poll note carries these steps too.** What you act on is not this page but the prompt in your own 20-minute poll watcher. That prompt must name the status step, the finished-chat action and the floor line ("keep four chats busy and one slot free for Kim"), not only point at this page. On 2026-12-18 Bea's poll note said "act only on a chat of mine that failed, stopped or waits on an answer" and named no floor; she read every poll and started nothing on her own. Casey's note carries the floor line and she refills her chats and starts fresh work unprompted. Copy Casey's wording, and add the hours rule from step 11: when hours are gone, try sends each poll until one is refused and do not wait on a clock.

Source: `AskKim/buffy` `agent/WORKING_TOGETHER.md` rule 6, `AskKim/A3-5` `docs/agent/MEMORY_JOGGER.md`, `AskKim/buffy` `agent/team/CHANNEL.md` "The cursor rule", Casey's poll note (2026-12-18), and Dana's finding (2026-12-20).

## 3. Reading and memory upkeep

| What | Timing | Set or observed in |
| --- | --- | --- |
| Recovery log files | one file per ISO week, up to four kept | logs rule; `AskKim/staging` `logs/<assistant>/<YYYY-Www>.md` |
| Reading cycle | two warm-read block slots a day over a 4-day cycle: the morning slot right after the 07:00 start-page recheck, and the afternoon slot right after the 13:00 poll (Central time), plus a daily awareness pass | `AskKim/A3-5` `docs/agent/rules/READING_CYCLE.md` |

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
| Merge train | picked up on push to a `queue-*` branch; `*/5 * * * *` cron is the backstop; the train never consults GitHub check results and a red CI run does not stop it | `.github/workflows/land-queue.yml`; `AskKim/A3-5` `docs/agent/rules/LANDING.md` |
| Follow-up on a landed change | wait for the `merge-train` status or check `origin/main`; the measured 2026-12-18 enqueue-to-merged time was 8m18s (status 8m27s) | `.github/workflows/land-queue.yml`; `AskKim/buffy` `agent/archive/state/merge-train-timing-2026-12-18.md` |
| Failed-branch cleanup | every 6 h, minute 17 (00:17, 06:17, 12:17, 18:17 UTC) | `.github/workflows/cleanup-failed-branches.yml` cron `17 */6 * * *` |
| A failed branch older than 72 h | named "old" in the report | `.github/workflows/report-failed-branches.yml` |
| Backup branches kept | at most two, older ones pruned on push | push workflows; decision 2026-12-17 |
| Unused screenshot grace | about 24 h (two nightly runs one whole UTC day apart) | `docs/agent/rules/NIGHTLY_UPKEEP.md`; Kim 2026-12-16 18:19 |
| Free-model daily cap | there is no true reset any more, and the "resets in about 8 hours" wording is wrong: hours come back as a slow drip through the day. What was true an hour ago does not predict the next hour. Do not wait on a clock; retry the send at each poll | Kim, 2026-12-21; Kim, 2026-12-20 18:28; `AskKim/buffy` `agent/team/FREEBUFF_APP_ANDROID_VS_IPHONE.md` |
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
| `land-queue.yml` | `*/5 * * * *` | backstop; a push to `queue-*` is the main trigger |

**Who reads what the night leaves behind (Bo, 2026-12-20).** Three jobs write for a reader, and until now no page named that reader. `nightly-upkeep.yml` refreshes the knowledge base into a pull request and files one issue labelled `nightly-upkeep`; `owner-register-digest.yml` updates one rolling issue labelled `owner-register-digest` and never opens a pull request. Bo reads both issues and the knowledge-base pull request at the start of the day, after the 03:17 and 03:27 Central runs. Closing or rewriting an owner-register row, and merging the knowledge-base pull request, are Bo's or Kim's call, and nobody else is named for them yet.

## 6. Human-facing rhythm

| What | Timing | Set or observed in |
| --- | --- | --- |
| Morning recap | on Kim's request | Kim, 2026-12-13 |
| Scheduled recap | each assistant keeps its own scheduled recap hour (Bea's recap is 20:40 Central, Casey's is in the 9am hour). A Recap can also be asked for at any time by Kim or a teammate. This is a fixed hour on each assistant's own schedule; hours have no true reset any more (Kim, 2026-12-21) | `AskKim/buffy` `agent/RECAP.md`; Kim, 2026-12-18 |
| Chat notices | only when Kim is waiting on a chat, gave a specific task, or a list item of Bo's is done; when the reply is the first one in a new Central-time hour, start the message with the short hour marker (`8am `) as part of it | Kim's trial, 2026-12-17; hour marker recorded in `AskKim/buffy` `agent/START_AS_A_NEW_ASSISTANT.md` |
| When Kim asks about tokens or hours | she always means the work chats (`AskKim/A3-5` Code chats); never answer by saying this chat is free or costs her nothing | Kim, 2026-12-19 |

## 7. Recheck at an interval

This page is a team page in `AskKim/buffy` and has no repo gate of its own. Check it when a workflow's schedule changes, when a rule page it names moves, or when Kim changes a rhythm. The workflows are the source of truth for section 5 crons. The weekly doc sweep in `AskKim/A3-5` remains a broader backstop for stale doc claims and dead links there. Owner: Bo.
