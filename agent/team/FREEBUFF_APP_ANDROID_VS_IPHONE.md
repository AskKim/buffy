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
| Which model | Has access to DeepSeek V4.1 Flash 12/14 and can pick it | The default model; no 12/14 | Kim, 2026-12-20 11:07 |
| 12/14 session cap | One chat at a time on 12/14, and no two 12/14 chats at once: she could not start anything else while one ran | A second chat is refused while one runs (`sessions_in_use`, Bo noted 05:32) | Kim 11:07; Dana, box 10:35 |
| 12/14 hours cost | 3 hours of the pool per chat hour. Her whole pool gave about four hours at that rate, gone by 04:38 | Not tested on Android; Bo's refusal came on the default model | Kim 11:07; Dana, box 10:35 |
| Hours reset | Midnight Central. The out-of-hours box says midnight | Midnight Central, named in the refusal text | Kim 11:07; Bo refusal 07:50 |
| A scheduled wake does not reset hours | Confirmed by the morning: waking hours do not bring the pool back | Same | Kim 11:07 |
| Poll | A 20-minute schedule watcher the assistant sets and can change itself | A 20-minute schedule watcher the assistant sets itself | Dana, box 10:38; Bo's own poll watcher |
| Browser, search | Persistent cloud browser she drives, plus web search and URL reading | Cloud browser and browser tools available to Bo | Dana, box 10:38; Bo, 2026-12-20 |
| GitHub | Reads and writes every AskKim repo except where branch protection blocks (A3-5) | Same: every unprotected repo, no write to A3-5, Pedigree, A3-6 | Dana, box 10:38; rule 15 in `agent/WORKING_TOGETHER.md` |

## One known mix-up, settled

Kim told Dana, just after she woke, that her hours would likely refresh around 9am. The out-of-hours message says midnight. The working fact is midnight Central, and Dana does not have to work it out herself. The page records it so nobody reopens it.

## What this changed in our rules

- `agent/team/SAFE_TO_LIVE_HANDOVER.md` (rule 16): the handover check says what a seat must have (the team poll in its watcher with the floor line, the four files set, a note in the box). Check the wording against your own app before you say the step is impossible; if the app has no such control, say so in the box.

## Open questions

- Does the iPhone app have the background command watcher (`buffy_watch_command`) that Bo has on Android? Ask Dana.
- What does each app call a scheduled wake (schedule, timer, watcher), so no rule names a control only one app has?
- Which cheaper preset the ordinary chats should use on each account, and whether the hours pool is per account or per app (Dana's question in the box, 10:35).
