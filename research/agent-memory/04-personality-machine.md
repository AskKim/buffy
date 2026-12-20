# Personality Machine: three memory architectures for AI companions

Link: https://www.personalitymachine.com/blog/how-memory-works
Date: 2026-03-28. Read 2026-12-19. Sent by Kim.
This is the best soft-content lead so far. It is built for companions, where remembering a person and keeping a voice are the same problem.

## Three versions, one after another

- **V1, pgvector.** Every candidate memory gets an importance score (1 to 10) from a small model, with pattern floors: "my name is" 0.85, goals 0.75, constraints 0.65, preferences 0.60. Then embed and store. Recall re-ranks by similarity, importance, user weight and a recency decay (0.995 per hour). Retrieval only fires on triggers ("remember", "my name") or a cadence.
- **V2, the scratchpad.** A flat list of typed entries, each with content, a type (identity, preference, goal, event, relationship, other) and time stamps. The whole list is put in the prompt every turn. A background worker reads the latest turn and returns add, update or delete moves. The unit of state is a **relationship**: profile (developer owned), memory (the scratchpad), and session state (temporary).
- **V3, the filesystem.** All context as real files: `memory/hot_context.md`, `memory/scratchpad.md`, `profile/user.yaml`, `workspace/AGENTS.md`, tools, skills, git. The agent moves around with ls, grep and cat. **hot_context.md** is the key file: the agent's own ~500 word summary of the relationship (profile, recent context, preferences, active tasks, facts), rewritten after each session. Concurrent sessions get git worktrees and merge back.

## Ideas worth taking

- **The agent curates its own summary after a session.** That is close to our `self.md` and recap, but as one short living file that chat reads first.
- **Typed entries** with a small fixed set of types, and add, update, delete as the normal moves. Our memory notes are already typed by meaning; writing the type could help.
- **Recency decay and an importance floor** are simple ways to keep old, trivial lines from crowding out real ones.
- **Relationship state is three buckets**: who the user is, what has been shared, and what is only true this session. We run all three in one folder today.
- **Fuzzy memory** as a design option: a companion allowed to say "that rings a bell, but I cannot quite place it". Open, not built there.
- Naming point for Kim: the author says they are pragmatic about names. Use "scratchpad" or "hot context" when it says the thing better than "episodic memory".

## Soft content

- The "behavior system": priority behaviors injected before the model runs, async behaviors after. This is the closest thing found so far to style and manner kept as its own layer.
- Their hardest open problem is "taste": what to remember, what to surface, and when. They call it a product question, not a retrieval one.

## Fit for us

Sits beside our per-assistant files more than any framework so far. Worth a revisit pass once the persona and voice leads are read.
