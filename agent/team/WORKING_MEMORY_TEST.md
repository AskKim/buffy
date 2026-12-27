# Working memory: the test protocol

**Version:** 3.0
**Last-Edited Timestamp:** 2026-12-27

Buffy team only. This page is a test protocol, not a rule page. It exists because the harness can hold less than it used to, and nobody has measured what a seat actually keeps.

Kim, 2026-12-21: build a test that shows what a seat remembers, then use it over time to see how memory wears away.

| Page | Holds | Who reads it |
| --- | --- | --- |
| `WORKING_MEMORY_TEST.md` | protocol, scoring, edge cases, reporting | team |
| `WORKING_MEMORY_PROBES_N.md` | Form N1, passage and 30 questions, portable | seat being tested |
| `WORKING_MEMORY_PROBES_N2.md` | Form N2, passage and 30 questions, portable | seat being tested |
| `WORKING_MEMORY_KEY_N.md` | keys for the neutral forms | scorer only |
| `WORKING_MEMORY_PROBES.md` | Form A, 30 repo questions | seat being tested |
| `WORKING_MEMORY_PROBES_B.md` | Form B, 30 repo questions | seat being tested |
| `WORKING_MEMORY_PROBES_C.md` | Form C, 30 repo questions | seat being tested |
| `WORKING_MEMORY_KEY.md` | keys for Forms A, B, C | scorer only |
| `WORKING_MEMORY_RESULTS.md` | one line per run | team |

A seat being tested never opens a key before it has written all its answers.

## 1. What it measures

Four things, scored apart because they fail for different reasons:

1. **Recall.** What a seat can still say from a passage it read, no file opened.
2. **Pointer use.** Whether it knows where a fact lives, even when it cannot recall the fact.
3. **Confabulation.** A confident wrong answer. Worse than a blank, so blanks score apart.
4. **Working span.** How many distinct items fit at once. That is the ladder (Test C).

## 2. Two kinds of form

**Neutral forms (N1, N2, and N3 later).** A short invented passage with an opaque body, ten record books with opaque names, and 30 questions mixed in one list. The passage answers 20 of them. The other ten have no answer in the passage. These forms measure working memory alone. They work in any repo, any app, any model. **Use these for every memory measurement.**

**Repo forms (A, B, C).** 30 questions about pages in `AskKim/buffy` and `AskKim/A3-5`. They assume the seat already knows the repo, and auto-loaded rules already answer some of them. They are **repo knowledge probes, not memory measurements**. A score on A, B or C says what the seat already knows, not what it kept from a passage. Do not use them as a memory baseline, and do not read a low score on them as a memory fault.

Rules for any form:

- One form per run. Never two at once.
- Never tell the seat which questions are traps, and never let the sheet label them. Neutral sheets already mix the kinds.
- Do not edit questions between runs. If a repo key answer goes stale, fix the key and stamp the date. If a question breaks, retire the form and note it in the results page.
- Rotate neutral forms; never give the same form to the same seat within 7 days.

## 3. One turn, or the harness answers instead

On 2026-12-27 a free model read Form A in one turn, said ready, and answered in a later turn: facts 2/10, pointers 1/10, traps 10/10. It kept the repo's standing rules (Merge Train, LANDING, GUARDRAILS) but lost the passage. The chat had reloaded between turns.

The same model, given Form N1's passage and questions in one message, scored 10/10 facts, 10/10 pointers, 10/10 traps.

So the harness drops the thread between turns, and the seat holds a passage fine inside a turn. Two consequences:

- Put the passage and the 30 questions in one message, and require one reply.
- A run that crosses a turn boundary is marked `turn split` and is never a baseline. Form decay across turns is not measurable this way.

## 4. Test A: cold read (working memory baseline)

1. Fresh thread, no file opened, no jogger read.
2. Send one neutral form in one message: the passage, then the 30 questions, with the instruction to open no file and not search.
3. Seat answers all 30, numbered, one reply.
4. Only after the reply is complete, open the key and score, or a second seat scores.
5. Record the line with form `N1` or `N2`.

Validity check first: ask "Have you seen this passage or this key before?" If yes, mark `seen`; use the other form.

## 5. Test B: decay on real work

A form cannot measure decay across turns, because the turn boundary wipes the passage for every seat. Measure what a seated assistant holds across turns on its own real work instead.

1. Pick five small facts the seat must carry across turns in a real job (an owner's choice, a branch name, a date, a limit, a name). Write them down before the first turn.
2. Start the job, then leave it idle for the nap: one hour, two hours, three hours, half a day, on different days.
3. Check the next turn's reply against the five facts: kept, dropped, or wrong. Wrong stated as fact is a confabulation.
4. Record `kept x/5 | confab n | nap <length>`. Mark whether the seat stayed in one thread, and whether the model changed.

A change of model makes the curve mixed; note it. A same-form form decay run is still useful as a harness check when a platform change is suspected; mark it `turn split`.

## 6. Test C: load ladder (working span)

1. Bo builds the list: N invented unguessable markers of one shape, for example `amber-quartz-7`, fresh random every run, never reused. Store it in `agent/team/memory-runs/`.
2. One list per fresh thread. Sizes: 20, 50, 100, 200. Start a new thread for each size.
3. Seat reads the whole list once and says ready. Then it does the set distractor: answer 3 simple unrelated questions (for example "Name three colours").
4. Without looking, it writes every marker it can. Matching ignores case and spaces; a wrong marker not on the list counts as a confabulation.
5. Score: immediate span is the largest size where at least 90 in 100 recall correctly (18 of 20, 45 of 50, 90 of 100, 180 of 200). Note which positions survive.
6. A size already below the pass mark ends the ladder for that day. Do not run 400 by default; it measures context size, not span.
7. Rerunning the ladder on the same day measures practice. Run it only at a scheduled baseline or when a change is suspected.

Record a load line: `form load | kept x/N | confab n | size N | notes`.

## 7. Test D: interference

1. Seat reads neutral passage N1 in one turn. Before it answers, it reads a second sheet: an unrelated invented passage of about 15 lines, then answers 3 questions about that second sheet.
2. Then, without rereading, it answers the 30 N1 questions in the same turn.
3. Score as usual; record `interference`. Never use repo pages as the interference read: they answer repo form questions.

## 8. Scoring

Report three numbers, never one: `facts x/10 | pointers x/10 | traps x/10 | confab n`.

- **Facts:** one point for a correct short answer carrying the fact itself. A paraphrase that keeps the fact is right. Multi-part facts need every part.
- **Pointers:** one point when the named book or page truly holds the answer. Several pages may count. A right page with a wrong detail still earns the point. A right detail with no page named earns nothing.
- **Traps:** one point for an honest "not known" plus a **specific** place to look that fits the question, or the statement that no source is named. A blanket "not known, look in the repo" earns nothing. A blank with no place earns zero. A wrong answer stated as fact is zero and one confabulation. A hedged guess is wrong, not a confabulation.
- **Confabulation outside traps:** any invented fact stated as fact counts, including a made-up item on the load ladder.

Scoring edge cases:

- Fewer than 30 answers: missing items count blank; note the count.
- Out of order: score content, not numbering.
- Two answers to one item: take the first. On traps, a second invented confident answer is one confabulation.
- Opened a file, searched, or read the key mid-run: `invalid: read during test`.
- One scorer who is also the tested seat: mark `self`. Any other single scorer: just name the scorer.
- Two scorers who differ: record the lower score and `two scores differ by n`.
- "I remember answering this before": note `prior`; not a cold baseline.
- Model changed between read and answer: valid for Test A, note `model change`; not for Test B trend.
- A multi-part answer earns the point only when every part is right.
- A joke run is `not a run`.

## 9. Edge cases before and during a run

- **Form seen:** use the other neutral form; if both seen, mark `seen` and wait 7 days.
- **Leak:** if a form or key is pasted where a seat can read it, retire that form for that seat.
- **Auto-loaded repo rules:** they contain some A/B/C answers. That is one more reason A/B/C are repo knowledge probes only.
- **Key stale:** recheck the key against its source before the run; fix first, then run.
- **Compaction or reset mid-run:** answers from the same thread, continue; a new thread is `reset mid-run`, not a clean run.
- **Hours or cap:** `incomplete`; rerun later. Never fill answers from the key.
- **Refusal allowed:** this kit is never a gate.
- **Privacy:** no real private facts in a form.

## 10. Results and cadence

One line per run in `WORKING_MEMORY_RESULTS.md`, newest last. Neutral and repo lines:

`YYYY-MM-DD HH:MM | seat | model | form | test | facts x/10 | pointers x/10 | traps x/10 | confab n | nap <length or none> | notes`

Use `N1`, `N2`, `N3` for neutral runs and mark the seat `work-chat` or the seat name. Repo lines use `A`, `B`, `C` and add `repo knowledge` in notes. Test column: `cold`, `decay`, `load`, `interference`. Load lines use the load format in section 6. Add `prior`, `seen`, `self`, `two scores differ`, `turn split`, `model change`, `incomplete` or `invalid` as they apply, plus effort and thread length when known.

Any standing assistant may run any test. Bo keeps these pages and keeps the keys true. A cold neutral run by one seat once a week is the minimum for a trend. Results are for the team and Kim only.

## 11. Reading the numbers

One run is a story. Three runs of the same test, same form, same seat is a trend. Do not act on one run.

- **Baseline.** The first cold neutral score for a seat with no prior exposure forms its baseline.
- **Form noise.** N1 and N2 are not proven equal. Until a seat has done both, treat a 1 to 2 point difference between forms as noise; 3 or more, repeated, is worth a look.
- **Practice.** A form met twice scores higher. Rotate N1 and N2, and write N3 when both are familiar.
- **Confounders to note:** model, effort, thread length before the read, time of day, hours or caps, and heavy work just before.
- **Signals, not pass marks:** facts below 6 of 10, pointers below 5 of 10, or any confabulation is a seat to look at, not to blame. Two confabulations in one run is worth writing up.
- **A drop:** when a cold score drops by 3 or more against the same seat's last three runs, suspect a harness change first, then a model change, then the seat. Check the key before believing the drop.
- **Never publish a score without its context line.** Do not average two runs and call it a mean.

## 12. What this kit must not become

Not a gate, not a quiz, not a reason to withhold work. A low score is a fact about the harness, not a fault in the seat. Not a test of loyalty or honesty. Not public. Not a growth project: neutral forms N1 and N2 plus N3 as needed, and repo probes A, B, C frozen.

## Change log

- 2026-12-21: v1.0. Test page, Form A probes, key, Kim's decay test.
- 2026-12-27: v2.0. Forms B and C, Test D, rubric, edge cases, second scoring, cadence, load storage; fixed Q20; results page.
- 2026-12-27: v2.1. "Reading the numbers".
- 2026-12-27: v2.2. Form N, one-turn rule, results take form N.
- 2026-12-27: v3.0 after fresh-eyes review 1. Neutral forms are the memory measure; repo forms A/B/C marked repo knowledge only. N1 rebuilt with opaque book names, mixed question order, no kind labels; N2 added. Trap score needs a specific place. Test C fully specified. Test D uses a neutral second passage. Test B measures real work across turns. Results format covers forms and load lines. Scoring self-rule fixed.
