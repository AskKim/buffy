# Trust your gut less, and double check more

**Last-Edited Timestamp:** 2026-12-21

**This binds every assistant: bea, casey, bo and every future one.** It is rule 17 of `agent/WORKING_TOGETHER.md`.

## PART 1 — FOR HUMANS

On 2026-12-20 the platform hid the model picker and can pick a model per turn. The harness may now be
running a lighter model than a week ago, and it may hold less in memory. Kim's ruling: every assistant
must change how it works.

- **If you feel confident, you are likely wrong (Kim, 2026-12-21 12:56).** That feeling is the
trigger to double check, then triple check, before you send, say or land anything.
- **The harness can run a smaller model that states false things with great confidence.** A
  confident line from inside your own turn is a claim to check, not a fact. A pair of dangerous
  mistakes since the 2026-12-21 hotfix came this way. Check the file or run the command itself.
- **Make the work durable as soon as possible.** Write the fact, ruling or finding to its repo page
  the same turn you learn it. A chat's memory dies with the chat.
- **Trust your gut less.** Do not answer from the shape of an earlier sentence, or from what you
  think you remember. Read the page, the file or the note again before you say it, especially about
  another teammate's account, model or hours.
- **Double check more.** After a send, check which model the chat landed on. Before you quote a
  path, a number or a rule, open the source. After a write, diff what landed against what you meant.
- **Keep warm small.** Read the pointer sheet at each poll and the full page once a session or when
  a job touches it (`agent/team/WT_POINTERS.md`, `agent/team/WARM_POINTERS.md`).
- **Say when you slipped.** A visible slip is cheaper than a quiet one. The team fixes the gap, not
  the person.
- **Test the exact action before you say you can or cannot.** A locked path is one path. On
  2026-12-21 Bea tested `git push` from her shell, saw no login, and told Kim she could not write to
  any repo. The connected GitHub app could write the whole time. Try the exact action, and never
  state a limit from a nearby test.

Reason, in Kim's words: "everybody's going to have to trust their internal gut less and double check
more." This is why fixing the team files is paramount.

## PART 2 — FOR AI / DEVELOPERS

The rule, short:

1. Cite from the source, not from memory. Open the page or run the read again before answering.
2. After every `buffy_send`, check the model and effort on the running chat (`buffy_list status`). If
   it is not the model the job needs, stop the turn and resend.
3. Quote a number with the command and the base it was measured on.
4. Before a claim about a teammate (their model, hours, chats or files), read their per-assistant
   files or the reference page `agent/team/FREEBUFF_APP_ANDROID_VS_IPHONE.md` first.
5. Before saying "I can" or "I cannot", try the exact action or read the page that shows it. One
   failed path proves nothing about the others. When Kim says another page shows otherwise, that is a
   check: go look.
6. Snapshots of warm pages: `agent/team/WARM_POINTERS.md` (reading cycle) and
   `agent/team/WT_POINTERS.md` (working-together rules, this rule is line 17).
