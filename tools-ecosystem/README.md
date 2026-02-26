# Tools Ecosystem: 77 Composable Capabilities

The Tools layer provides all the concrete capabilities that the AI can dispatch. Following Unix philosophy, each tool does one thing well, and complex workflows emerge from composition.

## Overview

| Type | Count | Description |
|------|-------|-------------|
| **Native Tools** | 18 | Built-in Claude Code capabilities |
| **MCP Servers** | 28 | External integrations via Model Context Protocol |
| **Commands** | 11 | Custom slash commands for common workflows |
| **Skills** | 20 | Specialized capability modules with domain knowledge |
| **Total** | **77** | |

## Native Tools (18)

Core capabilities built into the Claude Code platform:

| Tool | Purpose |
|------|---------|
| Read | Read files from the filesystem |
| Write | Create new files |
| Edit | Modify existing files with precision |
| Bash | Execute shell commands |
| Glob | Find files by pattern |
| Grep | Search file contents |
| Task | Launch specialized sub-agents |
| WebFetch | Retrieve and analyze web content |
| WebSearch | Search the web for current information |
| AskUser | Interactive clarification during execution |
| ... | And more |

## MCP Servers (28)

External tool integrations via the Model Context Protocol:

| Category | Tools | Use Case |
|----------|-------|----------|
| **Web** | Fetch | URL content retrieval and processing |
| **Design** | Figma MCP | Read Figma designs, download assets |
| **Browser** | Chrome DevTools | Page interaction, screenshots, performance |
| **System** | Various | Platform-specific integrations |

## Commands (11)

Custom slash commands for frequently used workflows:

| Command | Purpose |
|---------|---------|
| `/project-init` | Initialize a new C.O.D.E. project with full structure |
| `/sync-context` | Scan and maintain Context directory health |
| `/dev-logs_update` | Update development logs for current project |
| `/journal` | Generate daily journal from system changes |
| `/clarify` | Rephrase ambiguous instructions precisely |
| `/plan` | Generate execution plan without executing |
| `/resource-init` | Initialize a new Resource entry |
| `/area-init` | Initialize a new Area entry |
| ... | And more |

## Skills (20)

Specialized capability modules, each with its own SKILL.md definition, reference documents, and sometimes scripts. Skills are the most powerful tool type — they encode domain-specific knowledge and multi-step workflows.

See [skills-overview.md](./skills-overview.md) for the complete catalog.

### Skill Categories

```
Skills (20)
├── Content Creation (4)
│   ├── writing-copilot      — Full writing assistant
│   ├── youtube-to-article   — Video → article conversion
│   ├── article-translator   — EN article → CN translation
│   └── podcast-to-article   — Podcast → article conversion
│
├── Translation (1)
│   └── cn-to-en-translator  — CN → EN translation
│
├── Productivity (4)
│   ├── ryan-daily-journal   — Auto-generate daily journal
│   ├── gtdskill             — GTD engine (Context ↔ Reminders)
│   ├── sync-context         — Context health monitoring
│   └── fridge               — Household inventory management
│
├── Apple Integration (2)
│   ├── reminders            — macOS Reminders CRUD
│   └── apple-notes          — macOS Notes CRUD
│
├── Document Processing (2)
│   ├── pdf2markdown         — PDF → Markdown conversion
│   └── ea-pptx              — Presentation creation/editing
│
├── Knowledge (1)
│   └── cognitive-map        — Problem-driven learning analysis
│
└── Wellness (3)
    ├── optimism-coach       — Seligman's learned optimism
    ├── act-coach            — Acceptance & Commitment Therapy
    └── green-style-guide    — Design guidelines
```

## Design Principles

### Single Responsibility

Each tool does exactly one thing:
- `pdf2markdown` converts PDFs. It doesn't organize them.
- `reminders` manages Reminders.app. It doesn't decide *what* to remind you about.
- `cognitive-map` analyzes knowledge. It doesn't store or retrieve files.

### Composability

Complex workflows are built by combining tools:

```
Example: "Process this research paper into my knowledge base"

pdf2markdown (convert) → cognitive-map (analyze) → sync-context (index)
```

```
Example: "What should I work on today?"

gtdskill (check commitments) → reminders (list due tasks) → journal (review yesterday)
```

### Text as Universal Interface

Every tool consumes and produces text (usually Markdown). This means any tool can feed into any other tool — no format translation needed.

---

[Back to main README](../README.md)
