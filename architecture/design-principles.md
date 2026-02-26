# Design Principles

Three core principles underpin every aspect of the AI Personal System. They're not abstract ideals — they directly shape how each component is built and how decisions are made daily.

## 1. First Principles Thinking

**The primary analytical model for all complex problems.**

When facing any challenge — technical, strategic, or personal — the approach is to decompose back to the most fundamental, undeniable facts and reason up from there.

**In practice:**
- Before building a new tool, ask: "What is the actual problem? Not what tool do I want — what problem am I solving?"
- When a system isn't working, resist patching symptoms. Ask "Why?" repeatedly until reaching the root cause.
- Avoid being constrained by "how things are usually done" — convention is not a valid foundation.

**How it manifests in the system:**
- PromptOS instructs the AI to always identify the Y-requirement (real need) behind the X-requirement (stated request)
- C.O.D.E. methodology records `[DECISION]` tags with the *reasoning*, not just the choice
- Project planning starts with `PROJECT_VISION.md` (the Why) before any code

## 2. Unix Philosophy

**The construction blueprint for everything we build.**

Every component in the system follows three rules:
1. **Do one thing and do it well** — each tool, Skill, and module has a single, clear responsibility
2. **Small and composable** — complex workflows emerge from combining simple tools
3. **Clear interfaces** — text in, text out; Markdown as the universal format

**In practice:**
- A Skill that converts podcasts to articles does not also manage your calendar
- The `cognitive-map` Skill analyzes knowledge; the `sync-context` Skill maintains file structure. They're separate.
- PromptOS defines the AI as an "orchestrator" that composes these small tools into larger workflows

**The payoff:** When a new need arises (e.g., "I want to analyze books differently"), you compose existing tools in a new way rather than building from scratch. The 77-tool ecosystem grows linearly, but the workflow possibilities grow combinatorially.

## 3. Feynman Learning Technique

**The shared learning model between human and AI.**

When exploring new knowledge, the AI plays the role of an intelligent "student" — asking questions that force the human to explain concepts in the simplest, clearest language possible. This process reveals blind spots in understanding.

**In practice:**
- The `cognitive-map` Skill doesn't just summarize papers — it forces you to articulate *why* something matters and *how* it connects to what you already know
- The three-layer problem hierarchy (technical → domain → fundamental) is Feynman-inspired: you don't understand something until you can explain it at each level
- Journal reflections use guided questions, not fill-in-the-blank templates

**Why it works:** Teaching is the deepest form of learning. By structuring AI conversations as dialogues rather than transactions, both parties contribute to richer understanding.

## Emergent Design: How Principles Combine

These three principles aren't applied in isolation. They reinforce each other:

| Situation | First Principles | Unix Philosophy | Feynman Technique |
|-----------|-----------------|-----------------|-------------------|
| Building a new Skill | What real problem does it solve? | Keep it single-purpose, composable | Can I explain what it does in one sentence? |
| Analyzing a research paper | What fundamental question is at play? | Use cognitive-map (not a monolithic pipeline) | Articulate each problem layer simply |
| Debugging a system issue | Trace to root cause, not symptoms | Isolate which component is responsible | Explain the failure mechanism clearly |
| Planning a project | Start from Y-requirement, not X | Decompose into independent tasks | State the vision in plain language |

The system's complexity does not come from complex parts. It comes from the **composition of simple, principled parts** — and that's by design.

---

[Back to main README](../README.md)
