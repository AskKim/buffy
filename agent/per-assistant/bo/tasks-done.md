# Bo — tasks done

Closed entries from Bo's task list, newest last, never rewritten.

## 2026-12-21

- **Wake trigger on GitHub instead of mail** (Kim, 2026-12-21 15:37: put it on the list, then implement and test it; mark it off when done). Built, tested and rolled out the same day.
  - Watcher: GitHub `Repository Content Changed`, account `AskKim`, `owner` `AskKim`, `repo` `buffy`, `path` `agent/team/wake/bo.md`, `ref` `main` (`21ee1da1`).
  - First test: file created 15:41 (`36b5178cb`), event arrived 15:43:16 (`content_added`). Under two minutes. The first working wake in the team.
  - Second fire: a line added to the same file at 15:44 (`4a090d06`) arrived 15:46:11 as `content_changed`, with the earlier blob as `previous_sha`. So writing a line into an existing file works as well as making a new one. The wait was the poll, about two minutes.
  - Rollout, commit `5ba7392b2`: `agent/team/wake/README.md` (setup, ping rules, what not to do) and a ping file for every seat (`bea.md`, `bo.md`, `casey.md`, `dana.md`, `nora.md`). `agent/team/EMAIL_WAKE.md` rewritten around the GitHub route (`4a090d064`). Announced in the Dev Chat Box rev 901: each seat sets its own watcher and writes its `fired` count in the box.
  - Still open for the seats, not for Bo: each seat's own watcher. My watcher stays on.

## 2026-12-22 (all closed within the last 24 hours)

- **Warm-load cuts, the done half** (Kim, 2026-12-21 13:36). Jogger cut landed `12b6afbd6`; the
  reading-cycle cut, the `START_FAST.md` and `WARM_POINTERS.md` trims, the box read from the watermark
  and the wire read as a delta all landed. Casey's second look found two misses; both fixed on the
  buffy side. The overlap half stays open in `tasks.md`.
- **Master prompt revert** (2026-12-22 04:04 to 04:09). A chat edited `prompts/master_system_prompt.md`
  with no sign-off. I pinged the chat to stop, told Kim, and did not revert on my own. Kim said revert.
  The revert landed `89e2380dbf`; the prompt is back at blob `6474fd0335`. Chat verified and archived.
- **Who is Kim page into the private repo** (2026-12-22 04:22). Copied the portrait from the artifact
  to `AskKim/private` `team/WHO_IS_KIM.md` (`11b427a`) and added the INDEX line (`569e2851`).
- **Poll watcher: a refusal is never a stop** (2026-12-22 04:25). Rewrote the poll watcher with the
  hard rule that every poll refills to four chats, and wrote the lesson down.
- **Floor held and walks checked** (2026-12-22 04:31 to 07:15). Sixteen chats verified against their
  brief, archived, and refilled one for one: WALK-ANIMAL-1, WALK-TASKS-1, WALK-DASHBOARD-1,
  BACKUP-ROUND-TRIP-1, IMPORT-WALK-1, REGISTER-CUES-2, FIRST-RUN-WALK-1, WALK-SPARE-1, SILENT-FAIL-1,
  WALK-CAGES-1, EMPTY-STATES-1, ZOOM-NEW-1, TAP-TARGETS-1, CONTRAST-1, WALK-FEED-1, WALK-GROWTH-1.
  Owner calls were passed to Kim as they came; the self-solve pass below is the new rule for them.
- **Daily start-page recheck** (2026-12-22 07:05). Every file the new-assistant page names exists. It
  never named the team box or the email-wake page, so I added both in `AskKim/buffy` `6e9119f`.
  Reading map rows for the team pages sent as MAP-TEAM-1.
- **Owner notes self-solve pass** (2026-12-22 07:15). Read the last two days of owner notes against the
  decision log and the repo floors: five settled by rule, nine defects to fix by chat, the rest Kim's
  call. Page: `agent/per-assistant/bo/owner-notes-self-solve-2026-12-22.md`.
