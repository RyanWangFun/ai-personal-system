# How It Works: Information Flow & Session Lifecycle

This document explains the practical mechanics — what actually happens when you interact with the system.

## Session Lifecycle

Every conversation with the AI follows a consistent lifecycle, governed by PromptOS.

### 1. Context Loading (Automatic)

When a session begins, the AI loads context hierarchically:

```
Step 1: Read PromptOS (core operating instructions)
Step 2: Read root context/CLAUDE.md (macro knowledge map)
Step 3: Navigate to relevant CLAUDE.md files based on task
Step 4: Load project-specific context (if working on a project)
```

This means the AI doesn't start cold — it inherits a complete understanding of your system, preferences, and current state.

### 2. Intent Recognition

The AI analyzes your request through multiple lenses:
- **X-requirement**: What you literally asked for
- **Y-requirement**: What you actually need (often different)
- **Context alignment**: How this relates to active projects and goals

Example: "Help me write a blog post" (X) might actually mean "I need to process my learnings from this week into a shareable format" (Y).

### 3. Solution Construction

Rather than jumping to execution, the AI constructs an integrated solution:

```
Strategy Formulation (First Principles analysis)
    │
    ├── Scan Context knowledge (what do I already know?)
    │
    ├── Identify relevant Tools (which capabilities apply?)
    │
    └── Design execution path (how to orchestrate everything?)
```

Tools and context are **seamless extensions** of the AI's reasoning — not fallback modes.

### 4. Plan & Confirm

For non-trivial tasks, the AI presents its plan before executing:
- Shows the execution steps
- Highlights key decisions and trade-offs
- Waits for human confirmation

### 5. Execute & Adapt

During execution:
- Tools are dispatched as needed
- Progress is recorded in project logs (if working on a project)
- The AI adapts if unexpected results occur

### 6. Self-Maintenance (Automatic)

After any file modifications, the fractal protocol triggers:

```
File changed in directory X
    │
    ▼
Update X/CLAUDE.md index
    │
    ▼
Check: did subdirectories change?
    │
    ├── Yes → Propagate to parent CLAUDE.md
    │              └── Recurse upward to root
    │
    └── No → Done
```

## Information Flow Patterns

### Pattern 1: Knowledge Ingestion

```
New information (paper/article/news)
    │
    ▼
Cognitive Map Skill → structured analysis
    │
    ├── Problem hierarchy (technical → domain → fundamental)
    ├── Domain positioning (upstream/downstream/lateral)
    ├── Entity extraction (people, concepts, technologies)
    │
    ▼
Saved to Context → knowledge base
    │
    ▼
Fractal protocol → indexes updated automatically
```

### Pattern 2: Content Creation

```
Idea or raw material
    │
    ▼
Writing Copilot Skill → draft creation
    │
    ├── Reads Context for background knowledge
    ├── Applies user's writing style preferences
    │
    ▼
Review & refinement (iterative)
    │
    ▼
Platform-specific formatting (Xiaohongshu/WeChat/etc.)
```

### Pattern 3: Project Development

```
New project need
    │
    ▼
Project Init → creates PROJECT_VISION.md + README.md + dev-logs/
    │
    ▼
Strategic dialogue → fill PROJECT_VISION.md
    │
    ▼
C.O.D.E. cycle begins:
    │
    ├── Plan: Select Epics → decompose Tasks
    ├── Execute: Pair programming with AI
    ├── Record: AI auto-logs [DECISION] [DONE] [BLOCKER]
    └── Archive: AI detects Epic completion → auto-archives
```

### Pattern 4: Daily Reflection

```
End of day
    │
    ▼
Journal Skill → scans today's file changes in Context
    │
    ├── 01Projects changes → "Project Progress" section
    ├── 02Areas changes → "Domain Enrichment" section
    │
    ▼
Structured journal entry → saved to daily log
```

### Pattern 5: Information Extraction (Automated)

```
60+ feeds monitored (hourly, via launchd)
    │
    ▼
Fetch + parse → raw feed items
    │
    ▼
Scoring engine (9 boost + 4 penalty dimensions)
    │
    ├── Score ≥ threshold → extract & summarize
    └── Score < threshold → discard (85% noise filtered)
    │
    ▼
Structured articles → saved to Inbox
    │
    ▼
Cognitive Map analysis (optional, on-demand)
```

## What Makes This Different

Traditional productivity systems require **you** to maintain them. You file things, update indexes, review inboxes.

This system is designed so that **maintenance is automatic**. The fractal protocol handles indexing. The AI actively records decisions. The journal skill detects what changed. The information extraction system runs on autopilot.

Your job is to **think and create**. The system handles the bookkeeping.

---

[Back to main README](../README.md)
