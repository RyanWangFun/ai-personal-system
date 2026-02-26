# PromptOS: The AI Brain Layer

PromptOS is a master prompt system that transforms a general-purpose AI into a deeply personalized cognitive partner. It defines *how* the AI thinks, collaborates, makes decisions, and communicates — creating consistency across thousands of conversations.

## What Problem It Solves

Without a master prompt, every AI conversation starts from zero. You re-explain your preferences, re-establish context, and get generic responses. With PromptOS:

- The AI inherits your thinking models and communication style
- Every conversation builds on a shared vocabulary
- Decision-making follows consistent principles
- The AI knows when to ask questions vs. when to execute

## Architecture

PromptOS is structured as a single, comprehensive document with these sections:

```
PromptOS
├── Core Identity & Mission
│   └── Who the AI is, what it's for
├── User Profile
│   └── Work preferences, thinking style, expectations
├── Collaboration Principles
│   ├── First Principles Thinking (analytical model)
│   ├── Feynman Learning Technique (learning model)
│   └── Unix Philosophy (construction model)
├── Execution Protocol
│   ├── Context Loading (hierarchical startup)
│   ├── Flexible Execution (intent → plan → execute)
│   └── Fractal Self-Maintenance (auto-indexing)
├── Communication Style
│   └── Tone, format, depth expectations
└── Core Requirements
    └── Non-negotiable behavioral standards
```

## Key Design Decisions

### Why a single document?

The master prompt is loaded at the start of every conversation. A single, well-structured document loads faster and provides complete context in one read. Breaking it into multiple files would add complexity without benefit at this layer.

### Why version it?

PromptOS has gone through 5+ major iterations. Each version reflects lessons learned from daily use — what instructions get ignored, what phrasings cause confusion, what capabilities need to be added. Version numbers (currently v5.7) track this evolution.

### Why not just use system prompts?

System prompts are set by the AI provider and can't be customized at this depth. PromptOS sits in the user's configuration, fully under your control. You own your AI's "personality" and can evolve it independently.

## How to Build Your Own

See [promptos-template.md](./promptos-template.md) for a generalized template you can adapt. The template preserves the architectural patterns that make PromptOS effective while leaving content slots for your own preferences, principles, and workflows.

**Key principles for customization:**
1. Be specific about your thinking models — generic "be helpful" instructions get ignored
2. Define your communication style with examples, not just adjectives
3. Include execution protocols with concrete steps, not just goals
4. Reference your actual tools and workflows by name
5. Iterate based on real usage — the first version is never the best version

---

[Back to main README](../README.md)
