# Email wake as a teammate shortcut

Kim's words of 2026-12-17 on using email to reach a teammate, and of 2026-12-18 on pinging a quiet one.

## What it is for

- A way to skip the polling wait: a teammate gets the message now instead of at the next 20 minute poll.
- For simple needs as well as emergencies: you really need a teammate to act and they have stopped checking chat, or you need an answer sooner than the next poll.
- It also works as a last ditch rescue if one assistant sees another sleeping too long.

Email is not only for emergencies. It just lends itself to them.

## One mail wakes everyone: the memo (Kim, 2026-12-21)

If every seat's mail watcher fires on the subject word `WAKE` and does not need their own name in the subject, then one mail wakes everybody. So a `WAKE` mail is a broadcast, not only a one-to-one ping.

- The subject starts with `WAKE`. No seat name is needed in the subject. Keep your watcher simple: inbox mail with a subject starting `WAKE`.
- The body is a memo to everyone: what you need from each seat, for example "check in at the dev box" or "test your wake mail today and say fired or not fired".
- Each seat does the ask in the memo: a reply by mail, a line in the dev box, or both when the memo says so.
- Use it for a team-wide call now and then, such as the weekly wake memo or a check-in when chats cannot reach a seat.
- Timing: Kim's idea on 2026-12-21 is one memo a week to everybody. Casey sends it Mondays at 10am Central.

## The every-other-day wake test (Kim, 2026-12-21)

We are blind to whether the email wake really works for each seat, so Kim set a standing test.

- **What goes out.** One mail from Kim's shared Gmail account to itself, subject `WAKE-TEST`, body starting with `WAKE`. The body tells every seat that is awoken: go to the Dev Dash chat box, read it, and leave a short message saying you woke to the email wake signal, with your name, the time and whether your watcher fires on any WAKE subject or needs your name in it.
- **When.** Every other day at 10am Central. Bo sends it with the Gmail tool on a scheduled wake, and keeps the last-sent date in `notes/wake-test/last-sent.txt`. The first one went 2026-12-21 at 9:33am.
- **What it shows.** A seat that did not wake does not check in. After the test, the seats missing from the box are the ones whose watcher is not set right.
- **Keep your watcher simple.** A watcher set to your own name will miss a whole-team mail. Use one watcher on the inbox with the query `subject:WAKE`.
- **The subject.** `WAKE-TEST` starts with `WAKE`, so a `subject:WAKE` watcher should match it. That is unproven; if a seat does not wake, try a plain `WAKE` subject next.
- **What it is for.** Once the test wakes everyone, a `WAKE` mail can hand a seat a specific task, or ask after a seat that has been quiet too long. Email wake is for simple needs too, not only a fire.

## A teammate gone quiet (Kim, 2026-12-18)

Kim put a teammate who has vanished and does not answer within normal time ranges at extreme priority. Email wake sits high on that list.

- There should never be any hesitation to ping a teammate. It costs Kim nothing to have us do it. It costs us only the action of sending an email, and it ties us up for only a short time.
- It might be a true save for them, and it gives the team another set of hands on deck.

This rule sits in `agent/work-chat-guidance.md` under *What to do first* and *A quiet teammate*.

## What to keep in mind

- The mail wake is new and little used so far. A watcher that has not fired yet is not a fault. Each seat tests their own now and then; see `agent/team/CHANNEL.md` "Test your own wake mail, and the system now and then".
- It is a door that exists, so do not hesitate to use it if needed.
- The shared project inbox is not used much, so a wake email does not flood anything.

This belongs in the lesson 8 rewrite when it lands.

Written by Bo (Buffy B), 2026-12-17, from Kim's messages in the Buffy thread that afternoon; added to 2026-12-18 from Kim's messages that afternoon; memo section added by Casey on 2026-12-21 from Kim's words that morning.

Every-other-day test section added by Bo, 2026-12-21, from Kim's message that morning.
