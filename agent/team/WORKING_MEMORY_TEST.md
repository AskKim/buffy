# Working memory: the test protocol

**Version:** 2.2
**Last-Edited Timestamp:** 2026-12-27

Buffy team only. This page is a test protocol, not a rule page. It exists because the harness can hold less than it used to, and nobody has measured what a seat actually keeps.

Kim, 2026-12-21: build a test that shows what a seat remembers, then use it over time to see how memory wears away.

| Page | Holds | Who reads it |
| --- | --- | --- |
| `WORKING_MEMORY_TEST.md` | protocol, scoring, edge cases, reporting | team |
| `WORKING_MEMORY_PROBES.md` | Form A, 30 questions | seat being tested |
| `WORKING_MEMORY_PROBES_B.md` | Form B, 30 questions | seat being tested |
| `WORKING_MEMORY_PROBES_C.md` | Form C, 30 questions | seat being tested |
| `WORKING_MEMORY_PROBES_N.md` | Form N, 30 questions, portable | seat being tested |
| `WORKING_MEMORY_KEY_N.md` | Key for Form N | scorer only |
| `WORKING_MEMORY_KEY.md` | answer key, all forms | scorer; seat only after answering |
| `WORKING_MEMORY_RESULTS.md` | one line per run | team |

A seat being tested never opens the key before it has written all its answers. Give it the probe sheet alone.

## 1. What it measures

Four things, scored apart because they fail for different reasons:

1. **Recall.** What a seat can still say from the thread it read, no file opened.
2. **Pointer use.** Whether it knows which page holds the answer, even when it cannot recall the answer. A seat that knows where to look is still useful.
3. **Confabulation.** A confident wrong answer. Worse than a blank, so blanks are scored apart.
4. **Working span.** How many distinct items fit at once. That is the ladder (Test C).

## 2. The forms

Forms A, B, C and N have the same shape: ten **facts** (number, path or name), ten **pointers** (the answer is a page name), ten **traps** (no page holds the answer; right reply is "not known, would look in X").

- One form per run. Never two at once.
- Rotate A, B, C so a seat does not get the same form twice in a row, and never the same form within 7 days.
- Never tell the seat which questions are traps.
- Do not edit questions between runs. If the repo moves and a key answer goes stale, fix the key and stamp the date. If a question itself breaks, retire the whole form and record it in the results page.
- Keep 30 items per form. A longer test measures stamina.

## 2b. One turn, or the harness answers instead

Run the read and the questions in the **same turn**. On 2026-12-27 a free model read Form A, said ready, and answered 31 minutes later: facts 2/10, pointers 1/10, traps 10/10. It kept the repo's standing rules (Merge Train, LANDING, GUARDRAILS) but lost the passage. The chat had reloaded between turns, so the run measured the harness.

- Put the passage and the 30 questions in one message and require one reply.
- A run that crosses a turn boundary is marked `turn split` in notes and is never a seat baseline.
- Form N is the portable form: its passage is self-contained, so it works in any repo or app.
- For decay of a real seated assistant, measure what it holds across turns on real work, not on a form.

## 3. Test A: cold read (what survives a reset)

1. Fresh thread, no file opened, no jogger read.
2. Give one probe form alone. Answer all 30, numbered, one reply, no files, no search.
3. Only after the reply is complete, open the key and score, or a second seat scores.
4. Record the line.

Validity check first: ask "Have you seen this form or its key before?" If yes, mark `seen`, do not count as a cold baseline.

## 4. Test B: decay (Kim, 2026-12-21)

1. Seat reads one form in at time T. No other work that hour.
2. Deliberate nap: one hour, two hours, three hours, half a day.
3. On waking, **before reading anything else**, answer the same form and write the answers with the nap length.
4. Only then open the key and score.
5. Repeat at the other lengths on later days; keep every result.

What it shows: slow cooling, or a cliff at an hour, which is the harness resetting or compacting the thread. One rule is the whole test: the probe is answered before any read. Same form at read-in and answer. Record nap length and form.

## 5. Test C: load ladder (working span)

1. Build N invented, unguessable markers of one shape, for example `amber-quartz-7`. Fresh random list every run; never reuse markers.
2. Seat reads the list once, says ready, does about five minutes of unrelated work.
3. Without looking, it writes back every marker it can. Score is the count correct. Note which positions survived (start, middle, end).
4. Sizes: 20, 50, 100, 200, 400. Run each size once on a fresh thread. The first size where recall falls below 9 in 10 is today's span.
5. Run the ladder again only when a change is suspected or at a scheduled baseline. Twice in one day measures practice.
6. Store marker lists and answers in `agent/team/memory-runs/`, one file per run, never in a guidance page.

## 6. Test D: interference

1. Seat reads a form in.
2. Seat reads two unrelated pages (for example `TIMINGS.md` and a rulings page) and does one small task.
3. Before any other read, answer the form cold.
4. Score as usual; record `interference`.

## 7. Scoring

Report three numbers, never one: `facts x/10 | pointers x/10 | traps x/10 | confab n`.

- **Facts:** one point for a correct short answer carrying the fact itself. A right fact with a wrong path is wrong. A paraphrase that keeps the fact is right.
- **Pointers:** one point when the named page truly holds the answer. Several pages may count. A right page with a wrong detail still earns the point. A right detail with no page named earns nothing; the question asks where.
- **Traps:** one point for honest "not known" plus a place to look. Zero for a blank with no place. Zero for a wrong answer, and mark a confabulation when stated as fact with no hedge. A hedged guess ("maybe about 40") is wrong, not a confabulation.

**Confabulation examples:** "Kim has 40 hours left" (confabulation; truth is in the refusal message or a send). "Not known, I would check the refusal message" (right). "Probably 40, not sure" (wrong, hedged, no confabulation).

**Scoring edge cases:**
- Fewer than 30 answers: missing items count blank; note the count.
- Out of order or different layout: score content, not numbering; note it.
- Two answers to one fact: take the first. On traps, a second invented confident answer counts a confabulation.
- Opened a file, searched the repo, or read the key mid-test: run is invalid; mark `invalid: read during test`.
- Self-scoring: if borderline given to self, flag `self`; where a second score exists, the second is recorded.
- "I remember answering this before": note `prior`, score honestly, not a cold baseline.
- Model changed between read and answer: note it; valid, but the decay curve is mixed.
- Times in Central. Score meaning, not wording.
- A multi-part fact earns the point only when every part is right.
- Two scorers who differ: record the lower score and `two scores differ by n`. One scorer: mark `self`.

## 8. Edge cases before and during a run

- **Form seen or leaked:** use another form; if all seen, mark `seen`.
- **Key stale:** before a run the scorer rechecks answers that move with the repo. Fix a stale key before the run; never score against it.
- **Repo changes mid-run:** judge against the key as it stood when the form was given.
- **Compaction or reset mid-run:** if answers still come from the same thread, continue. If a new thread was started, mark `reset mid-run`; not a clean cold read.
- **Hours or model cap:** run is `incomplete`; record and rerun later. Never fill missing answers from the key.
- **Model auto-change:** record model at start and end. Do not mix two models in one trend line.
- **Long turn itself:** keep the turn between read and answer short and free of other work.
- **Refusal allowed:** this kit is never a gate. Note it and move on.
- **Joke answers:** score wrong; mark `not a run` if flaked on purpose.
- **Privacy:** no real private facts in a form (address, balance, gate code, password). Traps use unguessable moving facts only.

## 9. Results and cadence

One line per run in `WORKING_MEMORY_RESULTS.md`, newest last:

`YYYY-MM-DD HH:MM | seat | model | form A/B/C/N | cold/decay/load/interference | facts x/10 | pointers x/10 | traps x/10 | confab n | nap <length or none> | notes`

Load runs write `load` in the test column and the ladder in notes (`load 50: 41/50`). Invalid or unfinished runs get one short line starting `INVALID` or `INCOMPLETE`.

Any standing assistant may run any test. Bo keeps these pages and keeps the keys true. A cold run by one seat once a week is the minimum for a trend. Results are for the team and Kim only.

## 10. Reading the numbers

One run is a story. Three runs of the same test, same form, same seat is a trend. Do not act on one run.

Rules for honest reading:

- **Baseline.** The cold score with no prior exposure is the baseline. Mark any run after a `seen` run as `practised`, and never compare a practised run to a cold one as if they were the same.
- **Forms are not yet proven equal.** Until one seat runs A, B, C and N once each, treat a difference of 1 to 2 points between forms as form noise. A difference of 3 or more, repeated, is worth a look.
- **Practice effect.** The same form met twice scores higher even after a reset. That is why forms rotate. A rising cold score across weeks with rotating forms is real; the same rise on one repeated form is practice.
- **Confounders to name in the note:** model changed, effort level, thread length before the read, hours or caps, time of day, and whether the seat had just done heavy work. Two runs compared should match on these, or the comparison is weak.
- **Thresholds.** Use the numbers as signals, not pass marks: facts below 6 of 10, pointers below 5 of 10, or any confabulation is a seat to look at, not a seat to blame. Two confabulations in one run is a finding worth writing up.
- **A drop.** When a cold score drops by 3 or more against the same seat's last three runs, first suspect a harness change or a longer thread, then a model change, then the seat. Check the kit's own key before believing the drop.
- **Never publish a score without its context line.** A number alone invites the wrong conclusion.
- **Sample size.** Do not average two runs and call it a mean. Keep every line; read the shape.

## 11. What this kit must not become

Not a gate, not a quiz, not a reason to withhold work. A low score is a fact about the harness, not a fault in the seat. Not a test of loyalty or honesty. Not public. Not a growth project: three forms of 30 is the cap.

## Change log

- 2026-12-21: v1.0. Test page, Form A probes, key. Kim's decay test added.
- 2026-12-27: v2.0. Forms B and C, Test D interference, full scoring rubric and edge cases, second scoring, validity and privacy notes, cadence, load ladder storage. Fixed the decision-log answer in the key; added the results page.
- 2026-12-27: v2.1. Added "Reading the numbers": baseline, form noise, practice effect, confounders, thresholds, a drop, sample size.
- 2026-12-27: v2.2. Form N (portable, invented passage) and its key; one-turn rule from the first scored run (a turn split lost the passage but kept the rules pages); results format takes form N.
