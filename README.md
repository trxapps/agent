# Instagram Content Agent — External Source

Repository ini menyediakan referensi Markdown eksternal untuk AI Agent yang merencanakan dan membuat konten Instagram Feed.

## Canonical External Source

**Entry point (Raw Markdown):**  
https://raw.githubusercontent.com/trxapps/agent/main/README.md

Gunakan URL Raw, bukan halaman HTML GitHub, saat platform meminta URL dokumen atau external knowledge source.

## Source Documents

| File | Raw URL | Authority |
|---|---|---|
| `agent.md` | https://raw.githubusercontent.com/trxapps/agent/main/agent.md | Peran, batas tanggung jawab, dan prinsip agent |
| `prompt.md` | https://raw.githubusercontent.com/trxapps/agent/main/prompt.md | Instruksi operasional dan alur kerja |
| `categories.md` | https://raw.githubusercontent.com/trxapps/agent/main/categories.md | Satu-satunya taxonomy resmi kategori Instagram Feed |
| `README.md` | https://raw.githubusercontent.com/trxapps/agent/main/README.md | Entry point, manifest, dan aturan pemuatan sumber |

## Loading and Precedence

1. Read this README as the manifest.
2. Read `agent.md` to understand the agent's role and boundaries.
3. Read `prompt.md` before executing content-planning or content-generation tasks.
4. Read `categories.md` whenever classifying, selecting, or validating an Instagram Feed category.
5. If instructions conflict, follow this precedence: platform/system instructions → task-specific user instructions → `agent.md` → `prompt.md` → `categories.md` for category definitions.
6. Never infer that a document was loaded if its URL could not be retrieved. State the limitation and request the content or retry.

## External Source Usage

- All documents are public, plain Markdown, and intended to be fetched over HTTPS.
- The `main` branch is the canonical published version.
- Consumers should fetch the Raw URLs at task start or refresh according to their platform's caching behavior.
- A URL is a reference, not proof that an AI platform automatically ingests or continuously synchronizes the file.
- The consuming platform must support URL retrieval or provide another way to load the Markdown content.
- No API key, MCP server, database, or backend is required to read these public files.

## Repository Structure

```text
agent/
├── categories.md
├── agent.md
├── prompt.md
└── README.md
```

## Change Management

Update the relevant Markdown source in GitHub. Keep the taxonomy in `categories.md` canonical and update its version when the official category list or classification contract changes. Keep agent behavior in `agent.md` and execution instructions in `prompt.md`; do not duplicate category definitions across files.

**End of document.**
