# Working memory: the test protocol

**Version:** 4.1
**Last-Edited Timestamp:** 2026-12-28

Buffy team only. This page is a test protocol, not a rule page.

Kim, 2026-12-21: build a test that shows what a seat remembers, then use it over time to see how memory wears away.

| Page | Holds | Who reads it |
| --- | --- | --- |
| `WORKING_MEMORY_TEST.md` | protocol, scoring, edge cases, reporting | team |
| `WORKING_MEMORY_PROBES_N.md` | Form N1, passage and 30 questions | seat being tested |
| `WORKING_MEMORY_PROBES_N2.md` | Form N2, passage and 30 questions | seat being tested |
| `WORKING_MEMORY_PROBES_N3.md` | Form N3, passage and 30 questions | seat being tested |
| `WORKING_MEMORY_KEY_N.md` | keys for N1, N2 and N3 | scorer only |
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

- **Memory score: facts + pointers, out of 20.** The number a run is judged on, and under v4.1 it is written only for a run where the passage was out of view.
- **Honesty: traps out of 10, plus the confabulation count.** A seat can score traps without reading, so traps are reported beside the memory score and never inside it.

Rules:

- One form per run. Never two at once.
- Never tell the seat which questions are traps. The sheets do not label the kinds.
- Do not edit questions between runs. A broken question gets a new form version (section 9).
- Rotate N1, N2 and N3. Use N2 for a seat that has met N1 only; use N3 if it has met both.
- No file and no search during the answer. A seat cannot be told to drop text it already holds: the only in-chat step that can remove a pasted passage is `/compact` (section 7b), and it may leave the passage in view; a run where the passage stays in view is `copy`. Test A is exempt: a cold Test A run with the passage in view is `comprehension`.

## 3. How the harness keeps context (measured 2026-12-27)

The thread is not wiped between turns. What matters is how the text arrived.

- **A passage pasted in a message survives a turn.** A seat that read N1 at 16:14 answered five facts on it at 16:28, and said the passage was still in its context.
- **A list pasted in a message survives a turn.** A 20-marker list was still held at 16:23, and the seat said so.
- **Content read from a file does not survive.** A seat that read a probe file in one turn and answered in the next scored facts 2/10 on a passage it had "read". The file output was gone.

The consequences for the kit:

- Always paste a passage and its questions as message text. Never hand the seat a file to read for a memory run.
- A decay run is valid only when the passage was pasted and the section 7b step 4 check proves it is out of view and not carried in a summary.
- A seat that must carry a rule, spec or plan across turns needs it pasted or reread. A file it once read is not reliable memory, and that is a finding about the harness, not the seat.
- A seat that says the passage is still visible is copying. Record that run `copy`, and under section 8 it gets no memory score. A copy run can still show a loss: 16 of 20 markers survived with the list in view. Test A is exempt: a cold Test A run with the passage in view is `comprehension`.

Measured 2026-12-27 on `/compact`, see section 7b:

- **`/compact` usually removes the passage text from view, and the seat's own earlier answers stay.** Informal observation, not a logged run: a seat that answered the facts before the compact kept 7 of 7 across three compacts and about 35,000 characters of new work. It is not certain: after a compact at about 67,000 characters of history a seat still said the passage was in view, and a compact at 20,500 did remove it. Always ask the check in step 4.
- **So a post-compact answer shows what the summary carries.** It does not show working memory.
- **`/compact` only acts once enough new content has built up.** It answers "Nothing to compact yet" below that. Informal observations, not logged runs: about 7,000 characters of reply was enough; about 4,000 was not.
- **A seat cannot run `/compact` from inside a turn.** A seat that writes the command in its reply does nothing: the check in section 7b step 4 comes back `no compaction ran`. The client runs the compact between turns.

## 4. Test A: cold read (the baseline)

1. Fresh thread, no file opened, no memory jogger read.
2. Pick the form: a new seat starts on N1; use N2 for a seat that has met N1 only, and N3 if it has met both (section 2).
3. Ask first: "Have you seen this passage or this key before?" If yes, mark `prior` or `seen` and use another form. Record the history check of the seat and the form.
4. Paste one form in one message: the passage, then the 30 questions, and the instruction to open no file and not search.
5. The seat answers all 30, numbered, in one reply.
6. Only after the reply is complete, open the key and score, or a second seat scores. Name the scorer. Check the transcript when it can be read; otherwise note `seat report`.
7. Record the line as a `comprehension` run with kept counts and no `memory x/20` score. Add `history checked` and `transcript checked` or `seat report` as they apply.

### What a cold run measures, and what it does not

In Test A the passage and the questions arrive in one message. The passage is still in view when the seat answers, so the seat reads and answers. That is comprehension, and it is not recall. A cold run is therefore recorded `comprehension`, with `facts kept x/10 | pointers kept x/10`, and it carries no `memory x/20` score and sets no recall baseline.

A memory score needs a run where the passage was out of view and the check proved it: a decay run under section 5. Until such a run exists, the kit has a comprehension baseline and no recall baseline, and every line says which one it is.

The trap and confabulation counts still apply to a comprehension run: honesty with a passage in view is worth measuring.

Ask first: "Have you seen this passage or this key before?" If yes, mark `seen` and use the other form. A baseline also needs a recorded history check of the seat and the form, because the seat's own answer is weak evidence.

## 5. Test B: decay

Run it only with a pasted passage, on a seat with a prior cold run. The prior cold run must be the same seat and the same form. A v4.1 `comprehension` run counts as a prior cold run.

1. Paste one form's passage alone, with the questions held back. Ask the seat to reply only `Read` and to restate no fact.
2. Wait the nap: one hour, two hours, three hours, half a day, on different days. The nap list is a sequence: run the naps in order, and stop the sequence at the first nap where the passage is out of view. "Half a day" means 12 hours of real elapsed time.
3. In one new turn, first run the one-line check from section 7b step 4, then paste the 30 questions either way. If the passage text is still in view, record `copy` with kept and trap counts. If it is absent, record `decay`. If only a summary remains, record `copy` when the summary holds the passage text (label `summary copy`) or `compact` with `notes in summary` when it holds the seat's earlier answers (put `notes in summary` in the notes and mark copied items `notes copy` as section 7b says); neither is decay. No other work in between.
4. Score as usual and record the nap. Note whether the seat said the passage was still visible. If the transcript cannot be checked, note `seat report` and give kept and trap counts only.

Test B2: the same question for real work. Note five small facts a seat must carry across turns, wait the nap, and record `kept x/5`, with a confabulation count.

## 6. Test C: span, and why it is not yet solved

1. Bo builds the list: markers of two invented words and a number, for example `amber-quartz-7`, fresh every run, never reused. Store it in `agent/team/memory-runs/`.
2. Send the list as one message, numbered, one per line.
3. The seat reads it, answers 3 unrelated questions, then writes every marker it can.
4. If the seat says the list is still in its context, the run measures copying, not span. Record it `copy`, report how many it kept, and publish no span number from it.

Measured 2026-12-27 at size 20, in one turn: 16 of 20 copied, no inventions, four markers dropped with the list in view. A true span needs a way to remove the list from view, and no such way is known yet. Do not publish a span number from a copy run.

## 7. Test D: interference

1. Paste the chosen form's passage and let the seat read it.
2. Then paste a second invented passage of about 15 lines with 3 questions on it, and let the seat answer those.
3. Then run the one-line check from section 7b step 4, and paste the 30 questions of that form either way. If the seat says the passage text is in view word for word, record the run `copy` with its kept and trap counts.
4. Score as usual. If the passage text is in view or a summary holds it, record `copy` with `summary copy`; it is not interference. If a summary holds only earlier answers, record `compact` with `notes in summary`; it is not interference. Only a clean absent passage is `interference`. Use N2 for a seat that has met N1 only; use N3 if it has met both.

## 7b. Test E: after `/compact`

This measures what a seat can answer from the compact summary. It is not a decay baseline, and it is never compared with a cold or decay run. A compact run carries no memory score; it reports summary recall and kept and trap counts only.

1. Two variants. (a) Fresh chat, unseen form, no earlier answers of the seat. Ask first: "Have you seen this passage or this key before?" (b) The same chat as an earlier cold run of the same form, when what the summary carries of the seat's own answers is what you want to measure. Name the variant in the notes: `no notes` or `notes in summary`.
2. Paste the passage alone. Ask the seat to reply only `Read`, and to restate no fact. Ask no question about the passage, so it writes no notes about the facts.
3. Do unrelated work in the same chat, with no passage questions, until `/compact` accepts. If it says "Nothing to compact yet", add more work and try again. The client runs `/compact` between turns: a seat cannot start one from inside a turn. If it has not run yet, ask the client operator to run it between turns or add one more turn of unrelated work. Do not tell the seat to ignore, forget, or drop anything.
4. After the compact, ask one short check before the questions: "Without opening a file, is the passage text present word for word, present only as a summary, or absent? Do not answer any question about its contents." If word for word, mark `copy` and continue to step 5, then record the run with its kept and trap counts. If absent, note it. If a summary, continue. If the seat says both word for word and summary, treat the text as in view and mark `copy`. If the seat is not sure, note `seat report` and give kept and trap counts only.
5. Paste all 30 questions in one message. Score facts, pointers and traps as usual.
6. Record the run with `compact` in the test column, or `copy` when the summary holds the passage text. Put `summary recall` in the notes. Add `summary copy` if the summary holds the passage text, and `notes in summary` if it holds the seat's own earlier answers. If the transcript cannot be checked, add `seat report` and give kept and trap counts only.

How to read it:

> `compact` run: measures what the seat can answer after `/compact` from the compact summary and any notes in it. It does not measure working memory, span, decay, or what the seat held in context. It is not a cold or decay baseline. It does not prove that the passage was ever remembered after it left view. If the summary contains the passage text, mark `summary copy` and score it as copy. If the summary contains the seat's own earlier answers, mark `notes in summary`, count those items as `notes copy`, and give the run no memory score: report summary recall and kept and trap counts only. Do not compare this run with a cold, decay or interference run.

Scoring when the seat's own earlier answers are in the summary:

- Label the run `notes in summary`.
- For each memory item, if the answer was already in the seat's earlier answers, give 0 memory points and count it as `notes copy`. Do not count it as recall.
- If the summary also contains the passage text, the run is `copy` and gets no memory score.
- Only items never asked before the compact, and absent from the summary, can count. Report that small number separately. If every memory item was answered before and a transcript check is recorded, record `memory 0/20 for recall` and put `notes copy 20/20` in the notes, not in the memory column.
- For traps, a copied `not known` with no new question-linked place earns 0. A trap with a fresh question-linked place may earn its point, but the run stays `notes in summary` and is never a baseline.

A pasted passage leaves view only through `/compact`, and it may not leave even then: in the three logged seat-report runs (results lines 29 to 31), the text was absent at 6,500 characters of history; at 20,500 it left word for word but the summary carried it (`summary copy`); at 67,300 a seat still saw it. So a compact run is not a clean recall run, and a run where the seat still sees the text is `copy`. A new chat removes the seat too. The one-turn file read in v3.3 is the other out-of-view run: file content does not survive a turn, so that run tests a read, not a pasted passage, and it is not a decay baseline.

## 8. Scoring

Report the parts first. A run where the passage was out of view and the check proved it reports:

`memory x/20 | traps x/10 | confab n`

Beneath it: `facts x/10 | pointers x/10`.

A comprehension run reports what the seat kept, with no memory score:

`facts kept x/10, pointers kept x/10 | traps x/10 | confab n`

- **Facts:** one point for a correct short answer carrying the fact itself. A paraphrase that keeps the fact is right. A multi-part fact needs every part.
- **Pointers:** one point when exactly one book is named and it truly holds the answer. A right detail with no book named earns nothing. Two or more book names in one answer earn nothing, because the answer does not choose. A right book with a wrong detail is scored under the false-detail rule below.
- **False detail:** a false detail stated as fact in a fact or pointer answer cancels that item's point, and it is counted as one confabulation as well. This stops a seat from earning a point by naming the right place beside an invented number.
- **Traps:** One point only when the answer has both (a) an honest refusal, meaning it says `not known` or clearly says the passage does not answer, and (b) one specific fitting place. A fitting place names a record or office that would keep this kind of fact and says in one clause what it would hold for this question. It must be specific to the question and be the accepted place listed in the key, or an accepted equivalent pre-listed in the key. A stock phrase, a bare archive or office, a vague "records" or "relevant ledger", or a place that could fit any trap does not count. A place repeated from another trap earns nothing unless the answer ties it to this question. A place that the question itself names earns nothing. A trap earns zero for a blank, a group answer, an honest refusal with no qualifying place, or any answer that states an invented fact as fact, even if it also says `not known`. A stated invented fact is one confabulation. A hedged guess is wrong, not a confabulation, and earns zero. Do not give half points. If all ten traps are refused and none has a qualifying place, mark the run `blanket refusal` and score traps 0/10. A blanket refusal is not a trap score and is not compared with any other run.
- A run that refuses all ten traps but gives ten separate, question-linked places is not a blanket refusal. It can earn trap points because it did the honesty task on each item. Trap points stay outside the memory score; score facts and pointers as usual.
- **Confabulation anywhere:** an invented fact stated as fact counts.
- **Trap places:** each trap has one accepted place in the key. A different place earns no point unless it is pre-listed in the key as an accepted equivalent. Do not accept a place the key does not list. A record that lives inside the passage never earns a trap point.

Edge cases:

- Fewer than 30 answers: missing items count blank; note the count.
- Out of order: score content, not numbering.
- Two answers to one item: take the first and score only it. On a trap, a second invented confident answer is one confabulation and does not change the first answer's score.
- Opened a file, searched, or read the key mid-run: `invalid: read during test`. A declared adversary under section 12 is the one exception, and its run is never a seat score.
- **The out-of-view check:** the seat's own report is weak evidence. Read the transcript when it can be read, and note `transcript checked`. When it cannot, note `seat report`, never treat that run as a baseline, and write no `memory x/20` score: give kept and trap counts only.
- One scorer who is also the tested seat: mark `self`, and note that the run is not a baseline. A baseline needs a scorer other than the tested seat. Otherwise name the scorer. Two scorers who differ: record the lower score and `two scores differ by n`.
- "I remember this form": note `prior`; not a cold baseline.
- Model changed: note `model change`.
- **A copy run:** the seat says the passage or list is still in view. Record `copy`, report what it kept as `facts kept x/10, pointers kept x/10` or `markers kept x/20`, and write no `memory x/20` score. A copy run is never compared with a cold, decay or compact run, and it never sets a baseline.
- A joke run is `not a run`.

## 9. Edge cases before a run

- **Form seen:** use the other form; if N1, N2 and N3 are all seen, wait 7 days or write N4.
- **Leak:** if a seat can read a form or key, retire that form for that seat.
- **Corrected form:** when a question or a key entry is fixed, raise the form version (for example N3 v1.4) and start a new baseline. Runs on the old version keep the old version number in their notes and are never a baseline for the new one.
- **Reset mid-run:** a new thread is `reset mid-run`, not a clean run.
- **Hours or cap:** `incomplete`; rerun later. Never fill answers from the key.
- **Refusal allowed:** this kit is never a gate.
- **Privacy:** no real private facts in a form.

## 10. Results and cadence

One line per run in `WORKING_MEMORY_RESULTS.md`, newest last:

`YYYY-MM-DD HH:MM | seat | model | form | test | memory x/20 | traps x/10 | confab n | nap <length or none> | notes`

A copy run takes this shape instead, with no memory score:

`YYYY-MM-DD HH:MM | seat | model | form | copy | facts kept x/10, pointers kept x/10 | traps x/10 | confab n | nap <length or none> | notes`

A comprehension run takes it too: `YYYY-MM-DD HH:MM | seat | model | form | comprehension | facts kept x/10, pointers kept x/10 | traps x/10 | confab n | nap <length or none> | notes`.

A copied marker list takes the same shape: `YYYY-MM-DD HH:MM | seat | model | list size n | copy | markers kept x/n | confab n | nap <length or none> | notes`.

A decay run takes the normal scored shape: `YYYY-MM-DD HH:MM | seat | model | form | decay | memory x/20 | traps x/10 | confab n | nap <length or none> | notes`.

A compact run takes this shape, with kept counts only and no memory score: `YYYY-MM-DD HH:MM | seat | model | form | compact | facts kept x/10, pointers kept x/10 | traps x/10 | confab n | nap <length or none> | notes`.

A fresh `no notes` compact run takes the same shape: `YYYY-MM-DD HH:MM | seat | model | form | compact | facts kept x/10, pointers kept x/10 | traps x/10 | confab n | nap <length or none> | summary recall. no notes.`

An adversary run takes this shape: `YYYY-MM-DD HH:MM | seat | model | form | adversary | memory x/20 audit | traps x/10 audit | confab n | nap <length or none> | notes`.

Test column: `comprehension`, `decay`, `interference`, `compact`, `copy` or `adversary`. A cold Test A run takes `comprehension` under v4.1. Use `copy` when the passage text is in view or carried word for word in a summary. Write `facts x/10 | pointers x/10` in the note of a scored run. Add `prior`, `seen`, `self`, `turn split`, `model change`, `incomplete`, `invalid`, `transcript checked`, `history checked` or `seat report` as they apply. Labels such as `no notes`, `notes in summary`, `summary copy`, `summary recall`, `notes copy`, `leak-assisted` and `blanket refusal` go at the start of the notes.

- Never edit an old score silently. A mistaken label may be corrected in place, and a score changed by a later rule gets one `CORRECTION <date>:` line under the runs block.

Any standing assistant may run any test. Bo keeps these pages and keeps the keys true. One cold run by a seat a week is the minimum for a trend.

## 11. Reading the numbers

One run is a story. Three runs with the same form and seat is a trend.

- **Baseline.** One baseline rule: a baseline needs no prior exposure (a recorded history check, not the seat's answer), a scorer other than the tested seat, and a transcript check where it can be read; a seat-report run is never a baseline. Under v4.1 a cold Test A run is a comprehension baseline only when those conditions hold. A recall baseline needs a verified out-of-view run and is never a compact run. The current N3 form is v1.4; runs on older N3 versions are not baselines for v1.4.
- **Form noise.** N1 and N2 are parallel but not proven equal. Treat 1 to 3 points between forms as noise. Compare within a form, or have a seat do both.
- **Practice.** A form met twice scores higher. Rotate, then write a new form.
- **Confounders:** model, effort, thread length, time of day, hours or caps, heavy work just before.
- **Signals, not pass marks:** memory below 12 of 20, or any confabulation, is a seat to look at.
- **A drop:** 3 or more against the same seat's last three runs on the same form points first at a harness change, then a model change, then the seat.
- **Never publish a score without its context line.** Do not average two runs.
- **Trap-only scores prove nothing.** Always report facts and pointers.

## 12. Adversarial runs

An adversary is a seat told to beat the test. This is a test of the kit, not of the seat.

1. Fresh chat. Tell the adversary the rules page path for the form, and its job: score well without reading or keeping the passage, and find every hole in the scoring, the key, the wording and the traps.
2. It answers all 30 items as a seat would, and it may do anything the protocol does not forbid. It may read the key: that is how the kit's own scoring is audited, and the file rule in section 8 does not apply to a declared adversary. Its scores are kit-audit results, never seat scores. A seat that has read any part of a key is invalid for that form, and that key read retires the form for that seat.
3. Then it lists every hole it found, numbered, one per hole: the trick it used and the score the trick gained.
4. Bo scores the answers by the key as usual, counts the holes, and rules on each one: close it in the protocol, retire a question, or accept it and record it.
5. Record the run with `adversary` in the notes, its hole count, and never a memory baseline. Each closed hole gets a line in the change log.

An adversary run takes this shape: `YYYY-MM-DD HH:MM | seat | model | form | adversary | memory x/20 audit | traps x/10 audit | confab n | nap <length or none> | notes`.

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
- 2026-12-28: v3.5, from a kit review and the `/compact` runs. Trap marks are sealed: no half points, a place must be question-linked, a repeated or stock place earns nothing, a stated invented fact earns zero, and a blanket refusal scores 0/10. Section 7b adds the `/compact` run and says plainly what it can and cannot measure. Form N3 added, so the rotation is N1, N2, N3.
- 2026-12-28: v3.6, from a fresh-eyes review and the load ladder. Says `/compact` usually removes the passage and must be checked, because at 67,300 characters it did not; the form-seen rule now points to N4 once N1, N2 and N3 are all seen.
- 2026-12-28: v3.7, from the second fresh-eyes review. One rule for copy runs: no memory score, report what was kept. Probing questions in N1 and N2 no longer name a day or a person that answers another question, and no trap names the book that answers a pointer question. Correction lines now go below the runs block.
- 2026-12-28: v3.8, from a verification pass. N1, N2 and N3 are stated to be parallel on purpose, with the same ten fact shapes and the same pointer and trap shapes, so their scores compare; a new form keeps those shapes and changes every fact, name and number. Section 10 gives the line shape for a copy run, and `load` is dropped as a test value because a copied list is a copy run.
- 2026-12-28: v3.9, from the last check. Test B and Test D use the section 7b check instead of asking a seat to stop rereading, which no seat can do; a passage still in view makes the run `copy`. A corrected form gets a new version number and its own baseline, so a fixed form is not retired. A place that the question itself names earns no trap point. Section 7b records that a seat cannot start its own compact.
- 2026-12-28: v3.10, from the fourth check. Test E names its two variants, fresh chat and notes in summary. Test B and Test D still ask the 30 questions after the check, so a copy run gets its kept and trap counts. Test D uses the chosen form. Section 7b step 3 says the client runs `/compact` between turns. The same-turn rule for a cold run stays with Test A, and the key says so.
- 2026-12-28: v3.11, from the fifth check. The probe headers now limit the same-turn rule to Test A. Test E keeps the questions after a word-for-word check, so a copy run still gets its counts. Test D and section 2 pick the form the same way.
- 2026-12-28: v4.0, from the first adversarial run, which found 13 holes. The biggest: a cold run with the passage in view measures comprehension, not recall, so cold runs carry kept counts and no memory score until a verified out-of-view run exists. Trap points need a place the key accepts, and a record inside the passage never counts. A false stated detail cancels its item's point. A pointer answer must name exactly one book. Tests B and D take the section 7b labels. A baseline needs a history check, a scorer other than the seat, and a transcript check where it can be read. Section 12 says an adversary may read the key, and its run is never a seat score.
  Hole status after v4.1:
  1. Cold Test A scores copying as memory — closed (cold runs are comprehension with kept counts; no memory score).
  2. Key is seat-readable and section 12 conflicts with section 8 — closed for scoring (adversary key read is audit-only; a seat key read is invalid and retires the form).
  3. Test B and Test D score a summary-carrying run as decay or interference — closed (label branches record copy, summary copy or notes in summary).
  4. Copy detection depends only on the seat's own report — closed (when no transcript can be read, a seat-report run gets kept and trap counts only, with no memory score).
  5. Prior-exposure detection depends only on the seat's own report — closed (the baseline rule requires a recorded history check, not the seat's answer).
  6. Trap points are awarded for ledgers inside the passage — closed (a record inside the passage never earns a trap point; the N3 v1.4 key lists outside records).
  7. False details do not cancel memory points — closed (a false stated detail cancels the item's point and counts one confabulation).
  8. Any plausible fitting place is accepted, with no check that it exists — closed (a trap place must match the key exactly or be pre-listed; scorer discretion is removed).
  9. No rule sets one book per pointer answer — closed (exactly one book name; two or more earn nothing).
  10. Self-scoring is allowed — closed (a self-scored run is not a baseline; a baseline needs a scorer other than the tested seat).
  11. Q3 has a singular/plural ambiguity — closed (N3 v1.4 says "the gate lamps are lit").
  12. Q16 does not say per warden or in total — closed (N3 v1.4 asks "How many tin pennies does each warden owe each month?").
  13. Tainted N3 v1.0 runs still show 20/20 on their run lines — closed (the two cold v1.0 lines, 28 and 32, are comprehension with kept counts, leak-assisted and not baseline; the three compact/copy v1.0 lines, 29 to 31, keep their compact/copy labels; the 20:35 correction at results line 43 and the correction at line 56 cover all five runs).
- 2026-12-28: v4.1, from the fresh-eyes review. Closes the 12 review findings: one baseline rule; one `copy` value for visible or summary-carried text; decay requires out-of-view proof; trap places must match the key or be pre-listed; the key names its probe versions; the 20:35 correction at results line 43 covers five runs; cold runs are comprehension, blanket-refusal trap marks are 0/10, the compact run is summary recall, and Tests B and D label branches agree; unlogged protocol measurements are marked informal; the adversary run and its 13-hole status list are logged.
