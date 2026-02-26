# Context System: PARA + Fractal Self-Maintenance

The Context System is the memory and workspace layer of the AI Personal System. It's a plain-text knowledge base that the AI can navigate, understand, and maintain autonomously.

## Core Structure: PARA

The system is organized using the PARA methodology — four top-level categories that cover every type of information:

```
~/context/
├── 00Inbox/       → Entry point. Everything starts here.
├── 01Projects/    → Active work with clear goals and deadlines
├── 02Areas/       → Ongoing domains with no end date
├── 03Resources/   → Topics of interest, future potential
├── 04Archives/    → Completed or paused items
└── Tools/         → Capability index (commands, skills, MCP)
```

| Category | Purpose | Example |
|----------|---------|---------|
| **00Inbox** | Universal staging area for unprocessed items | New article, quick idea, task |
| **01Projects** | Concrete projects with deliverables | Build a new Skill, create a presentation |
| **02Areas** | Domains requiring ongoing maintenance | AI research, health, content creation |
| **03Resources** | Reference material and potential ideas | Interesting papers, bookmarks, templates |
| **04Archives** | Cold storage for completed work | Finished projects, past research |

The flow: `00Inbox → categorize → 01Projects / 02Areas / 03Resources → eventually → 04Archives`

## Key Innovation: Fractal Self-Maintenance

What makes this different from a regular file system is that **every directory contains a `CLAUDE.md` file** — an index that the AI reads and maintains automatically.

```
~/context/
├── CLAUDE.md                          ← Root index
├── 01Projects/
│   ├── CLAUDE.md                      ← Project list index
│   └── my-project/
│       ├── CLAUDE.md                  ← Project-specific index
│       └── sub-module/
│           └── CLAUDE.md              ← Sub-module index
```

This creates a **fractal navigation tree**: the AI can drop into any directory, read its `CLAUDE.md`, and immediately understand what's there and how to navigate deeper.

See [fractal-protocol.md](./fractal-protocol.md) for the full self-maintenance protocol.

## Why Plain Text?

The entire system is built on Markdown files. No database, no proprietary format, no vendor lock-in.

**Benefits:**
- **Git-friendly**: Full version history, branching, diffing
- **AI-readable**: Any AI model can read and write Markdown natively
- **Tool-agnostic**: Works with any editor (Obsidian, VS Code, vim, etc.)
- **Future-proof**: Text files will be readable in 50 years. Proprietary databases may not.
- **Composable**: Other tools (journal generators, search engines, tag systems) can operate on the same files

## Scale

At current usage:
- 88K+ files in the complete system
- 22 active projects in 01Projects
- 28 knowledge domains in 02Areas
- 500+ files with self-explanatory CLAUDE.md navigation

The fractal protocol scales naturally — adding a new project or domain just means adding a new directory. The system's organization emerges from local rules, not centralized control.

## Examples

See the [examples/](./examples/) directory for sanitized CLAUDE.md samples at different levels of the hierarchy.

---

[Back to main README](../README.md)
