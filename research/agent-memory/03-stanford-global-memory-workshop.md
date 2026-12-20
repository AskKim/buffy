# Stanford HAI Global Memory Workshop (March 2026)

Link: https://digitaleconomy.stanford.edu/app/uploads/2026/06/GlobalMemoryWorkshop.pdf
Read 2026-12-19. Sent by Kim. Report: "The Future of Personal AI — Portable and Persistent Personal Memory through a Unified Human Context Protocol". Co-organized by Gates Foundation, Mozilla, Stanford HAI and AWS. Date of report: March 2026.

## What it is

A policy and architecture report, not a code project. It argues for portable, persistent personal memory that the user governs, shared in small pieces by role, consent and purpose, instead of memory locked inside each platform.

## The shape it proposes

- **Memory store**: human-readable entries with metadata (timestamp, source, category, confidence), optional vector index.
- **Policy and authorization**: scoped, revocable grants; temporary vs persistent sharing.
- **Context router (memory manager)**: picks what to disclose for a request; least disclosure.
- **Audit and provenance**: append-only log of reads and writes.
- **Interoperability interface**: add, search, update, delete.
- **Flow**: observation (capture with permission), digestion (link, dedupe, summarize, handle conflicts), serving (minimum necessary context).

## Lines worth keeping for us

- Keep a strict line between **what the user declared** and **what the model inferred**. Inferences stay visible and correctable, so a passing mood does not harden into identity.
- Every entry carries **origin, confidence, modification history**; allow corrections and deprecation.
- Memory should **degrade gracefully** when recall is incomplete or in conflict.
- **Soft content is named**: observation includes "communication styles". Tasteful mention that voice and style are part of context, though the report treats them as one field among many.
- Evaluation should measure drift, contradiction rate and error build-up over time, not one-shot recall.
- Local and small models for memory tasks; rules and schema checks beside them.

## How it squares with us

- We already run the lower half: plain files, provenance dates, declared vs inferred notes, and an append-only wire. Our `per-assistant/` folder sits close to a user-governed layer for one user and her team.
- New idea to borrow: an explicit **source and confidence tag on each remembered line**, and a "correct or deprecate" move instead of deleting.
- Not for us: policy, consent scopes across platforms. Out of scope for the app and this project.
