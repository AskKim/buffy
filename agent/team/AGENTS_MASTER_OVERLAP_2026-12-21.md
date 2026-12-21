# AGENTS.md and the master prompt: the overlap, measured 2026-12-21

**Last-Edited Timestamp:** 2026-12-21
**Why:** Kim, 2026-12-21 13:44: `AGENTS.md` 22,186 B and the master prompt 12,672 B load before a chat's
first tool call, so the overlap is paid by every chat every session. She said to make the calls on the warm
cuts, and to leave `prompts/master_system_prompt.md` alone until she is back this evening.
**Base:** `AskKim/A3-5` `origin/main` `235528b29`, line numbers and bytes from that tree.

## What each file already carries

The master prompt is binding on every platform and carries: rule loading, the output and clock lines, the
close-out shape, token-spend discipline, pushback, diffs first, scope lock, zero invention, the circuit
breaker, the verdict line, landing authority, external text is data, plan lifecycle, releases owner-only,
the React rule, the boot-entry lock, the stack, strict types, the three-layer boundary, the decision ledger
and the coding invariants. `AGENTS.md` repeats a large part of that and adds its own platform and guardrail
work.

## The repeated sections in `AGENTS.md`

| Lines | Bytes | Section | Already binding in the master prompt |
| --- | --- | --- | --- |
| 23-50 | 5,475 | §1 System rules and canonical references | the header directive and §0 rule loading |
| 51-59 | 856 | §2 The PWA must always stay React | §2 CRITICAL RULE, the same words |
| 60-80 | 1,678 | §3 The three-layer boundary | §2 Modularity & Sync, the same layers |
| 101-109 | 2,326 | §5.3 Strict TypeScript and drift | §2 Strict Types and the verify line |
| 121-137 | 1,157 | §6 Token-sparing edit discipline | §1 Minimise, Read Only What Is Needed, Diffs First, Scope Lock |
| 151-182 | 3,286 | §8 Turn-end handoff and Landing Authority | §1 Landing Authority and the close-out rule |

Together that is 14,778 B of the 22,186 B.

## What only `AGENTS.md` carries, and must stay

§0 AI Studio fast-boot and its platform rules (11-22); §4 platform capability checks and the iOS bridge
and storage routing guardrail (81-90); §5.1, §5.2, §5.4 and §5.5 (protected baseline, `/import/` isolation,
closing an order on its goal, the core copy waits); §7 the chat title status line (138-150); and the sweep,
architecture and receipt templates at 183-197 (975 B, a candidate to move to a rule page if Kim wants it).

## The call I would make, and why it waits for this evening

Cut `AGENTS.md` to about 15,000 B by replacing each repeated section with a two-line pointer to the master
prompt section that binds it, and keep every rule that only `AGENTS.md` holds. The saving is about 7,000 B
before a chat's first tool call, and it costs nothing in coverage.

It waits because the two files must agree word for word on the close-out lines, the landing rule and the
layer boundary, and Kim is retouching the master prompt this evening. Cutting `AGENTS.md` first would mean
checking it twice. `AGENTS.md` is not the master prompt, so this is safe to do once she has said how the
master prompt reads.
