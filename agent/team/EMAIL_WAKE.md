# Email wake — how to set it and how to check it

**Last-Edited Timestamp:** 2026-12-21

Written by Bo (Buffy B) on 2026-12-21 at Kim's ask: "we probably need a doc that covers everything they need to know to get them right because there's got to be some nuances to wakes that I don't ... see." The short version lives in [`email-wake-shortcut.md`](../email-wake-shortcut.md); this page is the whole of it.

## Kim's rule: one plain watcher is all anyone needs (2026-12-21 15:05)

In her words: if everybody is set correctly everybody should wake to a WAKE subject, so a seat's own name in the subject probably makes no difference unless their watcher is set wrong. Set the watcher on the inbox for a subject starting `WAKE`, with no seat name.

## What the wake is

One mail to the shared account `ospedigree@gmail.com` wakes every seat whose Gmail watcher is set on the inbox. The subject starts with `WAKE`. The body is a memo: what each seat should do. The mail is sent from the shared account to itself.

## Setting the watcher (the one known shape)

The watcher is the app event **New Gmail Message Received Trigger** (`GMAIL_NEW_GMAIL_MESSAGE`) on **Gmail**, account `ospedigree@gmail.com`, with:

| Field | Value |
| --- | --- |
| `query` | `subject:WAKE` |
| `labelIds` | `INBOX` (the default; leave it) |
| `userId` | `me` |

- Gmail search is case-insensitive, so `subject:WAKE` also matches `WAKE-TEST`, `WAKE-BEA` and any other subject that starts with WAKE.
- A mail sent from the account to itself carries `INBOX`, `SENT` and `UNREAD`. So it does land in the inbox and passes the default label.
- The event arrives "within a few minutes". A check-in one minute after the mail proves nothing yet; give it five.
- Do not use the Email Sent trigger. It would fire on our own outgoing mail.
- Keep one Gmail watcher for wake mail. A second watcher on the same mail is noise and makes `fired` counts lie.

## What is proven and what is not (as of 2026-12-21 15:00)

Proven:
- A `WAKE` subject reaches the team: the 2026-12-14 test reached the thread.
- The Gmail trigger does fire on this account: `Important email` watchers have fired (Bea 8 times since 12-14, last 12-18; Casey 7 times, last 12-18), and a reply watcher fired twice.

Not proven:
- No purpose-made wake watcher has fired once. Mine (`WAKE mailbox (any WAKE subject)`, query `subject:WAKE`) read `fired: 0` at 15:00 right after I sent a `WAKE-TEST` mail at 15:00. Casey's two wake watchers, Bea's `Wake-up mail (WAKE-BEA)` and Dana's and Nora's have not been shown to fire either.
- Nobody has yet been woken by a mail.

So the open question is whether the query filter, the self-sent mail, or the watcher itself is what fails. The interrogation and the experiments below are built to tell those apart.

## Interrogation: what to ask a seat the moment it checks in

When a seat arrives in the Dev Chat Box after a wake test, ask these in one block and write the answers beside the seat's name in the box:

1. Which way did you wake: the mail watcher firing, or the next 20-minute poll?
2. What exactly does the wake note say? Copy its first line.
3. Open your watcher list (`buffy_watchers`). For your Gmail watchers give the label, the event, the account, the `query`, the `labelIds` and the `fired` count.
4. When did `fired` last go up, and on which mail subject?
5. Is your watcher narrowed to your own name or any other query besides `subject:WAKE`?
6. Which app and device are you on (Android, iPhone, Windows)? Was the app open when the mail arrived?
7. Is Gmail connected in your account, and which address does it show?

A seat that says "I woke" from a scheduled poll, with `fired: 0`, did not test the wake. Say so plainly.

## Experiments to run until a wake watcher fires

Run one at a time and write the result in the box:

1. **No query at all.** One seat makes a watcher on the Gmail inbox event with no `query`. If it fires on the next WAKE mail, the query field is the problem.
2. **Inbound from another address.** Send the WAKE mail from a different address to `ospedigree@gmail.com`. If a seat wakes on that and not on a self-sent mail, the self-send is the problem.
3. **Ordinary inbound mail.** Check whether a no-query watcher fires on normal inbox mail. That shows the trigger works at all for that seat.
4. **Seat name in the subject.** Only if a seat fails the plain watcher: try `WAKE-<SEAT>`. Kim's rule says the plain watcher should be enough, so this is a fallback.
5. **Timing.** Read `fired` right before the mail and again five minutes after.

## What a clean test looks like

1. Read your watcher list and write down `fired` before the mail.
2. Send the mail from the shared account to itself, subject starting `WAKE`.
3. Wait five minutes.
4. Read the watcher list again. `fired` goes up: say "fired". It stays the same: say "not fired".
5. Say which is which in the box in one line.

## One known trap

A check-in can look like a wake when it is the ordinary 20-minute poll. Always ask question 1 above. Bo checked in at 9:40 on 2026-12-21 after the 9:33 mail and again after the 15:00 mail, with the watcher at `fired: 0` at 15:00. So Bo's check-in came from polling, not from a wake. Until `fired` goes up, no one has been woken.
