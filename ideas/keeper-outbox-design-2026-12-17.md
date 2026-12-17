# Keeper outbox design, Kim's calls of 2026-12-17

What Kim decided on the afternoon of 2026-12-17 about the offline outbox in the keeper build. These are design calls, not a work order yet. Nothing here is built and no app code changed.

## Where it came from

In the keeper build the outbox is a local change log, not a working send queue. The sync modules are hidden, the Sync panel is stubbed out, and Cloud App-Folder Sync stays off by default. So changes saved while offline pile up in the outbox and nothing drains them.

Evidence: `AskKim/A3-5` `docs/agent/findings/NETWORK_BACK_AFTER_QUEUE_CLOUD_WALK_2026-12-17.md` and `docs/agent/state/queue-stuck-1-8-outcome-2026-12-17.md` (landed `2f64f5ba2`). The recorded defects `QUEUE-STALE-1`, `QUEUE-STALE-2` and `QUEUE-UI-3` stay as recorded.

## What the outbox is for

It is the app's send pile. A change saved offline is noted there so it can be sent to another device or the cloud folder when there is somewhere to send it.

## Kim's calls

### Settings

- The keeper gets settings for the outbox, possibly more than one.
- One setting: whether the app keeps an outbox at all.
- One setting to see the outbox and clear it.
- Each setting needs good description text in plain keeper words, telling the keeper what it does, in the same style as the install wording.
- Default: prune outbox entries after 30 days. The keeper can change this. The reason is memory: a pile that never clears would slowly eat the phone.
- The description should warn that older devices have less room, so keep it short there.

### Notices

All notices are gentle, easy to dismiss, and never block the app.

1. First timed notice: when a keeper has been offline a long while, draw their attention to the outbox.
2. Second timed notice: again, at a later interval.
3. Third notice, by situation, not by time: if the app can detect that the outbox is causing a memory or storage problem, show a prompt with corrective options and encourage a serious backup. Rough signs the app can already see: the browser's storage estimate close to its limit, a failed save, a quota error. The wording must be honest that this is a rough guess. Kim noted this one is tricky because it asks the app to roughly know device memory.

### What the notices must say

- The memory warning is not data loss yet.
- Purging the outbox is not losing what is on the phone.
- After a purge, the keeper must write a new cloud backup next time.
- The phone must keep track of how likely stale data is to overwrite current data, or an old copy could win over newer data on the phone.

### Testing

This area needs aggressive testing from many angles: stale against fresh sync, purge then backup, memory pressure, restart, long offline time, two devices.

## Status

- Register row asked for in a chat on 2026-12-17 (hard decision row for the outbox settings and notices).
- Nothing built. No agent brief sent for the settings or notices yet.

Written by Bo (Buffy B), 2026-12-17, from Kim's messages in the Buffy thread that afternoon.
