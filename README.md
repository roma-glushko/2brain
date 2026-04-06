# 2brain

My personal knowledge base maintained by LLM agents. Knowledge is compiled once into an interconnected Markdown wiki and continuously updated, rather than re-derived each time.

## Structure

```
raw/                    # Raw materials (immutable archive)
├── articles/
├── papers/
├── books/
├── notes/
└── assets/
wiki/                   # LLM-maintained wiki (Obsidian-compatible)
├── index.md            # Table of contents
├── log.md              # Operation log
├── overview.md         # Knowledge base overview
├── sources/            # Ingested material summaries
├── entities/           # People, organizations, products
├── concepts/           # Theories, methods, terminology
├── topics/             # Analyses, comparisons
└── solutions/          # Problem-solving experiences
```

## Usage

The wiki is managed via the [llm-wiki skill](.agents/skills/llm-wiki/SKILL.md). Operations:

| Command | Description |
|---------|-------------|
| `init` | Initialize the knowledge base |
| `ingest` | Process new materials into the wiki |
| `compound` | Document a problem-solving experience |
| `query` | Answer questions from wiki content |
| `lint` | Health check for contradictions, orphans, gaps |

Put materials in `raw/`, then ask the agent to ingest them. The `wiki/` directory can be opened directly with [Obsidian](https://obsidian.md/) for graph view, search, and navigation.

## References

- https://github.com/dimple-smile/agent-skills/blob/main/skills/llm-wiki-en/SKILL.md
- https://github.com/arturseo-geo/llm-knowledge-base/tree/main
- https://antigravity.codes/blog/karpathy-llm-wiki-idea-file
- https://github.com/Ar9av/obsidian-wiki
- https://www.kirillmaltsev.net/blog/personal-knowledge-base
- https://github.com/louiswang524/llm-knowledge-base