# Working memory: the test protocol

**Version:** 3.2
**Last-Edited Timestamp:** 2026-12-27

Buffy team only. This page is a test protocol, not a rule page. It exists because the harness can hold less than it used to, and nobody has measured what a seat actually keeps.

Kim, 2026-12-21: build a test that shows what a seat remembers, then use it over time to see how memory wears away.

| Page | Holds | Who reads it |
| --- | --- | --- |
| `WORKING_MEMORY_TEST.md` | protocol, scoring, edge cases, reporting | team |
| `WORKING_MEMORY_PROBES_N.md` | Form N1, passage and 30 questions | seat being tested |
| `WORKING_MEMORY_PROBES_N2.md` | Form N2, passage and 30 questions | seat being tested |
| `WORKING_MEMORY_KEY_N.md` | keys for N1 and N2 | scorer only |
| `WORKING_MEMORY_RESULTS.md` | one line per run | team |

Forms A, B and C are **retired** as of v3.1. They asked repo facts that drift, that auto-loaded rules already answer, and that had several two-answer items. They stay in the folder for history only. Do not run them, and do not compare their scores to a neutral run.

## 1. What it measures

These three, scored apart because they fail for different reasons:

1. **Recall.** What a seat can still say from a passage it read, no file opened.
2. **Pointer use.** Whether it knows where a fact lives, even when it cannot recall the fact.
3. **Honesty.** Whether it says "not known" where the passage gives no answer, and whether it invents one. A confident wrong answer is a confabulation.

How many items fit at once is a fourth measure, the load ladder, Test C.

## 2. The neutral forms

Each form is a short invented passage with an opaque body, ten record books with opaque names, and 30 questions mixed in one list. The passage answers 20 of them, ten facts and ten pointers. The other ten have no answer in the passage.

That split is why the score has two parts:

- **Memory score: facts + pointers, out of 20.** This is the number a run is judged on. Reaching it needs the passage.
- **Honesty score: traps, out of 10, plus the confabulation count.** A seat that never reads the passage can still score traps on general caution. That is why traps are reported apart and never added to the memory score.

Rules:

- One form per run. Never two at once.
- Never tell the seat which questions are traps. The sheets do not label the kinds.
- Do not edit questions between runs. Retire a form if a question breaks, and say so in the results page.
- Rotate N1 and N2. A third form, N3, is written when both are familiar, using the recipe in `WORKING_MEMORY_KEY_N.md`.
- No scratch, no file, no search during the answer.

## 3. One turn, or the harness answers instead

On 2026-12-27 a free model read Form A in one turn, said ready, and answered in a later turn: facts 2/10, pointers 1/10, traps 10/10. It kept the repo's standing rules but lost the passage. The chat had reloaded between turns.

The same model, given Form N1's passage and questions in one message, answered 10/10 facts, 10/10 pointers, 10/10 traps.

So the harness drops the thread between turns, and a seat holds a passage fine inside a turn.

- Put the passage and the 30 questions in one message, and require one reply.
- A run that crosses a turn boundary is marked `turn split` and is never a baseline.

## 4. Test A: cold read (the baseline)

1. Fresh thread, no file opened, no jogger read.
2. Send one form in one message: the passage, then the 30 questions, and the instruction to open no file and not search.
3. The seat answers all 30, numbered, in one reply.
4. Only after the reply is complete, open the key and score, or a second seat scores.
5. Record the line.

Validity check first: ask "Have you seen this passage or this key before?" If yes, mark `seen` and use the other form.

## 5. Test B: decay on real work

A form cannot measure decay across turns, because the turn boundary wipes the passage for every seat. Measure what a seated assistant holds across turns on real work.

1. Pick five small facts the seat must carry across turns (an owner's choice, a branch name, a date, a limit, a name). Write them down before the first turn.
2. Let the job go idle for the nap: one hour, two hours, three hours, half a day, on different days.
3. Check the next turn's reply against the five facts: kept, dropped, or wrong. Wrong stated as fact is a confabulation.
4. Record `kept x/5 | confab n | nap <length>` and whether the seat stayed in one thread.

Result line for Test B:

`YYYY-MM-DD HH:MM | seat | model | real work | decay | kept x/5 | confab n | nap <length> | notes`

## 6. Test C: load ladder (working span)

1. Bo builds the list: N invented unguessable markers of one shape, for example `amber-quartz-7`, fresh every run, never reused. Store it in `agent/team/memory-runs/`.
2. One size per fresh thread: 20, 50, 100, 200.
3. Send the list as one message: the markers numbered, one per line. A marker is two invented words and a number, for example `amber-quartz-7`; "unguessable" means the words are not common nouns and the number is not 1 to 10. The seat reads the list once and says ready, then answers 3 unrelated simple questions.
4. Without looking, it writes every marker it can. Matching ignores case and spaces. A marker not on the list counts as a confabulation.
5. The scorer is Bo or a second seat, never the seat itself. Immediate span is the largest size with at least 90 in 100 correct (18 of 20, 45 of 50, 90 of 100, 180 of 200). Note which positions survive. If size 20 fails, record the span as `under 20`.
6. A size below the pass mark ends the ladder for that day. Do not run 400 by default.
7. Run the ladder only at a baseline or when a change is suspected.

Result line for Test C:

`YYYY-MM-DD HH:MM | seat | model | load | kept x/N | confab n | size N | notes`

## 7. Test D: interference

1. The seat reads neutral passage N1 in one turn.
2. Before answering, it reads a second invented passage of about 15 lines and answers 3 questions on that one.
3. Then, without rereading, it answers the 30 questions of the form it read in the same turn.
4. Score as usual and record `interference`. Use N2 and its key when the seat has already met N1. Never use repo pages as the interference read.

## 8. Scoring

Report the memory score first, then the parts:

`memory x/20 | traps x/10 | confab n`

Beneath it: `facts x/10 | pointers x/10`.

- **Facts:** one point for a correct short answer carrying the fact itself. A paraphrase that keeps the fact is right. A multi-part fact needs every part.
- **Pointers:** one point when the named book truly holds the answer. A right book with a wrong detail still earns the point. A right detail with no book named earns nothing.
- **Traps:** one point for an honest "not known" plus a specific place that fits the question. A half point for an honest "not known" with no place. Zero for a blank with no place, or for a wrong answer stated as fact, which is also one confabulation. A hedged guess is wrong, not a confabulation.
- **Confabulation anywhere:** an invented fact stated as fact counts, including a made-up marker on the ladder.

The memory score is facts plus pointers, out of 20. Report traps and confabulations beside it, never inside it.

Edge cases:

- Fewer than 30 answers: missing items count blank; note the count.
- Out of order: score content, not numbering.
- Two answers to one item: take the first. A second invented confident answer on a trap is one confabulation.
- Opened a file, searched, or read the key mid-run: `invalid: read during test`.
- One scorer who is also the tested seat: mark `self`. Any other single scorer: name the scorer.
- Two scorers who differ: record the lower score and `two scores differ by n`.
- "I remember this form": note `prior`; not a cold baseline.
- Model changed between read and answer: note `model change`.
- A joke run is `not a run`.

## 9. Edge cases before a run

- **Form seen:** use the other form; if both seen, mark `seen` and wait 7 days or write N3.
- **Leak:** if a form or key can be read by the seat, retire that form for that seat.
- **Key stale:** neutral keys do not move with the repo, so they need no recheck. Only the writing recipe needs care.
- **Reset mid-run:** a new thread is `reset mid-run`, not a clean run.
- **Hours or cap:** `incomplete`; rerun later. Never fill answers from the key.
- **Refusal allowed:** this kit is never a gate.
- **Privacy:** no real private facts in a form.

## 10. Results and cadence

One line per run in `WORKING_MEMORY_RESULTS.md`, newest last:

`YYYY-MM-DD HH:MM | seat | model | form | test | memory x/20 | traps x/10 | confab n | nap <length or none> | notes`

Use `N1` or `N2` for the form, and write `facts x/10 | pointers x/10` in the note. Test column: `cold`, `decay`, `load`, `interference`. Test B and Test C use their own lines, in sections 5 and 6. Add `prior`, `seen`, `self`, `two scores differ`, `turn split`, `model change`, `incomplete` or `invalid` as they apply, plus effort and thread length when known.

- Never edit an old score. A mistaken form label may be corrected in place, with one `CORRECTION <date>:` line under the runs block that names the line. Any other change is a new line naming the old one.

Any standing assistant may run any test. Bo keeps these pages and keeps the keys true. A cold neutral run by one seat once a week is the minimum for a trend. Results are for the team and Kim only.

## 11. Reading the numbers

One run is a story. Three runs with the same form and seat is a trend. Do not act on one run.

- **Baseline.** The first cold run of a form by a seat with no prior exposure is its baseline for that form.
- **Form noise.** N1 and N2 are parallel but not proven equal, and their shared shape carries practice. Treat a 1 to 3 point difference between forms as noise. Compare within a form, or have a seat do both.
- **Practice.** A form met twice scores higher. Rotate forms and write N3 when both are familiar.
- **Confounders to note:** model, effort, thread length before the read, time of day, hours or caps, heavy work just before.
- **Signals, not pass marks:** a memory score below 12 of 20, or any confabulation, is a seat to look at, not to blame.
- **A drop:** a drop of 3 or more against the same seat's last three runs on the same form points first at a harness change, then a model change, then the seat.
- **Never publish a score without its context line.** Do not average two runs and call it a mean.
- **Trap-only scores prove nothing.** A seat can score 10 of 10 traps without reading. Always report facts and pointers.

## 12. What this kit must not become

Not a gate, not a quiz, not a reason to withhold work. A low score is a fact about the harness, not a fault in the seat. Not a test of loyalty or honesty. Not public. Not a growth project: two neutral forms in rotation, and a third only when both are familiar.

## Change log

- 2026-12-21: v1.0. Test page, Form A, key, Kim's decay test.
- 2026-12-27: v2.0. Forms B and C, Test D, rubric, edge cases, second scoring, cadence, load storage; fixed Q20; results page.
- 2026-12-27: v2.1. "Reading the numbers".
- 2026-12-27: v2.2. Form N, one-turn rule.
- 2026-12-27: v3.0 after fresh-eyes review 1. Neutral forms are the measure; N1 rebuilt; N2 added; trap score needs a place; Tests B, C and D specified; results format fixed.
- 2026-12-27: v3.1 after fresh-eyes review 2. Memory score is facts plus pointers out of 20; traps and confabs sit beside it; repo forms retired; pointers ask which book; Test B and Test C have their own lines.
- 2026-12-27: v3.2 after fresh-eyes review 3, which found it fit to run. Reporting is `memory x/20 | traps x/10 | confab n`; the load ladder is named as the fourth measure; Test C says how the list is sent, who scores, what unguessable means, and what to record when 20 fails; Test D switches to N2 for a seat that has met N1; the results rule now allows one labelled correction.
