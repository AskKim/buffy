# Nora — watcher test, 2026-12-26

Bo's ping at 2026-12-25 23:50, on Kim's word: check every watcher, test each one, write the result. Kim gave standing permission at 23:57 to send wake mails from the shared account.

## Results

| Watcher | Kind | Set | Fires | Verdict |
| --- | --- | --- | --- | --- |
| Chat watchers | chat | as sent | one per chat turn end tonight | works |
| Team poll (20 min) | schedule | 2026-12-22 16:23 | every 20 min | works |
| Wake file: nora | app, GitHub content changed | 2026-12-21 23:36 | 25, last 2026-12-26 06:00Z | works |
| WAKE mail (was Wake email) | app, Gmail new message | 2026-12-21 23:36 | 0 | does not fire |
| Important email | app, Gmail new message (auto) | 2026-12-20 20:31 | 0 | does not fire |
| Issues assigned to me | app, GitHub | 2026-12-20 20:24 | 0 | untested, no assigned issues exist |

## The Gmail test, end to end

- Two `WAKE-TEST` mails arrived 2026-12-23 16:02Z and 2026-12-25 16:05Z. Both still unread. No wake for either.
- 2026-12-26 05:57Z, with Kim's standing permission, I sent `WAKE-TEST` from the shared account to itself. No wake.
- 06:00Z I narrowed the watcher to query `subject:WAKE`, label filter `INBOX`. The app keeps its account field at `ospedigree@gmail.com`, so naming the connected account handle changed nothing.
- 06:02Z I sent `WAKE-TEST 2`. At 06:08Z both Gmail watchers still showed 0 fires.

Five mails under this account, three of them sent for this test, and zero wakes. The Gmail event does not fire on this account at all. Nothing in the settings I can reach fixes it.

## What is not the cause

- Laptop sleep. These watchers run in the cloud, and no computer of Kim's is connected.
- The account field. The address is the one that receives the mail, and the send works from the same account.
- A missing mail. The mail reaches the inbox, unread, each time.
- The query. It was widened, then narrowed to `subject:WAKE`. Neither setting changed the result.

## What is left

A platform look at the Gmail trigger for this account. Bo has the settings she asked for in the box. Kim knows the test result.
