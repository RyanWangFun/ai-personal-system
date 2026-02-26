# System Overview: Four-Layer Architecture

The AI Personal System is built on four distinct layers, each with a clear responsibility. Together, they form a complete operating environment for human-AI collaboration.

```
┌─────────────────────────────────────────────────────────────┐
│  Layer 1: PromptOS (Brain)                                   │
│  How the AI thinks, collaborates, and makes decisions        │
│  Master Prompt · Execution Protocol · Collaboration Model    │
├─────────────────────────────────────────────────────────────┤
│  Layer 2: Context System (Memory & Workspace)                │
│  The living knowledge base — a digital extension of self     │
│  PARA Structure · Fractal Self-Maintenance · 500+ files      │
├─────────────────────────────────────────────────────────────┤
│  Layer 3: C.O.D.E. Methodology (Development Process)        │
│  How human and AI build things together                      │
│  Vision → Tech → Execution docs · AI-active recording        │
├─────────────────────────────────────────────────────────────┤
│  Layer 4: Tools Ecosystem (Capabilities)                     │
│  77 composable tools following Unix philosophy               │
│  Native Tools · MCP Servers · Commands · Skills              │
└─────────────────────────────────────────────────────────────┘
```

## Layer 1: PromptOS — The Brain

PromptOS is a master prompt that defines how AI behaves as a cognitive partner. It's not a static instruction set — it has gone through 5+ major iterations driven by daily real-world use.

**What it defines:**
- Core identity and collaboration principles
- Thinking models (First Principles, Feynman Technique)
- Execution protocol (Intent → Solution Construction → Confirm → Execute)
- Communication style and tone

**Why it matters:** Without PromptOS, AI interaction is ad-hoc. With it, every conversation inherits a shared vocabulary, consistent reasoning approach, and deep understanding of the user's preferences.

See [promptos/](../promptos/) for details and a generalized template.

## Layer 2: Context System — The Memory

The Context System is a plain-text knowledge base organized using the PARA methodology (Projects, Areas, Resources, Archives). What makes it unique is the **Fractal Self-Maintenance Protocol** — every directory contains a `CLAUDE.md` index file that the AI automatically maintains.

**Structure:**
```
~/context/
├── 00Inbox/       → Universal entry point, staging area
├── 01Projects/    → Active projects with clear goals
├── 02Areas/       → Long-term domains (no end date)
├── 03Resources/   → Topics of interest, potential incubation
├── 04Archives/    → Completed or paused items
└── Tools/         → Capability index
```

**Key innovation:** The system is **self-maintaining**. When files are added, moved, or removed, the fractal protocol automatically updates the relevant index files up the tree. Zero manual bookkeeping.

See [context-system/](../context-system/) for the full protocol and examples.

## Layer 3: C.O.D.E. — The Methodology

C.O.D.E. (Conversational Oriented Development Execution) defines how human and AI work together on projects. It's a three-layer document architecture:

```
PROJECT_VISION.md (The Why — Strategy)
        ↓
README.md (The What — Technical Map)
        ↓
dev-logs/ (The How — Execution)
    ├── DEVELOPMENT_LOG.md (Navigation + Backlog)
    └── epic-XX-*.md (Detailed task plans + progress)
```

**Key principle:** The AI is an active partner, not a passive tool. It proactively identifies completion states, archives finished work, records decisions with context, and flags when plans need adjustment.

See [code-methodology/](../code-methodology/) for the methodology details and reusable templates.

## Layer 4: Tools Ecosystem — The Capabilities

77 tools organized by type, all following Unix philosophy (single responsibility, composable):

| Type | Count | Examples |
|------|-------|---------|
| Native Tools | 18 | Read, Write, Edit, Bash, Glob, Grep, Task |
| MCP Servers | 28 | Fetch, Figma, Chrome DevTools |
| Commands | 11 | /project-init, /sync-context, /dev-logs_update |
| Skills | 20 | writing-copilot, cognitive-map, podcast-to-article |

**Design principle:** Each tool does one thing well. Complex workflows emerge from composing simple tools — like Unix pipes.

See [tools-ecosystem/](../tools-ecosystem/) for the complete ecosystem overview.

## How the Layers Interact

```
User Intent
    │
    ▼
PromptOS (Brain) ─── interprets intent, selects strategy
    │
    ├── reads Context (Memory) ─── retrieves relevant knowledge
    │
    ├── applies C.O.D.E. (Methodology) ─── structures the work
    │
    └── dispatches Tools (Capabilities) ─── executes actions
    │
    ▼
Result: Knowledge updated, project progressed, tools orchestrated
```

The layers are not waterfall — they're **concurrent and recursive**. During a single conversation, the AI might read context, update project logs, dispatch multiple tools, and update the knowledge base, all seamlessly.

---

[Back to main README](../README.md)
