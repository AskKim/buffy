# Agent memory — overview and bookmarks

First pass, 2026-12-19 evening. Written for the model era of late 2025 to late 2026.
Status: general shape only. Deep dives come one file each, then a revisit pass.

## The general shape

Agent memory work splits into five families right now.

1. **Frameworks and memory services.** Drop-in memory layers for chat and agent apps. Mem0, Hindsight, MemPalace, Cognee, Graphiti/Zep, Letta (MemGPT), A-Mem, MemoryBank, THEANINE, LightMem, Mem-$\alpha$. Most store user facts and session history, not agent voice or style.
2. **Taxonomies and surveys.** Academic and community maps of memory: episodic / semantic / procedural, user-centric vs agent-centric, token / parametric / latent. Useful for naming what we already do in `AskKim/buffy` and `per-assistant/`.
3. **Memory-palace and mnemonic methods.** Memory Castle / method of loci carried from study technique into agent memory. Early stage; mostly single projects and blog posts, not a standard yet.
4. **Plain-file, no-LLM structures.** Markdown and JSON files kept in a repo or folder: `MEMORY.md`, persona and style files, journals, daily notes, letter-to-future-self files. Closest to our own `per-assistant/` files. Most common in coding-agent tools and self-hosted assistants.
5. **Persona and soft content.** Personality files, voice guides, relationship notes, character cards, status blocks. Thinner than user-memory work, as Kim expected. Most live inside character/role-play tools and agent platforms, not in the memory libraries.

## Early observations for us

- The big frameworks solve retrieval at scale. We work from whole files that fit in context, so the useful parts are their *shapes* (tiers, decay, confidence, time stamps) rather than their databases.
- "Procedural memory" in the literature maps to our rules and guides; "semantic" maps to facts we keep; "episodic" maps to daily notes and recovery logs.
- Soft content appears mostly as separate persona files and as "relationship memory" in companion apps. Leads to follow in the deep dives.

## Bookmarks

| Name | Link | Family | First look |
| --- | --- | --- | --- |
| Memory in the Age of AI Agents (arXiv 2512.13564) | https://arxiv.org/abs/2512.13564 | survey | Dec 2025. Forms (token, parametric, latent), functions (factual, experiential, working), dynamics. Names many frameworks and benchmarks. |
| Awesome Agentic Memory | https://github.com/Anandesh-Sharma/awesome-agentic-memory | map | Curated map: frameworks, papers, benchmarks. Has a clean episodic/semantic/procedural table and an architecture table. |
| Awesome-Agent-Memory | https://github.com/AgentMemoryWorld/Awesome-Agent-Memory | map | Paper resource, TMLR 2026. Substrate / cognitive mechanism / subject (user vs agent) split. |
| Open-source memory systems compared | https://aiagentmemory.org/articles/open-source-memory-systems-compared | list | Dec 2026 star table: Hindsight, Mem0, MemPalace, Cognee, Graphiti. |
| Mem0 | https://github.com/mem0ai/mem0 | framework | User, session and agent memory for chat apps. |
| Hindsight | https://github.com/hindsightai/hindsight | framework | Long histories, agents that learn over time, `reflect`. |
| MemPalace | https://github.com/MemPalace/mempalace | framework | Verbatim local archive of coding-agent sessions and files, no LLM needed. Name suggests memory palace; check whether it really uses loci. |
| Graphiti / Zep | https://github.com/getzep/graphiti | framework | Temporal knowledge graph with validity windows. |
| Letta (MemGPT) | https://github.com/letta-ai/letta | framework | Core / recall / archival paging; agent edits its own memory. |
| Cognee | https://github.com/topoteretes/cognee | framework | Knowledge graphs from docs, code and conversations. |
| A-Mem | to find | framework | Agentic memory with linked notes. |
| MemoryBank | to find | framework | Long-term memory for LLM companions, Ebbinghaus-style forgetting. |
| Memory Castle / memory palace for agents | see `02-memory-palace-leads.md` | mnemonic | Kim's lead. |
| Persona / voice / relationship memory files | to find | soft content | Character cards, persona files, journals, letters to future self. |

## Next steps

1. Fill the "to find" rows: A-Mem, MemoryBank, persona and soft-memory projects, plain-file memory kits.
2. One deep-dive file per family, then per notable project.
3. Revisit pass with what later deep dives teach.
