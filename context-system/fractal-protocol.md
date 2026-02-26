# Fractal Self-Maintenance Protocol

This is the core mechanism that keeps the Context System organized without manual effort. Every `CLAUDE.md` file is an **autonomous node** with identical self-maintenance capabilities. Order emerges from local behavior, not centralized control.

## Core Idea: Fractal = Every Node Has the Same Structure

Whether it's the top-level `02Areas/CLAUDE.md` or a deeply nested `02Areas/ai/agents/skills/CLAUDE.md`, every node has the same capabilities. The difference is only in **context**, not in **ability**.

## Each CLAUDE.md's Responsibilities

1. **Index this layer**: Maintain file and subdirectory listings
2. **Detect changes**: Update itself when local content changes
3. **Propagate upward**: Notify the parent CLAUDE.md when structural changes occur
4. **Emergent perception**: Identify when the layer needs reorganization

## Trigger Condition

The protocol triggers **after any file modification** (create, edit, delete) in any directory:

```
File changed in directory X
    │
    ▼
Update X/CLAUDE.md
    │
    ▼
Did subdirectories change? (added, removed, renamed)
    │
    ├── Yes → Update parent/CLAUDE.md
    │              └── Recurse upward to root
    │
    └── No → Done
```

## Execution Steps (Identical at Every Node)

### Step 1: Read This Layer's CLAUDE.md

Understand the current directory's role and positioning within the broader system.

### Step 2: Scan Actual Content

List all files and subdirectories in the current directory.

**Exclude from scanning:**
- `.DS_Store`, `.git`, `.claude`, `.agent`
- `node_modules`, `venv`, `__pycache__`
- `attachments` (unless already indexed)

### Step 3: Compare and Update Index

- New files/directories → Add to the listing
- Deleted files/directories → Remove from the listing
- Update "last updated" timestamp

### Step 4: Emergent Perception (Semantic Check)

Check for structural signals that suggest reorganization:

| Signal | Meaning | Action |
|--------|---------|--------|
| **Semantic density** | Multiple files discussing similar topics | Suggest grouping into a new subdirectory |
| **Concept boundary** | A topic has grown independent enough | Suggest promoting to its own directory |
| **Cognitive overload** | Too many items at one level | Suggest restructuring for easier navigation |

If signals are detected, **suggest** the reorganization to the user — don't execute automatically.

### Step 5: Upward Propagation

If this layer experienced structural changes (subdirectory added/removed/renamed), trigger the parent CLAUDE.md to update:

- Parent adds/removes the subdirectory from its listing
- Parent updates its description if needed
- Recursion continues upward until reaching the root

## Zone-Specific Rules

Different areas of the Context System have slightly different expectations:

### 01Projects (Engineering Projects)
- Files may include structured headers (input/output/pos metadata)
- Stricter structural maintenance
- C.O.D.E. methodology documents expected

### 02Areas / 03Resources (Knowledge Accumulation)
- Files don't require structured headers
- More flexible, emergent reorganization
- Semantic density signals are more common here

## Exemptions

The protocol does **not** apply to:
- Temporary files, log files, cache files
- Files in 00Inbox (it's a staging area by design)
- Content-only edits (changing text within a file doesn't require index updates)
- Technical directories (bin, lib, dist, src) — optional indexing

## Design Philosophy

This is a **self-similar** (fractal) system:
- Not a heavy centralized control architecture
- Every level has identical self-maintenance ability
- Global order emerges from local behavior
- The protocol is embedded in every node, not only at the top

```
Root CLAUDE.md
    ├── Has: index, detect, propagate, perceive
    │
    └── Child CLAUDE.md
        ├── Has: index, detect, propagate, perceive  (identical)
        │
        └── Grandchild CLAUDE.md
            └── Has: index, detect, propagate, perceive  (identical)
```

---

[Back to main README](../README.md)
