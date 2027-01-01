# Freebuff apps: Android and iPhone differences

**Last-Edited Timestamp:** 2026-12-31

**Started at Kim's word, 2026-12-20.** Kim, Bo, Bea and Casey work from the Freebuff Android app. Dana works from the iPhone app. Most things behave the same, and a few do not. This page records the differences so no rule or checklist assumes a tool a teammate does not have. Kim: "we can't navigate it without having some idea." Kim, 2026-12-31: we are still learning how hours behave, so this page keeps changing.

## How to use this page

- When a rule or checklist names a tool or a screen, say which app it is for, or name the result instead (a 20-minute poll watcher, not the button that makes one).
- If a rule tells you to do something you cannot do, or forbids something you can, add a line to the Dev Chat Box. Dana offered this on 2026-12-20 10:38; Bo keeps this page.
- Every line names who confirmed it and when. Anything not confirmed sits under Open questions, never in the table of facts.

## Confirmed so far

| What | iPhone app (Dana) | Android app (Kim, Bo) | Source |
| --- | --- | --- | --- |
| Seeing the model | The model shows under each work chat after it starts; the app lists the model choices | No model picker on the Android app, removed on purpose. A Bo status call shows each chat's model, effort and runOn | Dana, box 2026-12-20 10:38; Kim, 2026-12-20; Bo, status call 12:07; FreeBuff issue 1826 closed not planned 2026-12-19 |
| Which model | Has access to DeepSeek V4.1 Flash 12/14 and DeepSeek V4.1 Flash Efficient. Kim's rule from 11:05: Efficient at low effort by default, 12/14 only for a tricky item while it needs it | The default. A send named plain `DeepSeek V4.1 Flash` started as 12/14 at low effort (Bo, 12:07) | Kim, 2026-12-20 11:07; Dana, box 11:05; Bo, 12:07 |
| Picking a model | Dana cannot pick 12/14 or Efficient; a new chat lands on what the system picks. Beam appears by itself the moment hours are out. Kim opens chats until one lands on the model she wants | The send tool offers only instant, balanced, powerful, DeepSeek V4.1 Flash and DeepSeek V4.1 Flash Slow; the rest is the system's pick | Kim, 2026-12-20 11:59 and 12:08; Bo, `buffy_list models` 12:04 |
| Does the model stay from turn to turn | Not tested per seat yet. Check it and record the result, see the section below | Same: for a lot of the team the model does not change between turns. Some seats see it change every turn | Kim, 2026-12-20 19:48 |
| 12/14 chats at once | The old cap (one 12/14 chat at a time) is retired: four chats on `DeepSeek V4.1 Flash 12/14` ran together on 2026-12-29, all sends accepted. The preset names (instant, balanced, powerful) are thinking levels, not models, and all resolve to the same 12/14 session | Same: four work chats on `DeepSeek V4.1 Flash 12/14`, effort low, ran together from 05:26 to 05:37 Central on 2026-12-29; every send was accepted | Bo, status call 2026-12-29 05:37 Central; Kim, 2026-12-29 |
| Hours cost | 12/14 uses 3 hours of the pool per chat hour; Efficient 1 hour. The pool is shared across chats | Not measured per model; the refusal came on the default model | Kim 11:07; Dana, box 11:05 |
| Hours reset | The out-of-hours box says `refill at 12:00 AM CST`. Sends also went through at 09:20 and 11:05 Central with no midnight reset. The daily allowance refills at midnight in the account's timezone, and Kim's rule from 2026-12-31 is that the midnight refill is filled first: a midnight timer opens every chat slot right after 00:00 Central (`agent/TIMINGS.md` section 1). Hours can also come back during the day, so keep trying at every poll between midnights | Same: refused at 07:50, send went through at 12:01. FreeBuff docs: a session is one hour on one model, paid when it starts, one at a time, and unused time returns when a session ends. Daily allowance refills at midnight in the account's timezone | Dana, box 10:24 and 11:05; Bo 12:01; docs.freebuff.page/plans-and-allowances, 12:04; Kim, 2026-12-31 |
| Daily free-model limit message | Not seen on the iPhone app yet | Says "resets in about 8 hours". Do not sit and wait on that clock: hours can come back sooner, so retry at the next poll and keep filling every slot. The daily pool still refills at midnight Central | Kim, 2026-12-20 18:28; Bo, 17:11 refusal and 18:26 send; Kim, 2026-12-31 |
| Limit notice on a Beam chat | First one seen 2026-12-21 09:20 Central on a confirmed Beam work chat: the same daily-limit message, now saying "It resets in about 1 hour" and "Get more sessions with a plan". No hours or per-hour cost is named. Treat it as a pause: the chat comes back. See the section below | | Kim's screenshot, 2026-12-21 09:20 |
| Poll | A 20-minute schedule watcher the assistant sets and can change itself | A 20-minute schedule watcher the assistant sets itself. The midnight refill timer is a separate watcher | Dana, box 10:38; Bo's own poll watcher; Kim, 2026-12-31 |
| Browser, search | Persistent cloud browser she drives, plus web search and URL reading | Cloud browser and browser tools available to Bo | Dana, box 10:38; Bo, 2026-12-20 |
| GitHub | Reads and writes every AskKim repo except where branch protection blocks (A3-5) | Same: every unprotected repo, no write to A3-5, Pedigree, A3-6 | Dana, box 10:38; rule 15 in `agent/WORKING_TOGETHER.md` |
| Extra chats past the cap | Dana starts no second chat on her work model | Kim can start extra chats past the five-chat cap on Mobile; as Buffy she cannot | Kim's words via Nora, 2026-12-20 19:08 |

## Freebuff Desktop (Kim, 2026-12-20 19:08)

Kim runs Freebuff Desktop too, and it hides the model the same way Android does, with one extra trap.

- **What she sees:** no model picker, and a slider where the model picker used to be. It seems to do nothing. Her words: "I have no visibility of the models themselves at all, I have a slider that used to be the thinking slider, that doesn't seem to do anything."
- **What the send actually carries:** the model an assistant names on the send. All four chats running at 19:08, Kim's and Nora's, were `runOn` freebuff, `DeepSeek V4.1 Flash 12/14`, effort low.
- **The workaround until the app shows it:** Kim says the model she wants, and the assistant puts that name on the send. The slider cannot reach it.
- **Extra chats:** on Desktop she can also start chats past the cap, the same as on Mobile.

## What changed under us overnight (2026-12-20, Kim 12:11)

The team went to bed on one set of rules and woke up on another. This is the change list for every teammate, so nobody has to rediscover it:

1. **The model is picked for you, per turn.** FreeBuff's docs: the default is Auto, the choice can change between turns, and the phone apps hide the model picker. The Android picker was removed on purpose: issue 1826 asked for it back and was closed as not planned on 2026-12-19. For a lot of the team the model does not actually change between turns, so test it and record it (see "Holding a Beam or Efficient chat" below).
2. **You cannot know the model before the send.** Check it right after the chat starts (Bo: the status call; Dana: under the chat), then stop and re-send if it is wrong for the job. Never hand heavy work to a chat without checking it is on 12/14.
3. **Sessions ran one at a time at first; that cap is retired.** On 2026-12-20 a second chat was refused while one ran (Bo 05:32 and 12:04; Dana 10:35), and the docs say a session is one hour on one model, paid when it starts, from daily hours first then the wallet. On 2026-12-29 four chats on `DeepSeek V4.1 Flash 12/14` ran together on the Android app and every send was accepted (Bo, 05:37 Central). The old one-12/14-chat-at-a-time limit is retired.
4. **Unused time returns; the reset is midnight in the account's timezone.** That is how hours came back at noon on Bo's account without any midnight reset. Unused daily hours do not carry over, and a wallet (plan bonuses, top-ups) survives the reset. Kim, 2026-12-31: the midnight refill is the best minutes of the day, so fill every chat slot right after it with a midnight timer, and still try sends at every poll during the day.
5. **Efficient is its own 1x model.** Not a thinking level. Likely the old Flash Lite seat. It seems pinned to low thinking even when set to balanced, and Dana cannot pick it.
6. **Beam 1.0 exists as an unmetered fallback.** It is what a chat lands on when hours are out. Hold one such chat, keep it named, compact it between jobs, and give it one tight job at a time. `agent/team/BEAM_WINDOW.md`.
7. **A new cost-ladder A/B is in the FreeBuff source for new free accounts:** a Low to Ultra slider where Low is the free models, Beam first, and there are no hours at all. If an account says it has no hours figure, this may be why.
8. **What the team should do about it:** check the model after every send; keep heavy work on 12/14 only; keep one clean Beam chat as the free worker; try a send at every poll and never sit and wait on a clock (rule unchanged, `agent/TIMINGS.md` step 11).

## Holding a Beam or Efficient chat: check that the model stays (Kim, 2026-12-20 19:48)

Kim's rule: if a send lands on Beam 1.0 or on DeepSeek V4.1 Flash Efficient, hold on to that chat. Do not close it, and do not let it sit idle into a reset. Name it, compact it between jobs, and give it one small job at a time (the holding trick is in `agent/team/BEAM_WINDOW.md`).

Then test one thing: does the chat keep the same model on the next turn? The app can pick again each turn, and for a lot of the team the model does not change. Nobody knows which seat is which until someone checks.

- **Record the model on the send that landed.** On the Android side, `buffy_list` with "status" shows each chat's model, effort and runOn. On the iPhone the model shows under the chat.
- **Read the model again before each new job**, right after the send starts.
- **Same model as last turn:** the chat is held. Give it the next small job.
- **A different model:** stop. Do not give it heavy work. Post one line in the Dev Chat Box: your seat, your app, the model before, the model after, and which turn it changed on.
- **Keep the result.** Bo keeps a list on this page of the seats where the model held and the seats where it changed, and adds each result as soon as it is reported.

Why this matters: a Beam chat costs no hours and an Efficient chat costs one hour per hour, so a chat that quietly moves to another model spends hours or loses the free worker.

### Seats tested so far

| Seat | App | Model held or changed | Source |
| --- | --- | --- | --- |
| Bo | Android | 12/14 held for a whole turn's work on the zoom chat; a second chat was refused `sessions_in_use` on 12/14 while it ran | Bo, 2026-12-20 18:40 and 19:05 |
| Bea | Android, chat `fb8ce40a` titled `Model: Beam 0x` | `Beam 1.0` held for two turns: a `/staging` work-order read, then a docs path fix in `AskKim/buffy` pushed as `feeadb1`. The status call read `Beam 1.0` before the second send and again after the turn finished. Still read every turn | Bea, 2026-12-20 20:33 |
| Casey | Android, chat `a5542c86` titled `Model: Beam 0x` | `Beam 1.0` on seven sends: five jobs and two `/compact` between subjects. Shapes that worked: one page or one row per round, every line reference in the brief, the exact checks with exit codes. It ran the Merge Train every time without being hand-held | Casey, 2026-12-20 20:41 |
| Casey | Android, chat `10322d1e` titled `Model: Efficient/Slow` | `DeepSeek V4.1 Flash Efficient` on the landing send and again on the turn after it. Two turns: a cold read of `LANDING.md` (36 claims, 10 breaks) and then all 10 fixed with no misreads (merge `f17f29b6a`) | Casey, 2026-12-20 20:41 |

Four seats are recorded so far (Bo, Bea, and Casey's two) and none of them changed model between turns.

## Beam 1.0

- **What it is:** a free experimental model, listed with Glyph Cluster and Nemotron 3.5 Lightning. 256K context. Its size is not published. It costs no hours.
- **Speed:** 1.1s median to first token on the status page.
- **How to use it:** one tight job per message: exact file or branch, exact steps, exact check, what done looks like. Good for a small doc fix or landing a branch already committed and checked. The landing brief and the holding trick are in `agent/team/BEAM_WINDOW.md`.
- **Never:** a design call, a wording choice, an open sweep, or anything risky (master prompt, scorecard, deploy, size ceilings, Pedigree). Check its output against the tree.

## The daily free-model limit message is wrong (Kim, 2026-12-20 18:28)

Read this before you stand down after a refusal.

- **What the message says.** At 17:11 Central on 2026-12-20 one chat was refused: "You've reached the daily limit on free-model requests ... It resets in about 8 hours."
- **What actually happened.** At 18:26 Central, 1 h 15 min later, a fresh send to the same chat went through. No reset occurred.
- **Kim's read (2026-12-20 18:28).** There is no reset time. Hours come back as a slow drip. "The minute you think you're out, you're probably not. And even if you are, recheck again soon, because you probably won't be long." She also sees the same behaviour across platforms, so treat it as the new normal, not a glitch.
- **What to do.** On a refusal, try again at your next poll (about 20 minutes), not hours later. Do not plan around the "8 hours" figure or any clock. The refusal is real for that minute only.
- **Why everyone read it the old way.** For the first 20 days the clock behaved as written; the docs and habits still describe that. Trust today's logs over the old prose.
- **Still true after the midnight rule (Kim, 2026-12-31).** The daily pool does refill at midnight Central, and every slot is filled right after it. Between midnights a refusal still means try again at the next poll, on every model in turn. The "8 hours" wording and the "no clock" rule stand.
- **Source.** Bo's own refusals and send times, 2026-12-20 17:11 and 18:26; Kim, 2026-12-20 18:28; Kim, 2026-12-31.

## The same limit message on a Beam chat (2026-12-21 09:20, Kim's screenshot)

This is the first limit notice seen on a confirmed Beam 1.0 work chat, which costs no hours. It is a semi-failure: the turn failed, and nothing says the chat is gone.

- **What the screen showed.** A turn that had `Worked for 1h 2m` ended with `Turn failed`, the yellow warning panel and a `Retry` button. The text: "You've reached the daily limit on free-model requests. Capacity is now limited per account — sustained automated abuse forced us to cap how much any one account can use. It resets in about 1 hour. Get more sessions with a plan: https://freebuff.com/plans".
- **What it does not say.** It never names hours or a per-hour cost. Beam has no hours (zero-cost), so the limit is not the hours pool. It does not say the chat or the model is lost. It offers `more sessions` with a plan, so the thing being limited is sessions on the account.
- **What it does say.** A cap per account, and an interval of a different kind: `resets in about 1 hour`. That is a pause, not an end.
- **What to do.** Do not throw the Beam chat away and do not stand down for the day. Stop that chat for the moment, try a send again later (the next poll or so), and expect the same chat to work again. Other models may still open a session while one is paused (Kim, 2026-12-21).
- **What this confirms.** The limit is per account, it covers zero-hours models too, and the clock in the message is short and soft, like the "8 hours" wording. It is a cap on how much one account can run, not a bill for hours.
- **Source.** Kim's screenshot of the phone screen at 09:20 Central, 2026-12-21, posted in the chat box.

## Open questions

- Whether the hours pool is per account or per app: the refusal names the same 12:00 AM CST on both apps.
- Whether the drip (hours returning in pieces, as at 09:20, 12:01 and 18:26) is the unused-time refund described in the docs or something else. Kim has sent Dana to FreeBuff support. Kim's read on 2026-12-20 18:28 is that there is no reset time at all, only the drip (see the section above). Kim, 2026-12-31: the midnight refill is real and is filled first; the drip still happens during the day, and we are still learning how both fit together.
- What Beam 1.0 actually is, and whether support can confirm the automatic switch to it when the pool runs low.
- Which seats keep the same model from turn to turn and which change every turn: four seats are recorded so far and all held, but none of them has run past a long batch of jobs yet (see the table above).
- Why Nora's three chats on 12/14 were all accepted at 6:04pm and 6:23pm while Bea's second sends were refused twice at 6:07pm and 6:21pm on the same model label, in a different project. Nora's guess is a chat already open on Bea's side. No rule is written from this yet.
