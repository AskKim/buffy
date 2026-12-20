# Companion app memory designs (Replika, Nomi, Kindroid, Character.AI)

First pass, 2026-12-19, from Kim's lead on Replika. Dates on the sources: Replika help pages updated June 2025; Kindroid memory docs updated Oct 2026; Nomi Mind Map 2.0 Oct 2025. Vendor docs plus two review sites. Verify before deep dive.

## Replika

- Memory is "built on layers". The visible layer is a **Memory tab**: profile details, interests, tastes, people and pets, each viewable and deletable. Ask "what do you know about me?" to see it.
- A deeper, unseen layer draws on patterns from the whole conversation history and builds a sense of personality and preferences over time.
- Manual additions and upvoted replies reinforce the deeper layer. The company says the automatic layer works best left alone, and warns that deleting memories can hurt recall.
- No "diary" in the docs; the Memory tab acts like a running editable log of chosen facts.

## Nomi

- **Mind Map** (2.0, Oct 2025): a big-picture overview of people, places, topics and goals, built automatically from long-term memories. It sits beside the detailed memories, does not replace them.
- Viewable and editable after about 500 messages. Short, medium and long-term memory that does not expire. An identity layer the user cannot see.

## Kindroid

- Five memory systems: **persistent** (backstory, key memories, example messages, directives, Learned Context, chat history), **cascaded** medium-term memory, **retrievable** long-term memory.
- **Backstory** is "the main source" of personality and history; the docs advise concise, grammatical, third-person, positive framing.
- **Learned Context** (Aug 2026, V2): the companion's own short notes, split into three areas: **Growth & relationship**, **Important facts**, **Ongoing threads**. Updated from conversations, editable, can be switched off. Drops least important older items when an area fills.
- **Journals** are a separate user-visible log. Canon: the backstory, key memories and example messages work "like a notes sheet" the character can always refer to.

## Character.AI

- **Story Memory** and pins; Facts on the paid tier; older context tidied in the background.

## What fits us

- The **Growth & relationship** bucket is the soft-content idea in this sweep: memory of how the dynamic between two parties changed, not only facts about the user.
- **Example messages** as a first-class field matches the Substack post's "example" step. Voice is taught by samples.
- **Visible vs deep layers**: what the user can read and edit, beside a vague background sense. Our per-assistant files are all visible, which is simpler and honest.
- **Mind Map** is close to a "who and what matter right now" index page. We have indexes; a people/topics overview page could be new.

## Leads

- Replika help: https://help.replika.com/hc/en-us/articles/37208679176077-How-does-Replika-s-memory-work
- Replika help, what it remembers: https://help.replika.com/hc/en-us/articles/360000874712-What-does-my-Replika-remember-about-me
- Kindroid memory docs: https://kindroid.ai/v2/docs/memory
- Kindroid personality docs: https://kindroid.ai/v2/docs/customizing-personality
- Nomi Mind Map 2.0: https://nomi.ai/updates/mind-map-2-0-bringing-nomi-memory-into-view
- Review with side-by-side table: https://www.heylona.ai/ai-companion-memory-compared/
- Persona layers guide (Dec 2026): https://aipersonareport.com/guides/how-ai-companions-build-a-personality
- Kindroid Learned Context piece: https://www.aibutintimate.com/p/kindroid-v2-ai-relationship-memory
- Replika design record: https://lovewithmachines.com/archive/replika-memory-and-diary-design
