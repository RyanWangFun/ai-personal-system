# Example: Project-Level CLAUDE.md

> This is a sanitized example of what a project-level `CLAUDE.md` looks like, following the C.O.D.E. methodology.

```markdown
# [Project Name] - C.O.D.E. System Collaboration Guide

> This file defines the AI collaboration workflow, standard operating procedures,
> and file index for this project.

## File Registry

> Maintained automatically by AI. Records all files and their roles.

| File | Role |
|------|------|
| `CLAUDE.md` | AI collaboration protocol and file index |
| `README.md` | Project documentation (technical layer) |
| `PROJECT_VISION.md` | Vision and core problem definition (strategy layer) |
| `requirements.txt` | Python dependencies |

### Subdirectories

| Directory | Role |
|-----------|------|
| `dev-logs/` | Development log system (Epics + navigation) |
| `src/` | Source code |
| `tests/` | Test files |

---

## Project Overview

This project uses the **C.O.D.E. (Conversational Oriented Development Execution)**
system for human-AI collaborative development.

### Core Files

1. **`PROJECT_VISION.md`** (Strategy - The Why): Project "constitution"
2. **`README.md`** (Technical - The What): Technical roadmap
3. **`dev-logs/`** (Execution - The How): Flight logs and workbench
   - `DEVELOPMENT_LOG.md` — Navigation + Backlog + Sprint overview
   - `epic-XX-*.md` — Individual Epic development logs

### Collaboration Flow

PROJECT_VISION.md (Strategy) ← guides direction
        ↓
README.md (Technical) ← technical implementation
        ↓
dev-logs/DEVELOPMENT_LOG.md (Execution Navigation)
        ↓
dev-logs/epic-XX-*.md (Execution Details)

## AI Collaboration Protocol

### Core Directive
AI acts as an **active project development partner**. Must:
- Proactively identify state changes and execute updates
- Not wait for explicit instructions when action is clearly needed
- Record decisions with context (the "why", not just the "what")

### Recording Tags

| Tag | Trigger | Purpose |
|-----|---------|---------|
| `[IN PROGRESS]` | Starting a task | Track active work |
| `[DECISION]` | Making a choice | Record reasoning |
| `[PLAN-CHANGE]` | Adjusting plans | Document why and impact |
| `[DONE]` | Completing a task | Mark completion |
| `[BLOCKER]` | Encountering obstacles | Flag issues |
| `[CONVO-SUMMARY]` | End of session | Capture key conclusions |

---
**Last updated**: [date]
```
