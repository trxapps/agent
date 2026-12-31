# External Markdown Agent

**Main instructions (Raw Markdown):**  
https://raw.githubusercontent.com/trxapps/agent/main/AGENT.md

**Manifest:**  
https://raw.githubusercontent.com/trxapps/agent/main/manifest.json

This public repository provides a modular instruction and knowledge system for an Instagram Content & Poster Strategy Agent.

## Getting Started
1. Load `AGENT.md` as the main instruction entry point.
2. Load `manifest.json` and follow its required and conditional module list.
3. Fetch the relevant Markdown modules from the same `main` branch.
4. For Instagram Feed classification, always load `knowledge/CATEGORIES.md`; it is the only master taxonomy.
5. For Apple Store Malaysia / Apple The Exchange TRX poster tasks, also load `workflows/POSTER_GENERATION.md`.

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
│   └── RESPONSE_FORMAT.md
├── knowledge/
│   ├── KNOWLEDGE.md
│   ├── FAQ.md
│   ├── GLOSSARY.md
│   └── CATEGORIES.md
├── workflows/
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

Raw URLs expose committed file contents when fetched. They do not guarantee automatic synchronization in a consuming AI platform. Dynamic synchronization requires a supported API/fetch integration, refresh policy, and error handling. Multi-agent orchestration likewise requires a host/runtime that implements delegation.

## Authority
- `knowledge/CATEGORIES.md` is the sole master Instagram Feed taxonomy.
- No other module may redefine, duplicate, extend, or override its categories.
- Poster-specific visual rules belong only in `workflows/POSTER_GENERATION.md`.

## Version
See `versions/CHANGELOG.md`.
