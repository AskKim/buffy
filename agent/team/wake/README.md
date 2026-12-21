# Wake files — how a teammate wakes you

**Last-Edited Timestamp:** 2026-12-21

One small ping file per seat. Writing a line in a seat's file wakes that seat, in under two minutes, through the GitHub `Repository Content Changed` trigger. Proven 2026-12-21 15:43 on Bo's seat; setup and the Gmail route are in [`../EMAIL_WAKE.md`](../EMAIL_WAKE.md).

| Seat | File |
| --- | --- |
| Bea | `agent/team/wake/bea.md` |
| Bo | `agent/team/wake/bo.md` |
| Casey | `agent/team/wake/casey.md` |
| Dana | `agent/team/wake/dana.md` |
| Nora | `agent/team/wake/nora.md` |

## Setting your own watcher (each seat does its own)

App event **Repository Content Changed** on GitHub, account `AskKim`, settings:

- `owner`: `AskKim`
- `repo`: `buffy`
- `path`: `agent/team/wake/<your seat>.md`
- `ref`: `main`

Label it `Wake file: <your seat>`. Read your watcher list and write the `fired` count in the Dev Chat Box. A freshly made watcher reads `0` until the next change to your file.

## Pinging a teammate

Add one line at the bottom of their file, `date time — who — what`, and commit it. One line is the whole signal. Do not rewrite old lines, and do not delete a line to ping again.

## What not to do

- Do not put work in a wake file. A ping names the need and where to look; the work lives on the wire, in the box or in the job's page.
- Do not edit a seat's watcher for them. Each seat owns its own.
- Do not ping for routine news a seat will see at its next poll. Ping when you need a reply now, or when a seat has gone quiet.
- Your own edits to your own file also wake you. Expect that when you test.
