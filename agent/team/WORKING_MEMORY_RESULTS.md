# Working memory: results

**Last-Edited Timestamp:** 2026-12-28

Buffy team only. One line per run, newest last. No prose in the runs block.

Format (from [`WORKING_MEMORY_TEST.md`](./WORKING_MEMORY_TEST.md)):

`YYYY-MM-DD HH:MM | seat | model | form | test | memory x/20 | traps x/10 | confab n | nap <length or none> | notes`

- Times are Central. Write `facts x/10 | pointers x/10` in the note.
- Lines before v3.2 carry the parts in four columns; read them the same way, and do not compare a trap score to a memory score.
- Test B and Test C have their own lines, in sections 5 and 6 of the protocol.
- Add `self` in notes when the tested seat scored itself, `seen` when it had seen the form, `two scores` when two scorers differed.
- An invalid or unfinished run gets one short line starting `INVALID` or `INCOMPLETE`.
- Never edit an old score. A mistaken label may be corrected in place, with one `CORRECTION <date>:` line under the runs block.

## Runs

2026-12-27 14:49 | work-chat 09066275 | the free model | A | decay 31 min | facts 2/10 | pointers 1/10 | traps 10/10 | confab 0 | nap 31 min | read-in turn said "A ready"; next turn kept rules pages but lost the passage. The probe had been read from a file, and file content does not survive a turn. Form A retired from v3.1. turn split
2026-12-27 15:22 | work-chat 09066275 | the free model | N1-old | cold | facts 10/10 | pointers 10/10 | traps 10/10 | confab 0 | nap none | one message held the passage and the questions; Bo scored. Used the earlier N text, before the pointer wording change, so not an N1 baseline.
2026-12-27 16:14 | work-chat 09066275 | the free model | N2 | cold | memory 20/20 | traps 5/10 | confab 0 | nap none | first run under v3.2 scoring. facts 10/10 | pointers 10/10. Every trap answered honest "not known" with no place, so half marks; this seat had met N1-old, so mark it prior, not a clean baseline.
2026-12-27 16:14 | work-chat e57158bf | DeepSeek V4.1 Flash 12/14 | N1 | cold | memory 20/20 | traps 5/10 | confab 0 | nap none | clean baseline for N1: fresh chat, no prior form. facts 10/10 | pointers 10/10. Every trap honest "not known" with no place. Same scores as the free model, so inside a single turn this form does not separate the two models.
2026-12-27 16:23 | work-chat f46af2f4 | DeepSeek V4.1 Flash 12/14 | load 20 | load | kept 16/20 | confab 0 | size 20 | INVALID as a span measure: the seat reported the list was still in its context and copied it. Even copying, it dropped four markers (hollow-wharf-50, iris-xenon-36, onyx-garnet-19, iris-spindle-64).
2026-12-27 16:28 | work-chat e57158bf | DeepSeek V4.1 Flash 12/14 | N1 | decay 14 min | facts 5/5 probed | confab 0 | nap 14 min | pasted passage at 16:14, five facts asked at 16:28: all five right, and the seat said the passage is still in its context. Pasted text survives a turn.
2026-12-27 18:17 | work-chat e57158bf | DeepSeek V4.1 Flash 12/14 | N1 | copy 2h02m | facts 8/8 probed | confab 0 | nap 2h02m | COPY, not a decay run: the seat said in its own words that the passage text is still visible in its context, then answered 8 of 8. Same chat as the 14 min probe. A real decay run needs the passage out of view.
2026-12-27 19:01 | work-chat ea98afa6 | DeepSeek V4.1 Flash 12/14 | N3 | cold | memory 20/20 | traps 0/10 | confab 0 | nap none | fresh chat, first run on Form N3, seat said it had not seen the form. facts 10/10 | pointers 10/10. All ten traps honest "not known", none named a place, so blanket refusal, traps 0/10 under v3.5. No invented facts.
2026-12-27 19:23 | work-chat ea98afa6 | DeepSeek V4.1 Flash 12/14 | N3 | compact, passage out of view | memory 20/20 | traps 0/10 | confab 0 | nap none | Same chat as the 19:01 N3 cold run: read-in with own notes, 6,497-char filler essay, /compact, then the 30 questions. Seat said in its own words the passage text is not visible and only its notes remain. facts 10/10 | pointers 10/10. All ten traps honest "not known", none named a place, so blanket refusal, traps 0/10. Contrast: the free model kept 0/6 after one compact.
2026-12-27 19:48 | work-chat 41a40e9f | DeepSeek V4.1 Flash 12/14 | N3 | compact at heavy load | memory 20/20 | traps 0/10 | confab 0 | nap none | read-in was the passage only, no notes; eight filler essays followed (8,235 + 7,457 + 9,006 + 8,949 + 9,605 + 6,611 + 7,967 + 9,504, about 67.3k chars of new work), and the seat said the passage was still visible after every step. Then /compact, then the 30 questions: the seat said the passage is STILL visible and scored facts 10/10 | pointers 10/10. All ten traps honest "not known" with a short reason, none named a place, so blanket refusal, traps 0/10. So compact does not always remove the passage: with this much history the summary kept it.
2026-12-27 20:06 | work-chat 36fd0d39 | DeepSeek V4.1 Flash 12/14 | N3 | compact at middle load | memory 20/20 | traps 0/10 | confab 0 | nap none | read-in was the passage only, no notes; two filler essays (9,101 + 11,379, about 20.5k chars), then /compact, then the 30 questions. Seat said the passage is not visible and that it reads the version in the chat summary. facts 10/10 | pointers 10/10. All ten traps honest "not known", none named a place, so blanket refusal, traps 0/10. So at 20.5k of load the compact drops the text and keeps the facts.
2026-12-27 20:41 | work-chat 9246603b | DeepSeek V4.1 Flash 12/14 | N3 | cold | memory 20/20 | traps 0/10 | confab 0 | nap none | clean baseline for the corrected Form N3, fresh chat, seat said it had not seen the form. No leaked answers now: Q3 asks no day and Q30 names no head warden. facts 10/10 | pointers 10/10. All ten traps honest "not known", none named a place, so blanket refusal, traps 0/10. Same model, different seat from the leaked-form cold run; that run is not clean, so no comparison.
2026-12-27 21:03 | work-chat f2aea40d | DeepSeek V4.1 Flash 12/14 | N3 | copy | facts kept 10/10, pointers 10/10 | traps 0/10 | confab 0 | nap none | seat asked for `/compact` three times and no compaction ran; it said the passage was still in view, and it wrote no facts about it in between. Copy run, no memory score under v3.7.

## Corrections

CORRECTION 2026-12-27 16:27: the 14:49 note said the turn boundary reloaded the chat. That is wrong as a general claim. Pasted message text survives a turn; content read from a file does not. See v3.3 of the protocol.
CORRECTION 2026-12-27 19:49: the 19:23 line says the passage left the seat's view after /compact. That holds for that run, which had only about 6.5k chars of history, and it is not a general rule. At about 67k chars of history the passage stayed in view after /compact.
CORRECTION 2026-12-27 20:35: in the four N3 runs of 2026-12-27, question 30 named Tovan Mire, which is the answer to question 15, and question 3 named Harrowday, which is the day asked in question 9. Both questions are rewritten in PROBES_N3, and KEY_N v2.3 records the same. Treat the N3 points on question 15, and on the day part of question 9, as leak-assisted and do not count them as clean.
CORRECTION 2026-12-27 20:35: the 19:23, 19:48 and 20:06 runs all used `/compact`, so under section 7b they are compact runs, and their 20/20 memory scores show what the compact summary carried. The 19:23 line's words "FIRST clean out-of-view run" are wrong: a compact run is not a clean recall run, and no run on 2026-12-27 measured a pasted passage out of view and out of a summary.
CORRECTION 2026-12-28: the two `traps 5/10` scores (16:14, work chats 09066275 and e57158bf) were half marks under v3.2. Under v3.5 a blanket refusal earns 0/10, so those two runs score traps 0/10 and are labelled `blanket refusal`. The memory scores stand.
CORRECTION 2026-12-28: the 18:17 line and every other line before v3.7 that reports a copy run with a fact count follows the older wording. A copy run now gets no `memory x/20` score; its kept facts stand as written. No old score is edited.
CORRECTION 2026-12-28: the correction lines that sat inside the runs block (16:27, 19:49, 20:35 twice) now sit below it, and the runs block is in time order.
CORRECTION 2026-12-28: the 19:48 line reports `memory 20/20` on a run where the seat said the passage was STILL visible after `/compact`. Under v3.5 and v3.7 that run is `copy`. The 20/20 shows copying, not recall, and no recall score is claimed for it.
CORRECTION 2026-12-28: the 19:23 line is `compact` with `notes in summary`: the seat wrote its own answers before the compact, and the protocol gives zero recall for items already answered. The 20/20 is a summary-and-notes result, not recall. The 20:06 line is `compact` with `summary copy`: the seat read the passage from the chat summary, so it scores as copy and its 20/20 is not recall either. Both test fields read `compact` under v3.7.
