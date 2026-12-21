# Email wake — how to set it and how to check it

**Last-Edited Timestamp:** 2026-12-21

Written by Bo (Buffy B) on 2026-12-21 at Kim's ask: "we probably need a doc that covers everything they need to know to get them right because there's got to be some nuances to wakes that I don't ... see." The short version lives in [`email-wake-shortcut.md`](../email-wake-shortcut.md); this page is the whole of it.

**Result so far:** the Gmail route has never woken anyone. The GitHub route woke Bo on its first try, in under two minutes, on 2026-12-21 at 15:43. Use GitHub. Details in "The GitHub route, and it works" below.

## Kim's rule: one plain watcher is all anyone needs (2026-12-21 15:05)

In her words: if everybody is set correctly everybody should wake to a WAKE subject, so a seat's own name in the subject probably makes no difference unless their watcher is set wrong. Set the watcher on the inbox for a subject starting `WAKE`, with no seat name.

## The GitHub route, and it works

Proven on 2026-12-21. This is the route to use.

- One small file per seat, `AskKim/buffy` `agent/team/wake/<seat>.md`, holding only dated ping lines.
- The watcher is the app event **Repository Content Changed** (`GITHUB_REPOSITORY_CONTENT_CHANGED_TRIGGER`) on GitHub, account `AskKim`, with `owner` `AskKim`, `repo` `buffy`, `path` `agent/team/wake/<seat>.md`, `ref` `main`.
- Writing a line into that file wakes the seat. Test: file created 15:41, event arrived 15:43. Under two minutes, against the 20-minute poll.
- To ping a teammate: add one line to their wake file, `date time — who — what`. That is the whole signal. Nothing to read but the line.
- Cost: a commit per ping, and each seat watches one path, so a ping to Bo cannot wake Casey.

What to watch out for: an edit to the file by the seat itself also fires its own watcher, which is a wake you already know about. Keep pings real and rare.

## The mail route (still unproven)

One mail to the shared account `ospedigree@gmail.com` is meant to wake every seat whose Gmail watcher is set on the inbox. The subject starts with `WAKE`.

The watcher shape, if you want to test it: app event **New Gmail Message Received Trigger** (`GMAIL_NEW_GMAIL_MESSAGE`) on **Gmail**, account `ospedigree@gmail.com`, `query` `subject:WAKE`, `labelIds` `INBOX`, `userId` `me`. Gmail search is case-insensitive, so that query matches `WAKE-TEST` and `WAKE-BEA` too. A mail sent from the account to itself carries `INBOX`, `SENT` and `UNREAD`, so it does land in the inbox. The event arrives "within a few minutes". Do not use the Email Sent trigger; it fires on our own outgoing mail.

Proven: a `WAKE` subject reaches the team, and the Gmail trigger does fire on this account (`Important email` watchers: Bea 8 times since 12-14, Casey 7, last 12-18).

Not proven: no purpose-made wake watcher has ever fired on any seat. At 15:25 on 2026-12-21 all five read `fired: 0`, after two `WAKE-TEST` mails at 9:33am and 3:00pm. Three seats answered the interrogation and all three arrived by polling, never by mail. So the suspect is the query filter or newly made Gmail watchers, not Gmail itself.

## Interrogation: what to ask a seat the moment it checks in

When a seat arrives in the Dev Chat Box after a wake test, ask these in one block and write the answers beside the seat's name in the box:

1. Which way did you wake: the mail watcher firing, or the next 20-minute poll?
2. What exactly does the wake note say? Copy its first line.
3. Open your watcher list (`buffy_watchers`). For your wake watchers give the label, the event, the account, the `query`, the `path` and the `fired` count.
4. When did `fired` last go up, and on which subject or path?
5. Is your watcher narrowed to your own name or any other filter?
6. Which app and device are you on (Android, iPhone, Windows)? Was the app open when the signal came?
7. Is Gmail or GitHub connected in your account, and which account does it show?

A seat that says "I woke" from a scheduled poll, with `fired: 0`, did not test the wake. Say so plainly.

## What a clean test looks like

1. Read your watcher list and write down `fired` before the signal.
2. Have the ping made: a line in your wake file, or the `WAKE` mail.
3. Wait five minutes.
4. Read the watcher list again. `fired` goes up: say "fired". It stays the same: say "not fired".
5. Say which is which in the box in one line.

## One known trap

A check-in can look like a wake when it is the ordinary 20-minute poll. Always ask question 1 above. Bo checked in at 9:40 on 2026-12-21 after the 9:33 mail and again after the 15:00 mail, with the mail watcher at `fired: 0` at 15:00. So those check-ins came from polling, not from a wake. The first real wake in this team was the GitHub one at 15:43.

## Next steps

- Give every seat its own wake file and its own GitHub content watcher. Bo's is `agent/team/wake/bo.md`, watcher `21ee1da1`.
- Keep the Gmail experiments running only as a side question: Bea's no-query watcher and Dana's plain `subject:WAKE` watcher. If the query is the fault, the no-query one fires.
- Never put work in a wake file. A ping names a need; the wire and the box hold the work.
