# Bo — tasks done

Closed entries from Bo's task list, newest last, never rewritten.

## 2026-12-21

- **Wake trigger on GitHub instead of mail** (Kim, 2026-12-21 15:37: put it on the list, then implement and test it; mark it off when done). Built, tested and rolled out the same day.
  - Watcher: GitHub `Repository Content Changed`, account `AskKim`, `owner` `AskKim`, `repo` `buffy`, `path` `agent/team/wake/bo.md`, `ref` `main` (`21ee1da1`).
  - First test: file created 15:41 (`36b5178cb`), event arrived 15:43:16 (`content_added`). Under two minutes. The first working wake in the team.
  - Second fire: a line added to the same file at 15:44 (`4a090d06`) arrived 15:46:11 as `content_changed`, with the earlier blob as `previous_sha`. So writing a line into an existing file works as well as making a new one. The wait was the poll, about two minutes.
  - Rollout, commit `5ba7392b2`: `agent/team/wake/README.md` (setup, ping rules, what not to do) and a ping file for every seat (`bea.md`, `bo.md`, `casey.md`, `dana.md`, `nora.md`). `agent/team/EMAIL_WAKE.md` rewritten around the GitHub route (`4a090d064`). Announced in the Dev Chat Box rev 901: each seat sets its own watcher and writes its `fired` count in the box.
  - Still open for the seats, not for Bo: each seat's own watcher. My watcher stays on.
