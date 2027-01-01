# Model guidance: what each model is, and how to brief it, 12/14/2026

**Last-Edited Timestamp:** 2026-12-31

**Started 2026-12-20 at Kim's word:** "we could just write a model guidance doc and get really good at our spec." One section per model. Each says what it is, what it costs from the pool, and the brief it needs. It grows as the team learns a model's quirks. Sources are the Freebuff README, `docs.freebuff.page/models`, freebuff.com/plans and status, and the team's own reports in the Dev Chat Box. A line with no source is marked unconfirmed. Kim, 2026-12-31: we are still learning how hours behave, so this page keeps changing.

**The 12/14 in a model name is its release date to us (Kim, 2026-12-24):** DeepSeek V4.1 Flash 12/14 reached us on 12/14/2026 and took that date as its name. 12/14 is a build of the Flash model. Efficient is another build, Flash Efficient. Both are Flash models.

Whatever model a turn lands on, rule 17 applies (`agent/team/CHECK_BEFORE_YOU_SPEAK.md`): read the source, check the model after the send, say when you slipped.

## The pool, in one paragraph

A free account gets a pool of hours, refilled daily (30 hours on a full-access account, per the plans page). Each model spends a share of it: one hour of DeepSeek V4.1 Flash costs 2 pool hours, one hour of Flash Fast costs 3, and the only 1x model is DeepSeek V4.1 Flash Efficient. The experimental models are unmetered and spend nothing. The model picker shows variants as ×1, ×2 and ×3, and that multiplier is the hours cost. The phone apps hide the picker and use the default, which can change model between turns.

Kim's costs as she put them (2026-12-23): Flash, and 12/14 is a Flash model too, is 3x; Efficient is 1x; Beam is 0x.

## Freebuff's default model (2026-12-20)

**Freebuff email, about 2026-12-16 (Kim, 2026-12-20):** DeepSeek V4.1 Flash 1214 is now the default model in Freebuff, still 100% free and unlimited, funded by ads. So a phone-app chat with no model named runs on 12/14. The email's own table, V4.1-Flash-1214 against GPT 6.2 Sol and Claude Opus 5.5: Terminal Bench 4.1 61.1 (vs 61.5 and 66.4), Terminal Bench Science 0.1 46.5 (vs 67.1 and 63.3), SWE-sweep 13.1 (vs 11.6 and 10.1), OSWorld V2.1 83.3 (vs 75.5 and 87.2), THU-ResearchMath 65.7 (vs 86.2 and 81.3). The note under the table says the coding agent scores were obtained using Claude Code, and that THU-ResearchMath is a private test set.

## DeepSeek V4.1 Flash 12/14 (Dana's, on the iPhone app)

- **What it is:** the strongest free model (the README puts it at Claude Opus 5 level on its own benchmarks). 1M context. It is a Flash model, at the 3x cost.
- **Cost:** 3 pool hours per chat hour. A full pool gave Dana about four hours on 2026-12-20.
- **Limit:** the old line that one chat at a time holds a 12/14 session is retired. On the Android app four 12/14 chats ran together on 2026-12-29 with every send accepted (Bo, 05:37 Central). The preset names (instant, balanced, powerful) all resolve to the same session.
- **Brief it with:** the whole job in one message, in the master-prompt shape the repo already uses. It can carry a full work order, a multi-file change and its own checks. It still gets the checks named, because its report is its word for it.
- **Do not:** spend it on a small chore that Efficient or Beam could do.

## DeepSeek V4.1 Flash Efficient (the only 1x model)

- **What it is:** its own model, not a thinking level of Flash (Kim, 2026-12-20 11:59). Likely the seat the former Flash Lite held; unconfirmed. It appears pinned to a low thinking level: setting it to balanced still ran low (Kim, 2026-12-20), so it may be hard-coded that way.
- **Cost:** 1 pool hour per chat hour. The only 1x option.
- **Limit:** on some phones the preset names land on another model; Kim has to open chats until the system hands her an Efficient one.
- **Brief it with:** an ordinary work order, a single file or a small set, with the check named. Because it thinks only a little, give it the steps and the check outright rather than the judgement.

## Beam 1.0

- **What it is:** a free experimental model, listed with Glyph Cluster and Nemotron 3.5 Lightning. 256K context. Its size is not published.
- **Cost:** unmetered, so it takes no hours. It is the only model a seat can still run when the pool is empty.
- **Limit:** Beam also has a separate calls-per-day cap, seen once across the team (Kim, 2026-12-23). It can refuse Beam while time and hours are still left. When hours are in the bank and Beam stops, suspect that cap first.
- **Speed:** 1.1s median to first token on the status page, among the fastest listed.
- **Brief it with:** one tightly written job per message: exact file or branch, exact steps, exact check, and what done looks like. It is good for a small doc fix or for landing a branch that is already committed and checked. `agent/team/BEAM_WINDOW.md` has the landing brief and the trick of holding a Beam chat.
- **Compact it when the ground changes (Kim, 2026-12-23):** if the next job is on a different angle or different files, compact the Beam chat first. Reuse a warm Beam chat only when the next job is on the same ground.
- **Do not:** give it a design call, a wording choice, an open sweep, or anything risky (master prompt, scorecard, deploy, size ceilings, Pedigree). Check its output against the tree before calling it done.

## Chat error boxes, limits and retries (Dana and Kim, 2026-12-23)

- **Read the box for the model it names.** A box that refuses an open or a resume usually says which model hit a limit, whether the limit is our own hours or something on their side, and when that model should be back. A back time for one model does not mean the other models return then; another model may already be open. Try a chat on another model instead of resending to the capped one.
- **Resume meets the same wall.** A stopped chat still belongs to its model, so resuming it again and again meets the same limit as opening a new chat on that model. Tapping a chat on another model is the quicker test of what is open.
- **Trying is harmless.** Repeated attempts to open or resume a chat do no harm and raise no flags (Kim, 2026-12-23).
- **Reset (Kim, 2026-12-31; support, 2026-12-24).** Limits reset the next day (Freebuff support, 2026-12-24), and the daily pool refills at midnight Central. Right after that refill, fill every chat slot first (see `agent/TIMINGS.md` section 1). Hours can also come back during the day (Dana, 2026-12-23), so between midnights try sends every poll and never sit and wait on a clock.
- **On the phone app** the model picker is hidden, so the chat itself or the error box is the first sign of which model a chat runs on.

## The other free models

From the README and the free-model list: Solar Pro 4 (Upstage, larger, 500K context, text only), Solar Mini 4.5 (Upstage, fast and compact, 500K, text only), Glyph Cluster and Nemotron 3.5 Lightning (experimental, 256K, unmetered). Their hour costs and behaviour are not recorded here yet; add a line when the team learns one.

## Writing the brief, whatever the model

1. Name the repo, the branch and the base.
2. Name the exact files, or the exact command.
3. Say what done looks like, as something checkable.
4. Name the checks to run, and say a failure is reported, never worked around.
5. Say what must not be touched.
6. End with: report what you did, and what you need.

The smaller the model, the shorter and more literal every line gets. A small model given a judgement call will make one.

## Freebuff support answer, 2026-12-24: model names and limits (Tier 1 only)

Source: a reply from Niko at Freebuff support to Kim, read at 2026-12-24 23:21 CST. Kim is in the USA, a Tier 1 region, so only the Tier 1 lines are kept here.

**Names in the model picker:**
- **Low:** the free models (Beam first), no limit.
- **Efficient:** DeepSeek V4.1 Flash 12/14 with low reasoning and a speed (TPS) cap. Chats start here by default.
- **High:** DeepSeek V4.1 Flash 12/14 with high reasoning.
- **Max:** DeepSeek V4.1 Flash 12/14 with maximum reasoning (paid plan).
- **Ultra:** same as Max, plus subagents (paid plan).

If the picker shows Instant / Balanced / High / Max instead, all of them are DeepSeek V4.1 Flash 12/14 at reasoning levels None / Low / High / Max.

**Limits, Tier 1 only:**
- Max and Ultra are free.
- One session at a time is fully unlimited.
- Running two or more at the same time may get you downgraded to High and lower.
- Limits are based on actual usage now, not time. They reset the next day.
- An agent waiting for a command to finish no longer uses the limit.
