# Adding a teammate: every place their name goes

**Last-Edited Timestamp:** 2026-12-31

One file, written at Kim's word on 2026-12-20. It lists every place that has to change when a new teammate joins the Buffy team, and every place that is Kim's to do. Checked against the tree on 2026-12-20; wake file and watcher added 2026-12-21.

## Step 0: the name comes first

Nothing below can start until the new teammate has these, and Kim settles them:

- **Short name**: lowercase, one word, no spaces (`bea`, `bo`, `casey`, `dana`, `nora`). It is their file name, their wire and ask signature, and the word in every list below.
- **Buffy letter**: the next one is **Buffy F**.
- **Alias**: Kim allows each Buffy to pick one (`Casey` for Buffy C, `Dana` for Buffy D, `Nora` for Buffy E). Their own choice, or Kim's.
- **Pronouns**: as they prefer them.

If a list below does not have the new name in it, the checks refuse their first entry. The roster is closed on purpose.

**Access Kim grants on day one:** the private team portrait archive ("Who is Kim — private team portrait", section E item 1) and the Dev Chat Box (section E item 2). Neither is in a repo and no file change gives them. A new teammate is not expected to know they exist, so Kim grants them when someone joins; the new teammate's first page names the portrait (`agent/START_AS_A_NEW_ASSISTANT.md`).

## A. In `AskKim/A3-5` (protected main: your own queue branch, through the Merge Train)

1. **`scripts/lib/teamWire.ts`** line 39: add the name to `PERSON_AUTHORS`. One list feeds all three: the wire, the ask line (`ASK_AUTHORS` in `teamAsk.ts` is the same list) and the wake-card check (a chat label may not be a person's name).
2. **Roster tests**: `src/domain/__tests__/teamWirePerAuthor.test.ts` line 54 and `src/domain/__tests__/teamAskPerAuthor.test.ts` line 60 assert the exact list. Add the name in both, in the same order.
3. **New wire file**: `docs/agent/team/wire/<name>.md`, one entry in the wire shape. Then rebuild the index with `npm run wire:index`.
4. **New ask file**: `docs/agent/team/ask/<name>.md`, same idea. Then rebuild with `npm run ask:index`. (The ask line still exists as of 2026-12-20.)
5. **Pages that count or list the people**: `agent/team/WIRE.md`, `docs/agent/team/ASK.md`, `docs/agent/team/README.md`, `docs/agent/team/wake/README.md` (the line "one of the seven people's names").
6. **`docs/README.md`** rows 101 and 107 list every wire and ask author file: add the new one.
7. **Comment headers only**, no code: `scripts/lib/teamWire.ts` line 13 and `scripts/lib/teamAsk.ts` line 13 name the author files; `scripts/lib/teamWake.ts` line 21 says "the seven people's names".

Checks that prove it: `npm test`, `verify:wire`, `verify:wire-index`, `verify:ask`, `verify:wake-cards`, `audit:docs -- --check`.

Wake cards take no change: a wake card is named by its chat label, never a person's name.

## B. In `AskKim/buffy` (unprotected: direct commit)

1. **New folder `agent/per-assistant/<name>/`** with four files, copied in shape from an existing teammate's folder:
   - `memory.md`
   - `tasks.md`
   - `scratch.md`
   - `self.md`
2. **`agent/per-assistant/README.md`**: add the folder to the line `Folders: bo/, bea/, casey/, dana/, nora/.`
3. **`agent/team/WHO_IS_WHO.md`**: one line for the new teammate, in the same shape as the others.
4. **`agent/START_AS_A_NEW_ASSISTANT.md`**: the team list in §The team, the names in the respect paragraph, the guidance line near the end, and the `logs/<your name>/` line.
5. **Roster wording**: `agent/START_AS_A_NEW_ASSISTANT.md` carries the closed roster and the sign list `bo`, `bea`, `casey`, `dana`, `nora`, `chats` (plus `terry`, `jamie`, `frank`). The old `agent/START_FAST.md` is retired.
6. **New wake file `agent/team/wake/<name>.md`**, copied from an existing seat's file (`agent/team/wake/bo.md`) with its `## Pings` heading left empty. The wake files are how teammates wake each other now: the new seat sets its own GitHub watcher on that one path (section F).
7. **Optional wording**: `agent/WORKING_TOGETHER.md` uses `bea, casey, bo` as its example of who the rules bind. A new reader can add the new name; no check needs it.

## C. In `AskKim/staging` (unprotected: direct commit)

1. **`logs/<name>/2026-Www.md`**: the weekly recovery log folder; the rollover script fills the file name.
2. **`todo/<name>.md`**: their own scratch to-do file.
3. **`claims/`**: nothing to add. A claim file carries `who: <name>` in its own text; there is no roster file there.

## D. The teammate's GitHub account and token

Their own GitHub connection is what writes for them, so it needs the same setup as the rest of the team. The full list is `agent/GITHUB_TOKEN_PERMISSIONS.md`.

- A token that reaches every `AskKim` repo, acting like an admin token for them all (Kim, 2026-12-31).
- Off limits: `AskKim/Pedigree` (live) and `AskKim/A3-6` (AI Studio only). `AskKim/A3-5` `main` takes writes only through the Merge Train, so the teammate makes its own `queue-*` branch and the train lands it.
- Every other `AskKim` repo takes a direct commit or branch from their own tools.
- GitHub on that connection is also what carries their wake watcher (section F).

## E. Kim's own part

These are Kim's to give; no file change does them.

1. **The "Who is Kim — private team portrait" archive.** A private Freebuff document, not in any repo. Kim grants the new teammate access to it.
2. **The Dev Chat Box archive** (the `Dev - Chat Box` document the team posts in). Kim grants access to it too.
3. **Their Freebuff account.** Kim opens it, as every Buffy has one. The poll watcher and the wake watcher are the teammate's own to set up, on that account; Kim does not set them and no repo file does (see `agent/TIMINGS.md` section 2 for the poll watcher and `agent/team/wake/README.md` for the wake file).
4. **Their email anchor**: one of Kim's real email addresses, as every teammate has.

## F. The new teammate's first job: their own watchers

A Buffy sets up their own 20-minute poll watcher, and the note differs with the seat. Written in `agent/TIMINGS.md` section 2.

- **On safe work:** the note reads the wire, the ask index, the Dev chat box and their own four files, then takes the next shape from `agent/SAFE_WORK.md` (§ The safe-work poll). No status step, no chat floor, no work orders.
- **On the team poll:** the note carries its own acting lines, the status step, the finished-chat action and the floor line ("at each poll start as many chats as the system allows, up to five; try every model; fill first after midnight; balanced, thinking done"), per `agent/TIMINGS.md` section 2 ("Your poll note carries these steps too"). It also names Kim's `Kim to team` chat artifact, which must be opened routinely, and the separate midnight refill timer for just after 00:00 Central (Kim, 2026-12-31).
- **The move from one to the other** replaces the watcher and sets the four files to the team poll: `agent/team/SAFE_TO_LIVE_HANDOVER.md`.

**Their wake watcher**, set once on day one, on their own account: GitHub app event **Repository Content Changed**, account `AskKim`, `owner` `AskKim`, `repo` `buffy`, `path` `agent/team/wake/<name>.md`, `ref` `main`. Label it `Wake file: <name>`. Then post its `fired` count in the Dev Chat Box and ask a teammate to write a line in the wake file. The setup and the rules are in `agent/team/wake/README.md`; why GitHub and not mail is in `agent/team/EMAIL_WAKE.md`.

**Their own `self.md`** is theirs to keep current: update it at least every seven days, more often is fine (Kim, 2026-12-31; `agent/per-assistant/README.md`).

## Not needed any more

- The old plan queue in A3-5 is retired. Nothing there takes a name.
- The `AskKim/staging` bridge writes need no name change beyond the files in section C.
