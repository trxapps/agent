# Changelog

All notable changes to the agent architecture and module contracts are recorded here.

## 1.2.0 — 2026-12-31

### Added
- instructions/EXTERNAL_SOURCE.md defining the ChatGPT external-source consumption contract.
- Host-confirmed retrieval requirements, module-resolution rules, retrieval-failure behavior, source trust boundaries, and revision-integrity guidance.

### Changed
- Updated AGENT.md to make the external-source loading protocol explicit and route source-integrity tasks to the new contract.
- Updated manifest.json to register the external-source contract as a required module and expose source-retrieval guardrails.
- Updated README.md with accurate ChatGPT usage instructions and the v1.2.0 repository structure.

### Clarified
- A GitHub Raw URL exposes file contents when fetched; it does not automatically install instructions into ChatGPT or guarantee retrieval of referenced modules.
- The consuming host must supply source content in context or confirm successful retrieval through an enabled capability.
- ChatGPT's native runtime performs reasoning and on-demand execution; this repository does not provide a separate runtime, backend, MCP server, API key, or scheduler.
- Files should be loaded from one branch/revision per execution where host capabilities permit.

### Preserved
- Existing category taxonomy and its single-source-of-truth rule.
- Existing autonomous on-demand, research, analysis, problem-solving, reporting, and Apple Store Malaysia poster workflows.
- No new backend, scheduler, API integration, or multi-agent runtime.

## 1.1.0 — 2026-12-31

### Added
- Autonomous on-demand execution contract for Instagram content discovery and production.
- instructions/AUTONOMY.md for independent editorial and creative decisions.
- knowledge/EVENT_SOURCES.md as a curated starting point for event and opportunity research.
- workflows/AUTONOMOUS_EXECUTION.md for discovery, evaluation, strategy, creative direction, production, validation, and delivery.
- Manifest fields for execution modes, structured workflow outputs, autonomy capabilities, and external-action guardrails.

### Changed
- Updated AGENT.md with autonomous routing, execution modes, approval boundaries, and runtime limitations.
- Updated manifest.json to register autonomous modules and distinguish on-demand autonomy from scheduled runtime execution.

### Preserved
- Existing category taxonomy and its single-source-of-truth rule.
- Existing research, analysis, problem-solving, reporting, and Apple Store Malaysia poster workflows.
- GitHub as the canonical repository source.

### Runtime limitations
- On-demand autonomous behavior is instruction-supported when invoked by a compatible host.
- Scheduled/background execution, event monitoring, and dynamic synchronization are not activated by Markdown alone; they require an external runtime and scheduler.

## 1.0.0 — 2026-12-31

### Added
- Modular repository structure for core identity, instructions, knowledge, workflows, and version history.
- AGENT.md as the canonical main instruction entry point.
- manifest.json as the module registry, loading protocol, authority map, and expansion contract.
- Core identity, persona, objectives, and principles.
- System, behavior, rules, and response-format instruction modules.
- General knowledge, FAQ, glossary, and canonical category taxonomy.
- Research, analysis, problem-solving, reporting, and specialized poster-generation workflows.
- Raw URL usage and synchronization limitations.
- Specialist-agent contract for future multi-agent orchestration.

### Preserved
- Existing 14-category taxonomy in knowledge/CATEGORIES.md.
- Apple Store Malaysia / Apple The Exchange TRX poster-production requirements in workflows/POSTER_GENERATION.md.

### Notes
- Public GitHub Raw access is supported by repository hosting.
- Dynamic API synchronization and multi-agent execution require a compatible host/runtime and are not implemented merely by Markdown files.
