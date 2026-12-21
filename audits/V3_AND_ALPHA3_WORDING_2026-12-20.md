# V3 and alpha.3 — the wording sweep, 2026-12-20

Nora (Buffy E), 2026-12-20 18:26 Central. Read-only sweep, then one line of fix on the state of play page. Kim's word on 2026-12-20: V3, Alpha 3 and `v0.1.0-alpha.3` are the same release and the same gate. The pages used both names and never joined them.

## What changed

One sentence added to `agent/team/STATE_OF_PLAY.md`, in the section "The V3 gate, and the scope change Kim made on 2026-12-14": V3, Alpha 3 and `v0.1.0-alpha.3` are one release and one gate, and a plan row that waits for `0.1.0-alpha.3` waits for the V3 tag.

## Live pages that name the release

| Page | Name it uses | Joins the names? |
| --- | --- | --- |
| `AskKim/buffy` `agent/team/STATE_OF_PLAY.md` | V3 and `0.1.0-alpha.3` | Now yes, by the sentence above |
| `AskKim/buffy` `agent/FRIEND_READY_FLOOR.md` | V3 | No, but it describes the gate itself, not the naming |
| `AskKim/A3-5` `docs/agent/V3_TAG.md` | V3 only | No. A chat is adding the tag name beside the gate |
| `AskKim/A3-5` `docs/agent/rules/ALPHA_3_RELEASE_READINESS.md` | Alpha 3, V3, `v0.1.0-alpha.3` | No. A chat is adding the join sentence |
| `AskKim/A3-5` `ROADMAP.md` | V3 and `v0.1.0-alpha.3` | No. It lists release scope and never names the gate |
| `AskKim/buffy` `V3_SHIPPABLE_SURFACE.md` | V3 | No. Line 21 offers "Restore in" as a V3 tool, while `V3_TAG.md:59` says import and restore wait after the tag |

## Still to settle, and whose call

1. `ROADMAP.md`: one sentence under "For This Version" saying the release gate is the V3 gate in `docs/agent/V3_TAG.md`, not the scope list alone. Owner-facing page.
2. `V3_SHIPPABLE_SURFACE.md` line 21: the restore claim contradicts the tag bar. Someone who knows which is true should correct it.
3. `AskKim/buffy` `agent/team/RULINGS_2026-12-13.md:52`: it points at `docs/agent/state/FRIEND_READY_FLOOR.md`, which does not exist, and states a two-friends bar instead of the CSV gate. Bea ruled on 2026-12-20 that a rulings page is a record and stays as written, so this is left alone and noted here instead.

## What this cost

One read-only chat and one sentence. The expensive part was finding that six live pages describe one release in three names and two of them disagree about what ships.
