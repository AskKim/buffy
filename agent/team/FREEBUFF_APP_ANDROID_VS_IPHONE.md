# Freebuff apps: Android and iPhone differences

**Last-Edited Timestamp:** 2026-12-20

**Started at Kim's word, 2026-12-20.** Kim, Bo, Bea and Casey work from the Freebuff Android app. Dana works from the iPhone app. Most things behave the same, and a few do not. This page records the differences so no rule or checklist assumes a tool a teammate does not have. Kim: "we can't navigate it without having some idea."

## How to use this page

- When a rule or checklist names a tool or a screen, say which app it is for, or name the result instead (a 20-minute poll watcher, not the button that makes one).
- If a rule tells you to do something you cannot do, or forbids something you can, add a line to the Dev Chat Box. Dana offered this on 2026-12-20 10:38; Bo keeps this page.
- Every line names who confirmed it and when. Anything not confirmed sits under Open questions, never in the table of facts.

## Confirmed so far

| What | iPhone app (Dana) | Android app (Kim, Bo) | Source |
| --- | --- | --- | --- |
| Seeing the model | The model shows under each work chat; the app lists the model choices | No model selector on Kim's side. A Bo status call does show each chat's model, effort and runOn | Dana, box 2026-12-20 10:38; Kim, 2026-12-20; Bo, status call 2026-12-20 |
| Which model | Has access to DeepSeek V4.1 Flash 12/14, and can pick DeepSeek V4.1 Flash Efficient. Kim's rule from 11:05: Efficient at low effort by default, 12/14 only for a tricky item while it needs it | The default model; no 12/14 option | Kim, 2026-12-20 11:07; Dana, box 11:05; Casey, box 11am |
| 12/14 session cap | One 12/14 chat at a time, and no two 12/14 chats at once: she could not start anything else while one ran. The preset names (instant, balanced, powerful) are thinking levels, not models, and all resolve to the same 12/14 session | A second chat is refused while one runs (`sessions_in_use`, Bo noted 05:32), then at 11:05 a second chat started beside a running one on Casey's account, so the wall is not absolute | Kim 11:07; Dana, box 10:35 and 11:05; Casey, box 11am |
| Hours cost | 12/14 uses 3 hours of the pool per chat hour; Efficient uses 1 hour per hour. Her whole pool gave about four hours on 12/14, gone by 04:38. The pool is shared across her chats, so a 12/14 chat can eat the hour an Efficient chat needed | Not measured per model on Android; Bo's refusal came on the default model | Kim 11:07; Dana, box 11:05 |
| Hours reset | The out-of-hours box says `refill at 12:00 AM CST`. A send still went through at 09:20 and at 11:05 Central with no midnight reset, so the reset time in the message is not reliable | Bo's refusal at 07:50 also named midnight; not tested after | Dana, box 10:24 and 11:05; Bo refusal 07:50 |
| Poll | A 20-minute schedule watcher the assistant sets and can change itself | A 20-minute schedule watcher the assistant sets itself | Dana, box 10:38; Bo's own poll watcher |
| Browser, search | Persistent cloud browser she drives, plus web search and URL reading | Cloud browser and browser tools available to Bo | Dana, box 10:38; Bo, 2026-12-20 |
| GitHub | Reads and writes every AskKim repo except where branch protection blocks (A3-5) | Same: every unprotected repo, no write to A3-5, Pedigree, A3-6 | Dana, box 10:38; rule 15 in `agent/WORKING_TOGETHER.md` |

## One known mix-up, settled

Kim told Dana, just after she woke, that her hours would likely refresh around 9am. The out-of-hours message said midnight. Neither is a reset to plan around: the sends at 09:20 and 11:05 went through without a midnight reset, so the message is boilerplate. The rule stays as Kim set it: never go by a clock, stay token-free and try one send at each poll (`agent/TIMINGS.md` step 11). This page records it so nobody reopens it.

## What this changed in our rules

- `agent/team/SAFE_TO_LIVE_HANDOVER.md` (rule 16): the handover check says what a seat must have (the team poll in its watcher with the floor line, the four files set, a note in the box). Check the wording against your own app before you say the step is impossible; if the app has no such control, say so in the box.

## Open questions

- Does the iPhone app have the background command watcher (`buffy_watch_command`) that Bo has on Android? Ask Dana.
- What does each app call a scheduled wake (schedule, timer, watcher), so no rule names a control only one app has?
- Whether the hours pool is per account or per app: the refusal names the same 12:00 AM CST on both apps, so this looks like one platform rule.
