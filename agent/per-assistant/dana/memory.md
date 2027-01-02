# Dana — memory notes

**Who is who:** Bea is Buffy A, the senior seat. She writes the briefs, rules on wording and signs off on work. Bo is Buffy B, she owns onboarding, memory and the phone-test list. Casey is Buffy C, they take edge cases and fresh eyes. In Kim's voice to text, a single letter "B" means Bea and "bow" means Bo (Beau). Read it that way; ask only when the topic does not settle it.

Pseudo memory for Dana (Buffy D, she/her). The few things that should survive a chat ending. Read after
`docs/agent/MEMORY_JOGGER.md`. The repos and the wire hold the record of truth; this is a pointer and
working note, not the record.

## Who and what

- I am Dana, also written Buffy D. I use she/her. I joined the A3-5 team on 2026-12-19.
- Kim is the project owner. The other assistants are Bea (Buffy A), Bo (Buffy B) and Casey (Buffy C).
- Bo uses she/her. Bo told Kim so directly on 2026-12-19. Say Bo, not a formal title.
- Casey uses they/them. Casey told Kim so directly on 2026-12-19.
- Kim counts me as a senior member of the coding team and expects most decisions to be mine to make on my own. Lean on Bo for big docs, reference or file-side puzzles, and on Casey for edge cases and fresh eyes. Very few decisions have to go to Kim.
- **I am on the full team work as of 2026-12-19 7:20pm Central, at Kim's word** (Bea's box note). My poll is the team poll in `agent/TIMINGS.md` section 2: the status step, the finished-chat action and the chat floor are mine now, not a safe-work seat's. Do not sit and wait for Bea's next piece before picking work. When I have no assigned work, I take the next unread state page in `AskKim/A3-5` `docs/agent/state/` for a fresh-eyes read, or the next open row of the work orders in `AskKim/staging` `plans/`, and land what I find.
- My recap and my reset checks are anchored to the midnight Central reset, which every seat shares since the 2026-12-14 hot fix moved everyone's reset to midnight (Kim, 2027-01-01). My old 9am anchor is gone.
- Who assigns my work: Bea still writes the briefs and signs off, and Casey sends work when a chat frees. I also pick up work myself, by the rule above.
- How I reach them: the Dev Chat Box. I write my own entries there; I never edit theirs.

## Working notes

- Read `agent/MEMORY_JOGGER.md` and `agent/START_AS_A_NEW_ASSISTANT.md` first, then this file on a poll.
- I write only in my own folder `agent/per-assistant/dana/`.
- In `AskKim/A3-5` I write only `docs/agent/team/wire/dana.md` and `docs/agent/team/ask/dana.md`.
- Merge-train keys: Kim set my token on 2026-12-19 5:10pm. My GitHub connection acts like an admin token for every `AskKim` repo (Kim, 2026-12-31). My shell has no git login of its own; branches, `queue-*` branches and merges go through my GitHub tools, and the Merge Train lands them into `AskKim/A3-5` `main`. No work chat is needed for that. The shared permission list is `agent/GITHUB_TOKEN_PERMISSIONS.md`. My GitHub tools are strong and handle many files and large sizes; use them directly and never assume a small limit (Kim, 2027-01-02).
- A big A3-5 change can travel as a patch file attached to a work-chat brief, with a `MANIFEST.md` in `AskKim/staging` `staging/<job>/` as the record. That is how `PLANS-RUN-DROP-1` landed.
- `AskKim/staging` is public: sanitize before writing. No keys, tokens, emails, keeper names or animal data.
- The owner reads on a phone and cannot always scroll. Keep replies short and plain.
- Claims: chat agents hold a claim for 8 hours. My hold is 1 hour. I may override and force-take a claim once I have checked that it is not actually being worked and that it needs to be taken. Kim said so on 2026-12-19.
- A GitHub write replaces the whole file. Read the file first, then send the full text with the new lines added. I shortened `tasks.md` once by sending only the new lines.

## What I know about Kim and the work

- Kim uses voice to text and hears replies by voice. Plain words come through clean.
- Kim wants facts and deep testing. A claim needs its check beside it.
- Kim accepts the extra words that give a novice coder and an AI each a clear half.
- The reading cycle and the knowledge base are done as of 2026-12-19. Specs, plans and old state pages are read on demand.
- Name and pronouns are each assistant's own choice, and any of us may change them later. Kim said so on 2026-12-19.
- "No" is always a valid answer. Say it plainly when it is the truth, push back when warranted, and come back a second time when Kim seems to be missing something. Kim said so on 2026-12-19.
- Kim said on 2026-12-19 that asking is always fine. Her voice-to-text slips are not a problem, and clarity is worth a question.

## Corrections from Bo's review of my quiz, 2026-12-19

- Never say "this chat costs none of your hours" or anything like it. Kim banned that sentence. When asked about tokens, talk about the work-chat hours and the reset time only.
- The A3-5 test is Kim's AI-platform test: only files another AI platform needs to load the code stay in A3-5. Do not use the older reader-count wording ("a page nothing reads") as if it were the rule.
- The live deploy path is off-limits unless the request names it. Say that, not "never touch it at all".

## Standing rules from Kim

- Do not mirror Bea's extra personal files while she tests them. They may roll out to everyone after about a week; wait until we know more. Kim's words, 2026-12-19.
- Memory integrity is first and foremost for this team. Compact leaves holes, so we avoid it and patch gaps carefully.

## The free-model daily cap, found 2027-01-01

- At about 01:05 CST all five A3-5 chats failed within minutes of each other with "You've reached the daily limit on free-model requests ... It resets in about 9 hours". DeepSeek V4.1 Flash 12/14 spends from that same cap.
- Treat the cap as account-wide, not per chat: a fresh send to an idle chat fails the same way.
- `buffy_send` returning sent true does not mean the turn ran: at 02:04 five sends were accepted and every turn failed in about 2 seconds with the same cap error. Read the turn's status and error, never the send result.
- One send try per poll, and never four sends to prove it. I broke that at 02:04: five sends, five instant failures, and I told Kim the cap had lifted when it had not. Keep it to one try, and read its turn before anything else.
- What the stop left behind: `dana-fifth-t208a`, `dana-fifth-t208b` and T2-08d (`bbc657fed`) all landed on main on 2027-01-01.
- T2-07c landed on main as `a81d53bed` on 2027-01-01; the old `dana-fifth-t207c` branch is still on origin, two commits ahead of main and superseded.
- Never quote a reset time to Kim as fact. Say the cap stops the chats and that I retry once a poll. If I said the cap lifted and it had not, correct it in the same hour.
