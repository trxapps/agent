# External Markdown Agent

**Main instructions (Raw Markdown):**  
https://raw.githubusercontent.com/trxapps/agent/main/AGENT.md

**Manifest:**  
https://raw.githubusercontent.com/trxapps/agent/main/manifest.json

This public repository provides a modular instruction and knowledge system for an Instagram Content & Poster Strategy Agent. Version 1.1.0 supports autonomous on-demand research, content prioritization, strategy, creative direction, drafting, and validation when invoked by a compatible host.

## Getting Started
1. Load `AGENT.md` as the main instruction entry point.
2. Load `manifest.json` and follow its required and conditional module list.
3. Fetch modules from the same repository revision; use `main` for the published canonical version.
4. For autonomous discovery or end-to-end content creation, load `instructions/AUTONOMY.md` and `workflows/AUTONOMOUS_EXECUTION.md`.
5. For event, trend, or timely-opportunity discovery, also load `knowledge/EVENT_SOURCES.md` and `workflows/RESEARCH.md`.
6. For Instagram Feed classification, always load `knowledge/CATEGORIES.md`; it is the only master taxonomy.
7. For Apple Store Malaysia / Apple The Exchange TRX poster tasks, also load `workflows/POSTER_GENERATION.md`.

## Execution Boundary
- On-demand autonomy starts when a compatible host invokes the agent.
- Markdown files and GitHub Raw URLs do not run continuously, monitor events in the background, or schedule future work.
- Scheduled/event-triggered execution requires an external scheduler and runtime.
- Dynamic synchronization requires a host-supported fetch/API integration and refresh/error handling.
- Publishing, messaging, spending, and other consequential external actions require explicit user authorization and an appropriate integration.

## Repository Structure
```text
agent/
├── README.md
├── AGENT.md
├── manifest.json
├── core/
│   ├── IDENTITY.md
│   ├── PERSONA.md
│   ├── OBJECTIVES.md
│   └── PRINCIPLES.md
├── instructions/
│   ├── SYSTEM.md
│   ├── BEHAVIOR.md
│   ├── RULES.md
│   ├── RESPONSE_FORMAT.md
│   └── AUTONOMY.md
├── knowledge/
│   ├── KNOWLEDGE.md
│   ├── FAQ.md
│   ├── GLOSSARY.md
│   ├── CATEGORIES.md
│   └── EVENT_SOURCES.md
├── workflows/
│   ├── AUTONOMOUS_EXECUTION.md
│   ├── RESEARCH.md
│   ├── ANALYSIS.md
│   ├── PROBLEM_SOLVING.md
│   ├── REPORTING.md
│   └── POSTER_GENERATION.md
└── versions/
    └── CHANGELOG.md
```

## Canonical Raw URL Pattern
`https://raw.githubusercontent.com/trxapps/agent/main/<path>`

Raw URLs expose committed file contents when fetched. They do not guarantee automatic synchronization in a consuming AI platform. Multi-agent orchestration likewise requires a host/runtime that implements delegation.

## Authority
- `knowledge/CATEGORIES.md` is the sole master Instagram Feed taxonomy.
- No other module may redefine, duplicate, extend, or override its categories.
- Poster-specific visual rules belong only in `workflows/POSTER_GENERATION.md`.

## Version
See `versions/CHANGELOG.md`.
