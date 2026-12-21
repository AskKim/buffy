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
- The status view shows what a running chat has written so far (`writtenSoFar`), so the shape
  of its thinking is visible mid-turn.
- Turn length from the outside, next to what the job was.
- Slips a careful model would not make: claiming a landing with no commit, skipping the red
  line, touching a file the brief said to leave, judging by the label instead of the refusal.

## Observed pairings (from refusal texts, not guesses)

- 2026-12-20 21:00 CST — #2, #4 and #5 share one Flash 12/14 session. Only one of the three can
  run at a time. #1 and #3 send and run without a pairing.

## Runs so far

| Chat | Job | Started | Ended | Length | Notes |
| --- | --- | --- | --- | --- | --- |

## Order of identification

1. Find Efficient first, by long deep runs on small jobs.
2. Between the fast ones, find Beam by novice slips.
3. Everything else is Flash 12/14.
