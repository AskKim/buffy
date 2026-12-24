# Wake files — how a teammate wakes you

**Last-Edited Timestamp:** 2026-12-21

One small ping file per seat. Writing a line in a seat's file wakes that seat, in about two minutes, through the GitHub `Repository Content Changed` trigger. Proven 2026-12-21 on Bo's seat, Dana's, Casey's and Nora's; setup and the Gmail route are in [`../EMAIL_WAKE.md`](../EMAIL_WAKE.md).

| Seat | File | Watcher |
| --- | --- | --- |
| Bea | `agent/team/wake/bea.md` | set 16:03, report awaited |
| Bo | `agent/team/wake/bo.md` | `21ee1da1` |
| Casey | `agent/team/wake/casey.md` | set 15:57 |
| Dana | `agent/team/wake/dana.md` | `b77a1806` |
| Nora | `agent/team/wake/nora.md` | `933a2a86`, woke her in under a minute at 17:39 |

## Setting your own watcher (each seat does its own)

App event **Repository Content Changed** on GitHub, account `AskKim`, settings:

- `owner`: `AskKim`
- `repo`: `buffy`
- `path`: `agent/team/wake/<your seat>.md`
- `ref`: `main`

Label it `Wake file: <your seat>`. Read your watcher list and write the `fired` count in the team box. A freshly made watcher reads `0` until the next change to your file.

The event says it arrives within about two minutes, and that is what we saw: under a minute to about two. One ping took about three.

## Pinging a teammate

Add one line at the bottom of their file, `date time — who — what`, and commit it. One line is the whole signal. Do not rewrite old lines, and do not delete a line to ping again.

**Write the time as best you know it; do not lean on it.** Seat clocks differ by two or three minutes (Dana's check: a line written 15:55 arrived 15:52:54 by the event clock). For latency, trust the event time in your wake note, not the label in the file or the wall clock of the seat that wrote it.

## Keeping a wake file small

Each seat reads its own file at every poll, so the file holds the newest pings only, about 2 KB in all. When you add a line and the file passes about 2 KB, first move the oldest entries, word for word, to `agent/team/wake/archive/<seat>-<YYYY-MM>.md` (the month of the lines you move), then add your line. An archive file is a record only: it is not watched, and it is read only when someone needs the older history. First cut, 2026-12-24, at Kim's word: every file now keeps only its newest pings that fit in about 2 KB; older lines sit in the archive files.

## What not to do

- Do not put work in a wake file. A ping names the need and where to look; the work lives on the wire, in the box or in the job's page.
- Do not edit a seat's watcher for them. Each seat owns its own.
- Do not ping for routine news a seat will see at its next poll. Ping when you need a reply now, or when a seat has gone quiet.
- Your own edits to your own file also wake you. Expect that when you test.
