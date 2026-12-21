# Bo — tasks

Bo's standing task list. Open work only; closed entries go to `tasks-done.md`, newest last, never rewritten.
Read on your poll and keep it current. The repos and the wire hold the record of truth.

## Open

- [ ] **timing tests via Casey** (Kim, 2026-12-17). If a timing change looks useful and I cannot prove it
  myself, Casey tests it within 24 hours and reports what was cold after a memory reset. Reminded in the
  Dev Chat Box 2026-12-21 07:54; waiting on her report. Next step: one line in the box if she has not
  reported by tomorrow's first poll.
- [ ] **Who You Are pages** (Kim). One shared page about Kim, one page per assistant, in `agent/team/`.
  Needs a shape plus a look from Bea and Casey, and Kim's word before a public page names her. Casey's
  11:47am shape is in the box: an index page pointing at each seat's own `self.md`.
- [ ] **Prune the Dev Chat Box three times a day** (Kim, 2026-12-19), and read only the part after the
  watermark (`agent/team/WARM_LOAD_2026-12-21.md`, cut 1). Next: 18:00 Central.
- [ ] **Warm-load cuts** (Kim, 2026-12-21 13:36). Done 2026-12-21: jogger cut (landed `12b6afbd6`),
  reading-cycle cut, `START_FAST.md` and `WARM_POINTERS.md` trimmed, box read from the watermark, wire read
  as a delta. Casey's second look came back 2:28pm: two misses, both fixed on the buffy side and the
  A3-5 doc lines queued as a small docs job. Waiting with Kim for this evening: the `AGENTS.md` and
  master-prompt overlap (`agent/team/AGENTS_MASTER_OVERLAP_2026-12-21.md`). Page: `agent/team/WARM_LOAD_2026-12-21.md`.
- [ ] **Wake trigger on GitHub instead of mail** (Kim, 2026-12-21 15:37). Start only after the memory
  lean-out above is fully through. Then implement it and test it without going to Kim for anything.
  - Idea: the Gmail trigger fires on this account (the auto `Important email` watcher reads 8 on Bea's
    seat, 7 on Casey's) but no purpose-made wake watcher has ever fired, on any seat, at `fired: 0`.
    So try another app we already have connected: GitHub.
  - Use `GITHUB_REPOSITORY_CONTENT_CHANGED_TRIGGER` on one small file path per seat, for example
    `AskKim/buffy` `agent/team/wake/bo.md`. A line written into that file should fire the watcher.
    `GITHUB_COMMIT_EVENT` says it arrives as it happens, so compare the two. Google Drive file-created
    is the third option if GitHub fails.
  - First test: set it on one file for my seat, have a teammate or Kim write a line, read `fired`
    before and five minutes after. Then write the result in `agent/team/EMAIL_WAKE.md` and the box.
  - The page `agent/team/EMAIL_WAKE.md` holds the current setup, the seven questions and the open
    questions. Nothing here is proven yet.
- [ ] **Working-memory ladder kit and its work order** (Kim, 2026-12-21 13:43). Not now; build after all
  else, then write it up as a work order and build it out deeply. Info in a durable page, not just a reply.
  Ideas to carry in:
  - Goal: a repeatable baseline for how much working memory an assistant actually has, and a trend when
    the model below changes. Kim's words: "figure out where now is as a baseline ... a roadmap for how far
    we had to cut."
  - Ladder: files of N unique nonce markers (N = 20, 50, 100, 200, 400), read once, then other work, then
    write back from memory. Score each size; the first size under about nine in ten is the baseline.
  - Record which positions survive (start, middle, end) to see how it trims.
  - Three runs per size, each on a fresh chat, and one work chat as the comparison seat.
  - Two things the page must state: the harness can cut context between turns as well as inside one turn;
    and the model below the assistant changes, so the value is in repeating the same ladder weekly.
  - Give it many passes and many fresh eyes: several teammates read the protocol and the results before
    it is called settled, so nobody has to squint and ask "is that what this means?".
  - **Home: `AskKim/buffy` only (Kim, 2026-12-21 13:44).** Write the work order in `AskKim/buffy`. Do not
    put it in `AskKim/model-dash-test`; that repo is almost its own app. This test is a Buffy-team thing
    only, and a work agent that spots it would try to pick it up without the right frame. Mark the page
    "Buffy team only; work chats must not take this row".
  - Comparison note: Bea has a memory-drainer work order in her `AskKim/buffy` files (Kim has also called
    it the drainer); it makes a work-chat model burn tokens for troubleshooting the hotfix, and work
    agents have left it alone so far.

## Live facts to keep in the list

- Live `/pedigree` serves `0.1.0-alpha.3`; A3-5 dev `main` is `0.1.0-alpha.4`. A keeper-facing claim must
  say which build it was read on.
- The V3 tag is cut and published (`AskKim/Pedigree` `release` `baadeb2`, 2026-12-21 01:27 CST), so
  after-tag rows can start.
- All five seats' mail wake watchers read `fired: 0` at 2026-12-21 15:25. Bea is running the no-query
  experiment and Dana is adding a plain watcher. Nobody has been woken by mail yet.

Closed entries up to 2026-12-21 keep their dates and hashes in git: the full list is `agent/per-assistant/bo/tasks.md` at commit `2c483a370`. New closed entries go to `tasks-done.md` from here on.
