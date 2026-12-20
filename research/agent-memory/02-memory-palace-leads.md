# Memory palace leads (method of loci)

First pass, 2026-12-19. Kim's lead: Memory Castle / method of loci carried into agent memory.
The field is new (most repos created Feb to Oct 2026) and split between real spatial methods and vector search with palace names.

| Name | Link | Created / date | What it is | Note |
| --- | --- | --- | --- | --- |
| MemPalace | https://github.com/MemPalace/mempalace | April 2026 | Local archive of coding-agent sessions and files. Palace, wings (projects), rooms (topics), drawers (about 800-char chunks). ChromaDB and PyYAML, no LLM needed. | Name is the metaphor: semantic search over a hierarchy, not loci walks. Two takes say it is strong for project recall; one says emotional tagging hit 72% and decision extraction only 14%. Good example of tiers: curated, state summaries, raw sessions. |
| Six months in the memory palace (Old Forge) | https://oldforge.tech/blog/six-months-in-the-memory-palace | Oct 2026 | Real user report. Forked MemPalace onto Postgres so every Claude client shares one palace. 143,000 drawers, three tiers. | Best field report on what living with a palace is like. |
| codesstar/loci | https://github.com/codesstar/loci | Mar 2026 | "Memory Palace for AI": local brain folder of Markdown, JSON and attachments. Memory, tasks, schedule, people, knowledge. Shared by several agents through their instruction entry points. Dashboard. | Very close to our `AskKim/buffy` file layout. Claims identity plus memory, not just facts. |
| BioAILogic/codex-memory-starter | https://github.com/BioAILogic/codex-memory-starter | Feb 2026 | File-based palace for coding agents: working set, spine (commitments), slow state, append-only events. | Small, readable. The "spine of commitments" idea is worth a look. |
| cmoraes10/loci | https://github.com/cmoraes10/loci | Oct 2026 | Typed long-term memory: facts about a person, typed and ranked, extracted from talk, consolidated daily. Name from loci. | User-fact memory, not spatial. |
| OpenLoci | https://openloci.org/ | April 2026 | Filesystem-native palace: rooms are directories, artifacts are markdown files. Every session leaves a trace. | Closest thing to a real loci file structure. |
| AGI-is-going-to-arrive/Memory-Palace | https://github.com/AGI-is-going-to-arrive/Memory-Palace | Feb 2026 | Long-term memory store over MCP for Claude Code, Codex, Gemini CLI. | Searchable store with a palace name. |
| frankxai/mind-palace-agent-skills | https://github.com/frankxai/mind-palace-agent-skills | June 2026 | Agent skills for a real mind palace: design loci, encode vivid images, walk the route, spaced review. | True method of loci as skills. Also has a "Blessing Protocol" for growing a palace from the week's work. |
| MemChinesePalace | https://github.com/Chandler-Sun/MemChinesePalace | Apr 2026 | Classical Chinese as compressed memory, palace hierarchy. Author says not serious. | Skip for deep dive; note only. |
| Friday Agent test of MemPalace | https://fridayagent.substack.com/p/mempalace-we-gave-an-ai-agent-20000 | Apr 2026 | Measured retrieval over 20,000 items. | Useful negative result: project knowledge good, conversation mining weak. |

## Early take for us

- Two meanings share the name. One is a **spatial walk**: fixed route, vivid places, spaced review (mind-palace skills, OpenLoci). The other is a **named hierarchy of stores**: wing, room, drawer (MemPalace, loci repos).
- We already live in the named-hierarchy camp with plain files. What might be new: a fixed route or reading order, and spaced revisit.
- Open question for the deep dives: does a walk help a text-only agent, or is it a study aid for humans that the agent only maintains?
