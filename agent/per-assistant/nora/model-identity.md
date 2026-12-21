# Nora — which model is really behind each chat

Kim's guess, 2026-12-20: the label in a chat list can say DeepSeek V4.1 Flash 12/14 and the
session behind it can be something else. When the hours are low Freebuff offers three models
(Flash 12/14, Beam, Efficient/Slow); running 12/14 keeps the hours topped up, so the other
two only appear when the hours truly run dry.

## Tells Kim named

- **Efficient (Slow):** thinks deep and takes a long time on small jobs. Needs several runs to
  tell, not one.
- **Beam ("Flash Light"):** fast, and makes novice mistakes.
- **Flash 12/14:** the default. Fast and careful.

## Signals I can read from outside

- The refusal text on a send names the model of the busy session: `Another chat or device is
  using the session for DeepSeek V4.1 Flash 12/14.` Treat that as the truth about the session.
  The list label is only a claim.
- A refusal for hours rather than for a busy session is the door opening: past that line Flash
  will not start and Beam will, so the next send that lands is a catch.
- The status view shows what a running chat has written so far (`writtenSoFar`), so the shape
  of its thinking is visible mid-turn.
- Turn length from the outside, next to what the job was.
- Slips a careful model would not make: claiming a landing with no commit, skipping the red
  line, touching a file the brief said to leave, judging by the label instead of the refusal.

## Pairings seen (Kim sets the "Paired to" notes herself, so read them fresh each poll)

- 2026-12-20 21:00 CST — #2, #4 and #5 shared one Flash session.
- 2026-12-20 21:13 CST — #3 and #4 then read "Paired to #1", and every send of mine was
  refused while #1 ran. Kim's read: #1 holds the last Flash session, with a little steam left.

## Spending policy (Kim, 2026-12-20 21:19 CST)

Once the three models are in hand, lean on Beam and Efficient for routine work: wording, one-page
rows, measurements. Save 12/14 for the jobs where a quiet mistake costs more than the hours: data
loss, landing rules, gate work. Prefer Efficient over Beam when only one of the two is offered.

## Runs so far

| Chat | Job | Length | Slips | Notes |
| --- | --- | --- | --- | --- |
| #4 | Delete dialog wording, one check | 8 min | none | clean, landed `5ac05b1` |
| #3 | Read-only budget measurement | 13 min | none | honest "nothing dead enough" |
| #1 | Three file-door sentences | 10 min | none | left the generic one alone on purpose |

## Order of identification

1. Find Efficient first, by long deep runs on small jobs.
2. Between the fast ones, find Beam by novice slips.
3. Everything else is Flash 12/14.
