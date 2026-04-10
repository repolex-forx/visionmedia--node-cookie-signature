# Repolex Knowledge Graph of visionmedia/node-cookie-signature

RDF knowledge graph data for [visionmedia/node-cookie-signature](https://github.com/visionmedia/node-cookie-signature), parsed by [repolex](https://repolex.ai).

> **Note**: This data is experimental and subject to change without notice.

## How to use this data

The easiest way to get started is to install the [lexq](https://github.com/repolex-ai/lexq) query tool using [uv](https://docs.astral.sh/uv/getting-started/installation/).

If you have uv installed, just copy/paste this into your terminal:

```bash
uv tool install git+https://github.com/repolex-ai/lexq
```

This installs lexq onto your system, in your user context. Verify the install:

```bash
lexq --help
```

**lexq is designed to be used primarily by LLMs in a terminal.** Start up your favorite LLM and ask it to use the lexq tool. It's that easy!

To load this repo's data:

```bash
lexq download visionmedia/node-cookie-signature
```

This will automatically download essential data files from the last parsed commit. Consult `lexq --moreinfo` for other options, including downloading multiple commits, blobs, etc.

## Data structure

All data is stored as gzip-compressed [N-Quads](https://www.w3.org/TR/n-quads/) (`.nq.gz`), a standard RDF format that can be loaded into any triplestore or graph database.

```
.
├── aggregate
│   ├── ast
│   │   └── 0167b2d857780f6b3d8919bb7702ab1a1af05ae7
│   │       └── chunk-001.nq.gz
│   ├── lsp
│   │   └── 0167b2d857780f6b3d8919bb7702ab1a1af05ae7.nq.gz
│   └── repolex
│       └── 0167b2d857780f6b3d8919bb7702ab1a1af05ae7
│           └── chunk-001.nq.gz
├── blob
│   ├── 16d8dcd18f32b54f3f9257446df4802b0e33eb4e.nq.gz
│   ├── 33e55aebca88beb24927f8404c0ca9c84d4a6e06.nq.gz
│   ├── 369af15f8511f0d6037937f1610bbc71b39f4e60.nq.gz
│   ├── 3c3629e647f5ddf82548912e337bea9826b434af.nq.gz
│   ├── 3fbbddb6c11e38c4faf143ddb2ad4c8db7b869f9.nq.gz
│   ├── 6a3a79d88adc453a2804b861911b46c52cfa1585.nq.gz
│   ├── 869ab3517ac91c341cc86f8fab7866343d574beb.nq.gz
│   └── f1250e584c94b80208b61cf7cae29db8e486a5c7.nq.gz
├── branch
│   └── branch.nq.gz
├── commit
│   └── commit.nq.gz
├── dep
│   └── 0167b2d857780f6b3d8919bb7702ab1a1af05ae7.nq.gz
├── filetree
│   └── 0167b2d857780f6b3d8919bb7702ab1a1af05ae7.nq.gz
├── issue
│   └── issue.nq.gz
├── pr
│   └── pr.nq.gz
└── tag
    └── tag.nq.gz

15 directories, 18 files
```

| Directory | What it contains |
|-----------|-----------------|
| `blob/` | Per-file AST graphs, content-addressed by git blob SHA. Each file in the source repo gets its own graph. |
| `aggregate/ast/` | Combined AST graph per parsed commit. Merges all blob graphs for a snapshot of the entire codebase at that point. |
| `aggregate/lsp/` | Language Server Protocol enrichment: resolved symbols, definitions, references, and type information. |
| `aggregate/dataflow/` | Interprocedural data flow edges between functions and modules. |
| `aggregate/repolex/` | Combined graph (AST + LSP + dataflow) per commit. |
| `commit/` | Git commit metadata (author, date, message, parent links). |
| `branch/` | Branch metadata. |
| `tag/` | Tag metadata. |
| `filetree/` | File tree snapshots per commit (which files existed and their blob SHAs). |

## Source repository

[visionmedia/node-cookie-signature](https://github.com/visionmedia/node-cookie-signature)

---
*Parsed on 2026-04-10 by [repolex](https://repolex.ai)*
