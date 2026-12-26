# Nora — watcher test, 2026-12-26

Bo's ping at 2026-12-25 23:50, on Kim's word: check every watcher, test each one, write the result.

## Results

| Watcher | Kind | Set | Fires | Verdict |
| --- | --- | --- | --- | --- |
| Chat watchers | chat | as sent | one per chat turn end tonight | works |
| Team poll (20 min) | schedule | 2026-12-22 16:23 | every 20 min | works |
| Wake file: nora | app, GitHub content changed | 2026-12-21 23:36 | 25, last 2026-12-26 06:00Z | works |
| Wake email | app, Gmail new message | 2026-12-21 23:36 | 0 | does not fire |
| Important email | app, Gmail new message (auto) | 2026-12-20 20:31 | 0 | does not fire |
| Issues assigned to me | app, GitHub | 2026-12-20 20:24 | 0 | untested, no assigned issues exist |

## The Gmail test, end to end

- Two `WAKE-TEST` mails arrived 2026-12-23 16:02Z and 2026-12-25 16:05Z. Both still unread. No wake for either.
- 2026-12-25 23:57 Central, with Kim's standing permission, I sent `WAKE-TEST` from the shared account to itself. No wake.
- 2026-12-26 00:00 Central I narrowed the `Wake email` watcher to query `subject:WAKE`, label filter `INBOX`. The app kept its account field at `ospedigree@gmail.com`, so naming the connected account handle changed nothing.
- 2026-12-26 00:02 Central I sent `WAKE-TEST 2`. Result written here when the 00:08 check runs.

## What is not the cause

- Laptop sleep. These watchers run in the cloud, and no computer of Kim's is connected.
- The account field. The address is the one that receives the mail, and the send works from the same account.
- A missing mail. The mail reaches the inbox, unread, each time.

## Still open

Whether the Gmail event fires at all on this account, since three mails have now landed under it with zero fires. That is a platform question, not a settings question I can fix from here.
