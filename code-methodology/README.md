# C.O.D.E. — Conversational Oriented Development Execution

C.O.D.E. is a development methodology designed specifically for human-AI collaborative projects. It defines how projects are structured, how progress is tracked, and how the AI participates as an active development partner — not just a code generator.

## The Problem It Solves

When working with AI on multi-session projects, three things break down:

1. **Context loss**: Each conversation starts fresh — the AI doesn't remember yesterday's decisions
2. **Passive AI**: Without explicit structure, the AI waits for instructions instead of proactively contributing
3. **Invisible progress**: There's no record of what was decided, why, and what changed

C.O.D.E. solves all three with a document-driven approach.

## Three-Layer Document Architecture

Every C.O.D.E. project has three layers of documentation, each answering a different question:

```
PROJECT_VISION.md  ← The Why (Strategy Layer)
        ↓ guides
README.md          ← The What (Technical Layer)
        ↓ implements
dev-logs/          ← The How (Execution Layer)
    ├── DEVELOPMENT_LOG.md  ← Navigation hub
    └── epic-XX-*.md        ← Detailed task logs
```

### Layer 1: PROJECT_VISION.md — The Why

The project's "constitution". Answers:
- What core problem are we solving? (Y-requirement, not X-requirement)
- Who is the target user?
- What does success look like?
- What are the non-negotiable principles?

**AI reads this**: To align every decision with the project's fundamental purpose.

### Layer 2: README.md — The What

The project's technical roadmap. Answers:
- What is this project?
- What's the architecture?
- How do you use it?
- What technologies are involved?

**AI updates this**: After completing implementation work, to keep the technical map current.

### Layer 3: dev-logs/ — The How

The project's flight recorder. Two types of files:

**DEVELOPMENT_LOG.md** (Navigation Hub):
- Backlog: All planned Epics
- Active Epics: Currently in progress
- Completed: Archived with summary

**epic-XX-*.md** (Per-Epic Details):
- Task breakdown with checkboxes
- Progress log with dated entries and tags
- Decision records with reasoning

## Workflow Phases

### Phase 1: Project Startup (One-Time)

```
1. Create PROJECT_VISION.md → clarify the Why
2. Strategic dialogue with AI → decide approach
3. Create README.md → map the What
4. Create DEVELOPMENT_LOG.md → establish Backlog
```

### Phase 2: Iteration Planning (Per Sprint)

```
5. Select 1-3 Epics from Backlog
6. Create epic-XX-*.md for each
7. Decompose into Tasks (with AI assistance)
8. Update DEVELOPMENT_LOG.md navigation
```

### Phase 3: Daily Development Loop

```
9.  Select a Task from current Epic
10. Pair-program with AI
11. AI records progress → epic-XX-*.md
12. AI updates task status → [x]
13. AI updates README.md if needed
14. Repeat from step 9
```

### Auto-Archive

When all Tasks in an Epic are complete:
- AI recognizes the completion
- Moves Epic from "Active" to "Completed" in DEVELOPMENT_LOG.md
- Epic file is preserved as permanent history

## AI Recording System

The AI uses a structured tag system to categorize log entries:

### Real-Time Tags (Triggered During Work)

| Tag | When | Example |
|-----|------|---------|
| `[IN PROGRESS]` | Starting a task | "Beginning frontend component refactor" |
| `[DECISION]` | Making a choice | "Chose FastAPI over Flask because..." |
| `[PLAN-CHANGE]` | Adjusting plans | "Task 3 superseded by new approach" |
| `[INFO]` | Important discovery | "Found existing library that handles X" |
| `[BLOCKER]` | Hitting an obstacle | "API rate limit prevents batch processing" |

### Periodic Tags (At Key Moments)

| Tag | When | Example |
|-----|------|---------|
| `[DONE]` | Task completed | "Recommendation engine fully working" |
| `[CONVO-SUMMARY]` | End of session | "Key decisions: chose WebSocket over polling" |
| `[META]` | Process reflection | "Sprint velocity suggests 2 Epics per week" |

### Recording Principles

1. **Extract the "gold"**: Record the final action and decision, trace the root reason
2. **Align with Y-requirement**: Every logged decision must connect back to the real need
3. **Capture the "why"**: The reasoning behind a decision is more valuable than the decision itself
4. **Append-only**: History is sacred — never modify past entries
5. **Embrace change**: Use ~~strikethrough~~ and versioning (v2/v3) for superseded plans

## Templates

See the [templates/](./templates/) directory for ready-to-use templates:
- `PROJECT_VISION_TEMPLATE.md` — Strategy layer template
- `EPIC_TEMPLATE.md` — Epic development log template

---

[Back to main README](../README.md)
