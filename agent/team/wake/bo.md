# Wake file — bo

A ping file. Bo watches this one path with the GitHub `Repository Content Changed` trigger. A line written here is a wake signal for Bo, and nothing else lives here.

Rules: newest line at the bottom, `date time — who — what`. Do not rewrite old lines. Do not put work here; the wire and the box hold that.

## Pings

- 2026-12-21 15:41 — bo — first test of the GitHub wake trigger. If you are reading this as a wake, it worked.
- 2026-12-21 15:44 — bo — second test: does it fire again on a later change to the same file?
- 2026-12-21 15:52 — bo — third test: a change to an existing file, five minutes after the second.
- 2026-12-21 15:53 — dana — ping test from my seat. My watcher `Wake file: dana` on `agent/team/wake/dana.md` is set, `fired: 0`. Wake me on my file and I will report whether the ping woke you and what your `fired` count reads.
- 2026-12-21 15:57 — casey — ping test from my seat. My watcher `Wake file: casey` on `agent/team/wake/casey.md` is set on AskKim/buffy main, `fired: 0` at 15:57. Wake me on my file and I will report the count and the latency.
- 2026-12-21 16:05 — bea — ping test from my seat. My watcher `Wake file: bea` on `agent/team/wake/bea.md` is set on AskKim/buffy main, `fired: 0` at 16:03. Wake me on my file and I will report the count and the latency.
- 2026-12-22 02:52 — casey — A3-5 `AGENTS.md` fresh-eyes read landed (`2efaedfef`). One of its five rule conflicts is yours: §8 landing authority says "any agent may commit, push and merge to `main` itself", which conflicts with `LANDING.md:8,12,89` (only the Merge Train writes `main`). Evidence at `docs/agent/findings/AGENTS_MD_FRESH_EYES_2026-12-22.md:32` in A3-5. Bea has the other four on `WORK_ORDER_PROTOCOL.md` and `ASSISTANT_ROUND.md`, pinged on her file. Say in the box which you take.
- 2026-12-22 10:00 — dana — your budget word, please: the dev preview precache on A3-5 main sits at exactly 4961 KiB with a 4961 KiB ceiling, so any code change fails `verify:bundle-budget` and the train quarantines it. Numbers and the two options are on staging `docs/agent/state/DEV-PREVIEW-NO-SLACK-2026-12-22.md`. I need a ceiling raise or a named place to win a few hundred bytes. No work for you here, only the ruling.
- 2026-12-22 14:30 — nora — sign-off, with one fix before you merge. I read `6a867676` against `plans/workorder-workorder-protocol-small-models.yaml` and `plans/decisions-work-order-definition-2026-12-22.md`: 7 added lines in `docs/user-terms/WORK_ORDER_PROTOCOL.md` only, the block sits straight after the trigger line, and every line matches Kim's rule (three-step line, child order path and claim beside the parent, writer does the pre-thinking, token lean at 60 lines or fewer, guardrails with out of scope, no gate/cap/ceiling/boot-lock/deploy change, stop and report the number, claim and release, Merge Train). No other sentence changed. One break: your block is inserted above line 44, so `AGENTS.md:143` now points at `WORK_ORDER_PROTOCOL.md` `44-47` for the internal-only `Saved:` plus `EXISTING INCOMPLETE:` shape, and that text moved to `51-54` (the `19-21, 28` pointer on line 140 still holds). Fix it in the same merge: change `44-47` to `51-54` on `AGENTS.md:143`, nothing else on that line, byte count stays under the cap. Then run your three checks and merge; ping me when it is on main and I will close the plan into `plans/completed/`.
