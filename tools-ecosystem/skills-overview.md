# Skills Overview

Skills are the most sophisticated tool type in the ecosystem. Each Skill is a self-contained capability module with:

- **SKILL.md**: Core definition (name, description, trigger conditions, workflow)
- **references/**: Supporting methodology documents
- **templates/**: Output templates
- **scripts/**: Automation scripts (when needed)

## Complete Catalog

### Content Creation

| Skill | Description | Key Capability |
|-------|-------------|----------------|
| **writing-copilot** | Full-spectrum writing assistant | Titles, descriptions, social posts, long-form articles, tag generation. Adapts to platform-specific formats (Xiaohongshu, WeChat, Twitter). Core focus: removing "AI voice" and maintaining personal style. |
| **youtube-to-article** | YouTube → structured article | Fetches transcript, identifies structure, produces publication-ready Chinese article with key insight extraction. |
| **article-translator** | English article → Chinese | Preserves formatting, style, and nuance. Not literal translation — culturally adapted. |
| **podcast-to-article** | Apple Podcast → article | Downloads, transcribes, structures into formal article with speaker attribution. |

### Translation

| Skill | Description | Key Capability |
|-------|-------------|----------------|
| **cn-to-en-translator** | Chinese Markdown → English | Style-preserving translation maintaining original formatting and structure. |

### Productivity

| Skill | Description | Key Capability |
|-------|-------------|----------------|
| **ryan-daily-journal** | Auto-generated daily journal | Scans Context for file changes → 01Projects changes become "Project Progress" section, 02Areas become "Domain Enrichment". Zero manual input. |
| **gtdskill** | GTD processing engine | Bridges Context workspace (thinking) and macOS Reminders (action). Processes inbox, decomposes tasks, routes to correct space. |
| **sync-context** | Context health monitor | The system's "sensory organ". Observes file structure for emergent signals: clustering, boundary changes, index drift. Reports observations. |
| **fridge** | Household inventory manager | Manages refrigerator inventory (3-layer A/B/C) and meal records through natural language. Syncs with Apple Notes for family sharing. |

### Apple Integration

| Skill | Description | Key Capability |
|-------|-------------|----------------|
| **reminders** | macOS Reminders CRUD | Full task management: list, add, edit, delete, complete, search. Rich metadata: priority, due dates, notes, URLs, flags. |
| **apple-notes** | macOS Notes CRUD | List folders, read/create/update/delete notes. HTML table support. Enables shared family lists (grocery, inventory). |

### Document Processing

| Skill | Description | Key Capability |
|-------|-------------|----------------|
| **pdf2markdown** | PDF → Markdown converter | High-quality text extraction preserving images, tables, and formulas. Custom Python script with venv isolation. |
| **ea-pptx** | Presentation engine | Create and edit .pptx files: layouts, formatting, speaker notes, comments. Understands OOXML structure. |

### Knowledge

| Skill | Description | Key Capability |
|-------|-------------|----------------|
| **cognitive-map** | Problem-driven learning | Analyzes any new information through 7-step workflow: problem hierarchy (technical → domain → fundamental), domain positioning, knowledge lineage, entity extraction. |

### Wellness

| Skill | Description | Key Capability |
|-------|-------------|----------------|
| **optimism-coach** | Learned optimism training | Based on Seligman's positive psychology. ABCDE technique for identifying and changing pessimistic explanatory styles. |
| **act-coach** | ACT therapy guide | Acceptance & Commitment Therapy exercises. Helps with emotional struggles, value clarification, psychological flexibility. |
| **green-style-guidelines** | Design standards | Organic green brand colors and typography for eco-themed content. |

## Skill Architecture

Every Skill follows the same structural pattern:

```
skill-name/
├── SKILL.md              # Core definition
│   ├── name & description
│   ├── trigger conditions
│   ├── workflow steps
│   ├── hard constraints
│   └── soft guidelines
├── references/           # Supporting docs (optional)
│   ├── methodology.md
│   ├── examples.md
│   └── ...
├── templates/            # Output templates (optional)
│   └── output-template.md
└── scripts/              # Automation (optional)
    └── process.py
```

## Open Source

The complete Skills collection is available at [github.com/RyanWangFun/claude-skills](https://github.com/RyanWangFun/claude-skills).

---

[Back to main README](../README.md)
