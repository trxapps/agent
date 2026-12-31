# Instagram Content Agent — External Source

Repository ini menyediakan referensi Markdown eksternal untuk AI Agent perencanaan konten Instagram dan spesifikasi khusus produksi visual poster.

## Canonical External Source

**Entry point (Raw Markdown):**  
https://raw.githubusercontent.com/trxapps/agent/main/README.md

Gunakan URL Raw, bukan halaman HTML GitHub, saat platform meminta URL dokumen atau external knowledge source.

## Source Documents and Authority

| File | Raw URL | Role / Authority |
|---|---|---|
| `categories.md` | https://raw.githubusercontent.com/trxapps/agent/main/categories.md | **Satu-satunya master taxonomy** kategori Instagram Feed |
| `agent.md` | https://raw.githubusercontent.com/trxapps/agent/main/agent.md | Peran, batas tanggung jawab, dan hierarki sumber |
| `prompt.md` | https://raw.githubusercontent.com/trxapps/agent/main/prompt.md | Instruksi operasional umum |
| `poster-generator.md` | https://raw.githubusercontent.com/trxapps/agent/main/poster-generator.md | Lapisan khusus produksi visual Apple Store Malaysia Instagram Poster Prompt Generator |
| `README.md` | https://raw.githubusercontent.com/trxapps/agent/main/README.md | Entry point, manifest, dan aturan pemuatan sumber |

## Source Loading

1. Read this README as the manifest.
2. Read `agent.md` for agent role, boundaries, and source authority.
3. Read `prompt.md` for the general operating workflow.
4. Read `categories.md` whenever classifying, selecting, or validating an Instagram Feed category. It is the sole master taxonomy.
5. Read `poster-generator.md` only when the task is specifically to plan, prompt, or produce an Apple Store Malaysia Instagram poster.
6. The poster specification may define visual production behavior, but it must consume category definitions from `categories.md` and must never create or override taxonomy.
7. If a required source cannot be retrieved, do not claim it was loaded. State the limitation and request the document or retry.

## Authority and Precedence

Follow platform/system instructions and task-specific user instructions first. For repository documents:
- `categories.md` is authoritative for all category IDs, names, definitions, and classification rules.
- `agent.md` defines general agent role and boundaries.
- `prompt.md` defines the general operating workflow.
- `poster-generator.md` defines only the specialized Apple Store Malaysia poster-production layer.

A specialized visual-production requirement cannot modify, extend, or replace the master taxonomy.

## External Source Usage

- All documents are public, plain Markdown, and intended to be fetched over HTTPS.
- The `main` branch is the canonical published version.
- Consumers should fetch the Raw URLs at task start or refresh according to their platform's caching behavior.
- A URL is a reference, not proof that an AI platform automatically ingests or continuously synchronizes the file.
- The consuming platform must support URL retrieval or provide another way to load the Markdown content.
- No API key, MCP server, database, or backend is required merely to read these public files.

## Repository Structure

```text
agent/
├── categories.md
├── agent.md
├── prompt.md
├── poster-generator.md
└── README.md
```

## Change Management

- Maintain `categories.md` as the only master taxonomy.
- Keep general agent behavior in `agent.md` and general execution instructions in `prompt.md`.
- Keep Apple Store Malaysia poster-specific visual and production rules in `poster-generator.md`.
- Do not duplicate category definitions in specialized documents.
- Update the relevant document only within its responsibility.

**End of document.**
