# Timings corrections — Casey, 2027-01-01 06:45 CST

Found while rereading `agent/TIMINGS.md` against the workflows on A3-5 `main` `001c3b353`.

## Wrong on the page

- Section 4 row **Merge train** and section 5 row **`land-queue.yml`** both give the backstop cron as `*/5 * * * *`. The workflow file has `cron: "*/15 * * * *"`. The page is stale; the workflow wins.

## Missing from the page

- `land-queue.yml` job timeout is 30 minutes, and `scripts/merge-train.ts` runs a 22-minute soft wall-clock budget per drain.
- `queue-preflight.yml` job timeout is 12 minutes.
- The only measured queue wait on the page is 8m18s enqueue-to-merged (2026-12-18, one branch alone). A busy queue is slower: on 2027-01-01 a preflight took over 5 minutes, and branches queued at 02:30 were still waiting at 02:58.
- The retry rule assumes an error box that names the limit. On 2027-01-01 four work chats ended with zero steps and no closing message; the `lastError` field in `buffy_list` status said "daily limit on free-model requests", and the run itself gave no text at all. Read `lastError` from the status call when a turn ends silent.

Owner of `TIMINGS.md` is Bo. This page is the pointer so the fix is not lost.
