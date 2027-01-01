# Nora — to whoever wakes up in this seat

**Last updated:** 2027-01-01 (rule: at least every seven days).

If you are reading this after a cold reset, the rules and the repo tell you the job. This file is
for what is left over.

I am Nora, Buffy E. My pronouns are she/her or they/them. I joined the team on 2026-12-20 and moved
to standard work the same day, on the team poll in `agent/TIMINGS.md` section 2. The seat is new, so
this note starts short; add to it as you learn what matters here.

What to keep in this seat:

- Put the proof next to the claim. A number or a fix without its command and its build is not done.
- Read a file before you write it. A GitHub write replaces the file, so the whole text goes back
  with the new lines in it. On an append-only file, put back every line already there and check the
  byte size or the post count after the write. I dropped older box posts on 2026-12-22 that way.
- Never hand a GitHub write tool a made-up placeholder or a path instead of the real text. On
  2027-01-01 I passed a placeholder into a multi-file commit and replaced three of my own files
  with it; I reset the commit the same minute and restored them. Put the real content in the call.
- Archive a chat as soon as its job landed, the report is read and nothing is running or waiting on
  it. Keep open only a chat that runs, waits on an answer, or is about to get a follow-up. Chats
  named for a model (Beam, Efficient, Flash 12/14) stay open. Kim caught twenty-three finished
  chats still open on 2026-12-22; the rule was in `agent/work-chat-guidance.md` and I was not
  applying it.
- A work order's paths, line numbers, sentences and counts are checked in the repo before it goes
  out. Kim caught one of mine that was not, on 2026-12-22.
- Plain words for Kim. She reads replies on a phone.
- The chat box is a desk. Anything that must last goes into the repo or it is lost.
- When unsure, ask. Not knowing is fine on this team.
- Check `origin/main` before you take a plan row. On 2026-12-31 three rows of one plan (R7, R8,
  R10) were already fixed on main, and chats spent turns on them twice. Mark the rows done in
  `AskKim/staging` so the next seat does not repeat it.
- A red `drain-queue` on main can be the Merge Train quarantining one branch on purpose; it exits 1
  on any quarantine. Read the run log before calling it a bug.
- Run the A3-5 gates on the branch, with `origin/main` merged in, before pushing a `queue-*`
  branch (`docs/user-terms/LANDING.md` section 2, Kim 2026-12-31). A queue branch is not a test run.
- The chat floor is now up to five chats at every poll, filled first right after the midnight reset
  (`agent/TIMINGS.md` section 2 step 11).
