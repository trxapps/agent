# Changelog

All notable changes to the agent architecture and module contracts are recorded here.

## 1.0.0 — 2026-12-31

### Added
- Modular repository structure for core identity, instructions, knowledge, workflows, and version history.
- `AGENT.md` as the canonical main instruction entry point.
- `manifest.json` as the module registry, loading protocol, authority map, and expansion contract.
- Core identity, persona, objectives, and principles.
- System, behavior, rules, and response-format instruction modules.
- General knowledge, FAQ, glossary, and the canonical category taxonomy.
- Research, analysis, problem-solving, reporting, and specialized poster-generation workflows.
- Explicit Raw URL usage and synchronization limitations.
- A specialist-agent contract for future multi-agent orchestration.

### Preserved
- The existing 14-category taxonomy content, moved without category changes to `knowledge/CATEGORIES.md`.
- Apple Store Malaysia / Apple The Exchange TRX poster-production requirements, reorganized into `workflows/POSTER_GENERATION.md`.

### Notes
- Public GitHub Raw access is supported by repository hosting.
- Dynamic API synchronization and multi-agent execution are architecture contracts; they require a compatible host/runtime and are not implemented merely by these Markdown files.
