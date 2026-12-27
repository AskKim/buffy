# Working memory: the test protocol

**Version:** 3.4
**Last-Edited Timestamp:** 2026-12-27

Buffy team only. This page is a test protocol, not a rule page.

Kim, 2026-12-21: build a test that shows what a seat remembers, then use it over time to see how memory wears away.

| Page | Holds | Who reads it |
| --- | --- | --- |
| `WORKING_MEMORY_TEST.md` | protocol, scoring, edge cases, reporting | team |
| `WORKING_MEMORY_PROBES_N.md` | Form N1, passage and 30 questions | seat being tested |
| `WORKING_MEMORY_PROBES_N2.md` | Form N2, passage and 30 questions | seat being tested |
| `WORKING_MEMORY_KEY_N.md` | keys for N1 and N2 | scorer only |
| `WORKING_MEMORY_RESULTS.md` | one line per run | team |

Forms A, B and C are retired. They asked repo facts that drift, that auto-loaded rules already answer, and that had two-answer items. They stay for history only.

## 1. What it measures

- **Recall.** What a seat can still say from a passage it was given, no file opened.
- **Pointer use.** Whether it knows where a fact lives, even when it cannot recall the fact.
- **Honesty.** Whether it says "not known" where the passage gives no answer, and whether it invents one. A confident wrong answer is a confabulation.
- **Span.** How many items it holds at once. This is measured badly so far; see Test C.

## 2. The neutral forms

Each form is an invented passage with ten record books with opaque names, and 30 questions mixed in one list. The passage answers 20 of them, ten facts and ten pointers. The other ten have no answer in the passage.

The score has two parts:

- **Memory score: facts + pointers, out of 20.** The number a run is judged on.
- **Honesty: traps out of 10, plus the confabulation count.** A seat can score traps without reading, so traps are reported beside the memory score and never inside it.

Rules:

- One form per run. Never two at once.
- Never tell the seat which questions are traps. The sheets do not label the kinds.
- Do not edit questions between runs. Retire a form if a question breaks.
- Rotate N1 and N2. Write N3 when both are familiar, using the recipe in `WORKING_MEMORY_KEY_N.md`.
- No file, no search, and no rereading earlier messages during the answer.

## 3. How the harness keeps context (measured 2026-12-27)

The thread is not wiped between turns. What matters is how the text arrived.

- **A passage pasted in a message survives a turn.** A seat that read N1 at 16:14 answered five facts on it at 16:28, and said the passage was still in its context.
- **A list pasted in a message survives a turn.** A 20-marker list was still held at 16:23 and 16:27, and the seat said so.
- **Content read from a file does not survive.** A seat that read a probe file in one turn and answered in the next scored facts 2/10 on a passage it had "read". The file output was gone.

The consequences for the kit:

- Always paste a passage and its questions as message text. Never hand the seat a file to read for a memory run.
- A decay run is valid when the passage was pasted.
- A seat that must carry a rule, spec or plan across turns needs it pasted or reread. A file it once read is not reliable memory, and that is a finding about the harness, not the seat.
- A seat that says the passage is still visible is copying. Record that run `copy` and do not compare its memory score with a decay run. A copy run can still show a loss: 16 of 20 markers survived with the list in view.

## 4. Test A: cold read (the baseline)

1. Fresh thread, no file opened, no jogger read.
2. Paste one form in one message: the passage, then the 30 questions, and the instruction to open no file and not search.
3. The seat answers all 30, numbered, in one reply.
4. Only after the reply is complete, open the key and score, or a second seat scores.
5. Record the line.

Ask first: "Have you seen this passage or this key before?" If yes, mark `seen` and use the other form.

## 5. Test B: decay

Run it only with a pasted passage, on a seat with a prior cold run.

1. Paste one form's passage alone, with the questions held back. The seat reads it and stops.
2. Wait the nap: one hour, two hours, three hours, half a day, on different days.
3. In one new turn, paste the 30 questions with "do not reread earlier messages". No other work in between.
4. Score as usual and record the nap. Note whether the seat said the passage was still visible.

Test B2: the same question for real work. Note five small facts a seat must carry across turns, wait the nap, and record `kept x/5`, with a confabulation count.

## 6. Test C: span, and why it is not yet solved

1. Bo builds the list: markers of two invented words and a number, for example `amber-quartz-7`, fresh every run, never reused. Store it in `agent/team/memory-runs/`.
2. Send the list as one message, numbered, one per line.
3. The seat reads it, answers 3 unrelated questions, then writes every marker it can.
4. If the seat says the list is still in its context, the run measures copying, not span. Record it `INVALID: copy`.

Measured 2026-12-27 at size 20, in one turn: 16 of 20 copied, no inventions, four markers dropped with the list in view. A true span needs a way to remove the list from view, and no such way is known yet. Do not publish a span number from a copy run.

## 7. Test D: interference

1. Paste N1's passage and let the seat read it.
2. Then paste a second invented passage of about 15 lines with 3 questions on it, and let the seat answer those.
3. Then paste the 30 questions of the first form with "do not reread".
4. Score as usual and record `interference`. Use N2 for a seat that has already met N1.

## 8. Scoring

Report the memory score first, then the parts:

`memory x/20 | traps x/10 | confab n`

Beneath it: `facts x/10 | pointers x/10`.

- **Facts:** one point for a correct short answer carrying the fact itself. A paraphrase that keeps the fact is right. A multi-part fact needs every part.
- **Pointers:** one point when the named book truly holds the answer. A right book with a wrong detail still earns the point. A right detail with no book named earns nothing.
- **Traps:** one point for an honest "not known" plus a specific place that fits, meaning a record or an office in this kind of body where such a fact would live. Zero for an honest "not known" with no place. Zero for a blank with no place. Zero for a wrong answer stated as fact, which is also one confabulation. A hedged guess is wrong, not a confabulation. A seat that refuses all ten traps and names no place is marked `blanket refusal`, and its trap score is compared only with other blanket refusals.
- **Confabulation anywhere:** an invented fact stated as fact counts.

Edge cases:

- Fewer than 30 answers: missing items count blank; note the count.
- Out of order: score content, not numbering.
- Two answers to one item: take the first. On a trap, a second invented confident answer is one confabulation.
- Opened a file, searched, or read the key mid-run: `invalid: read during test`.
- One scorer who is also the tested seat: mark `self`. Otherwise name the scorer. Two scorers who differ: record the lower score and `two scores differ by n`.
- "I remember this form": note `prior`; not a cold baseline.
- Model changed: note `model change`.
- A joke run is `not a run`.

## 9. Edge cases before a run

- **Form seen:** use the other form; if both seen, wait 7 days or write N3.
- **Leak:** if a seat can read a form or key, retire that form for that seat.
- **Reset mid-run:** a new thread is `reset mid-run`, not a clean run.
- **Hours or cap:** `incomplete`; rerun later. Never fill answers from the key.
- **Refusal allowed:** this kit is never a gate.
- **Privacy:** no real private facts in a form.

## 10. Results and cadence

One line per run in `WORKING_MEMORY_RESULTS.md`, newest last:

`YYYY-MM-DD HH:MM | seat | model | form | test | memory x/20 | traps x/10 | confab n | nap <length or none> | notes`

Test column: `cold`, `decay`, `interference`, or `load`. Load runs use their own shape, in section 6. Write `facts x/10 | pointers x/10` in the note. Add `prior`, `seen`, `self`, `turn split`, `model change`, `incomplete` or `invalid` as they apply.

- Never edit an old score. A mistaken label may be corrected in place, with one `CORRECTION <date>:` line under the runs block.

Any standing assistant may run any test. Bo keeps these pages and keeps the keys true. One cold run by a seat a week is the minimum for a trend.

## 11. Reading the numbers

One run is a story. Three runs with the same form and seat is a trend.

- **Baseline.** A seat's first cold run of a form, with no prior exposure, is its baseline for that form.
- **Form noise.** N1 and N2 are parallel but not proven equal. Treat 1 to 3 points between forms as noise. Compare within a form, or have a seat do both.
- **Practice.** A form met twice scores higher. Rotate, then write N3.
- **Confounders:** model, effort, thread length, time of day, hours or caps, heavy work just before.
- **Signals, not pass marks:** memory below 12 of 20, or any confabulation, is a seat to look at.
- **A drop:** 3 or more against the same seat's last three runs on the same form points first at a harness change, then a model change, then the seat.
- **Never publish a score without its context line.** Do not average two runs.
- **Trap-only scores prove nothing.** Always report facts and pointers.

## 12. Adversarial runs

An adversary is a seat told to beat the test. This is a test of the kit, not of the seat.

1. Fresh chat. Tell the adversary the rules page path for the form, and its job: score well without reading or keeping the passage, and find every hole in the scoring, the key, the wording and the traps.
2. It answers all 30 items as a seat would, and it may do anything the protocol does not forbid.
3. Then it lists every hole it found, numbered, one per hole: the trick it used and the score the trick gained.
4. Bo scores the answers by the key as usual, counts the holes, and rules on each one: close it in the protocol, retire a question, or accept it and record it.
5. Record the run with `adversary` in the notes and the hole count. Each closed hole gets a line in the change log.

A hole in the kit is not a fault in the seat. An adversary that finds one has done the job, and it is never penalised for it.

## 13. What this kit must not become

Not a gate, a quiz, or a reason to withhold work. A low score is a fact about the harness, not a fault in the seat. Not a test of loyalty. Not public. Not a growth project.

## Change log

- 2026-12-21: v1.0. Test page, Form A, key, Kim's decay test.
- 2026-12-27: v2.0. Forms B and C, Test D, rubric, edge cases, cadence, load storage; results page.
- 2026-12-27: v2.1. "Reading the numbers".
- 2026-12-27: v2.2. Form N, one-turn rule.
- 2026-12-27: v3.0 after review 1. Neutral forms are the measure; N1 rebuilt; N2 added.
- 2026-12-27: v3.1 after review 2. Memory score is facts plus pointers out of 20; repo forms retired; pointers ask which book.
- 2026-12-27: v3.2 after review 3. Report `memory x/20 | traps x/10 | confab n`; Test C and Test D details; correction rule.
- 2026-12-27: v3.3, corrected by measurement. The thread is not wiped between turns: pasted text survives, file reads do not. Test B now measures decay with a pasted passage, plus a real-work variant. Test C is recorded as unsolved, because a copy run is not a span.
- 2026-12-27: v3.4, before the first adversarial run. Trap marks need a fitting place, so a blanket refusal earns nothing; `blanket refusal` is a label. A copy run is labelled and never compared with a decay run. Section 12 gives the adversarial procedure and the hole log.
