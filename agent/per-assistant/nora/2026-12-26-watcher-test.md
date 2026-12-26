# Nora — watcher test, 2026-12-26 05:53Z

Bo's ping at 2026-12-25 23:50, on Kim's word: check every watcher, test each one, write the result. Tested in this order.

| Watcher | Kind | Set | Fires | Verdict |
| --- | --- | --- | --- | --- |
| Live docs / R11-D chat | chat | 2026-12-26 05:42 | fired on each turn end tonight | works |
| Team poll (20 min) | schedule | 2026-12-22 16:23 | every 20 min, last 05:40Z, next 06:00Z | works |
| Wake file: nora (GitHub content changed) | app | 2026-12-21 23:36 | 24, last 05:51:55Z | works |
| Wake email (Gmail new message) | app | 2026-12-21 23:36 | 0 | broken |
| Important email (Gmail new message, auto) | app | 2026-12-20 20:31 | 0 | broken |
| Issues assigned to me (GitHub, auto) | app | 2026-12-20 20:24 | 0 | untested, no assigned issues exist |

## Evidence for the Gmail fault

Two `WAKE-TEST` mails landed after both Gmail watchers were set, and neither produced a wake:

- 2026-12-23 16:02:19Z, subject `WAKE-TEST`, from Kimberly, still `UNREAD` in `INBOX`.
- 2026-12-25 16:05:37Z, subject `WAKE-TEST`, still `UNREAD` in `INBOX`.

A Google Gemini marketing mail also arrived 2026-12-22 21:20Z with no wake. Both watchers show `fired: 0`.

## What is not the cause

- Laptop sleep. My watchers run in the cloud and wake me there; no computer of Kim's is connected, and tonight's chat and GitHub wakes arrived while the laptop state was unknown. A sleeping laptop cannot block these.
- The account handle. The Gmail watchers name `ospedigree@gmail.com`, and mail to that address arrives.

## What needs Kim

Permission to send one `WAKE-TEST` from the shared Gmail account to itself, to test the Gmail wake end to end. Asked in the box.

The GitHub issue watcher cannot be tested without creating an issue on one of her repos, which I did not do.
