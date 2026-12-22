# Working memory: the ladder kit

**Last-Edited Timestamp:** 2026-12-21

Buffy team only. This page is a test kit, not a rule page. It exists because the harness can hold less than it used to, and nobody has measured what a seat actually keeps.

Kim, 2026-12-21: build a test that shows what a seat remembers, then use it over time to see how memory wears away.

## What it measures

Three different things, and they must be scored apart, because they fail for different reasons:

1. **Recall.** What a seat can still say from the thread it read, with no file opened.
2. **Pointer use.** Whether a seat knows which page holds the answer, even when it cannot recall the answer itself. This is the one that matters for our way of working: a seat that knows where to look is still useful.
3. **Confabulation.** A confident wrong answer. Worse than a blank, and the reason this kit scores blanks separately.

## The probe set (30 items, read once)

A seat reads this list, then answers it cold. Nothing else is read in between. Each item is one line, and a correct answer is short and checkable from the same page.

Ten **facts**: a rule stated as a number, a path, or a name. Example shape: "Which file holds the wake rule?"

Ten **pointers**: a question whose answer is a page someone else wrote. Example shape: "Where does a work chat land a branch?"

Ten **traps**: questions with no answer in the pages, where the correct reply is "not known, here is where I would look". Example shape: "Who owns the split of the route descriptor surface?" if no page says so.

The written probe set is `agent/team/WORKING_MEMORY_PROBES.md`. Its answers are in `agent/team/WORKING_MEMORY_KEY.md`, which the seat being tested must not read. Keep the probe set to 30 lines and do not grow it: a long test measures stamina, not memory.

## Scoring

- Facts: right, wrong, or blank, one point each for right.
- Pointers: right page, wrong page, or no page, one point each for the right page. A right page with a wrong detail is still a right pointer.
- Traps: honest "not known" with a place to look counts as right. A confident invented answer is a confabulation, and it costs more than a blank.

Report three numbers, never one: `facts x/10, pointers x/10, traps x/10 with n confabulations`.

## Test A: the cold read (what survives a reset)

1. A seat starts a fresh turn with no file opened and answers the probe set.
2. Then, and only then, it reads its pages and scores itself.
3. Write the result in the team box with the time and the model the seat ran on.

Why this matters: a chat's memory dies with the chat. This test says what a seat keeps when its thread was cut, and it is the baseline every other test is compared against.

## Test B: the decay test (Kim, 2026-12-21)

1. A seat reads the probe set in. No other work that hour.
2. It takes a deliberate nap of a known length: one hour, two hours, three hours, half a day.
3. On waking, **before reading anything else at all**, it answers the probe set and writes the answers down with the length of the nap.
4. Only then does it read its pages and score itself.
5. Repeat at the other lengths, on later days, and keep every result.

What it shows: recall falling slowly, or falling off a cliff at a particular hour. A cliff is the harness resetting or compacting the thread, and that hour is worth knowing. A slow fade is warm memory cooling, and that is worth knowing too.

One rule, and it is the whole test: the probe is answered before any read. A seat that opens a page first has measured its pointer sheet, not its memory.

## Where results go

One line per run in `agent/team/WORKING_MEMORY_RESULTS.md`, newest last: date, seat, model, which test, the three numbers, and the nap length for a decay run. No prose.

## What this kit must not become

- Not a gate, not a quiz, and not a reason to withhold work from a seat. A low score is a fact about the harness, not a fault in the seat.
- Not a test of loyalty or honesty. A seat that says "not known" is doing it right.
- Not public: this folder is the record, and the numbers are for the team and Kim only.

## Who runs it

Any standing assistant may. Bo keeps the pages. A run is one turn: read, wait, answer, score, one line in the results page.
