# AI Personal System

> A complete personal AI operating system built on Claude Code — integrating prompt engineering, knowledge management, development methodology, and 77 composable tools into a unified, self-maintaining ecosystem.

[中文版](#中文说明)

---

## Overview

This is not a single tool or a collection of scripts. It's a **four-layer operating system** for human-AI collaboration, designed and battle-tested through daily use across 22 concurrent projects and 28 knowledge domains.

```
┌─────────────────────────────────────────────────────────────┐
│  PromptOS v5.7 (Brain)                                       │
│  How the AI thinks, collaborates, and decides                │
├─────────────────────────────────────────────────────────────┤
│  Context System (Memory & Workspace)                         │
│  88K+ files · PARA structure · Fractal self-maintenance      │
├─────────────────────────────────────────────────────────────┤
│  C.O.D.E. (Development Methodology)                         │
│  Vision → Tech → Execution · AI-active project management    │
├─────────────────────────────────────────────────────────────┤
│  Tools Ecosystem (77 Capabilities)                           │
│  18 native · 28 MCP · 11 commands · 20 skills               │
└─────────────────────────────────────────────────────────────┘
```

## What Each Layer Does

### Layer 1: [PromptOS](./promptos/) — The Brain

A master prompt system (currently v5.7, 5+ major iterations) that transforms a general-purpose AI into a deeply personalized cognitive partner. It defines thinking models, execution protocols, and communication style — creating consistency across thousands of conversations.

**Includes**: Generalized template you can adapt for your own use.

### Layer 2: [Context System](./context-system/) — The Memory

A plain-text knowledge base organized with PARA (Projects, Areas, Resources, Archives). What makes it unique: every directory contains a `CLAUDE.md` index file, maintained automatically through a **Fractal Self-Maintenance Protocol**. Zero manual bookkeeping.

**Includes**: Full protocol specification and reusable CLAUDE.md examples.

### Layer 3: [C.O.D.E.](./code-methodology/) — The Methodology

Conversational Oriented Development Execution — a three-layer document architecture (Vision → Tech → Execution) where the AI acts as an active development partner. It proactively records decisions, detects completion states, and maintains project logs.

**Includes**: Reusable templates for PROJECT_VISION.md and Epic files.

### Layer 4: [Tools Ecosystem](./tools-ecosystem/) — The Capabilities

77 composable tools following Unix philosophy. Each does one thing well; complex workflows emerge from composition. The crown jewels are 20 custom Skills — specialized capability modules for content creation, knowledge analysis, productivity, and more.

**Includes**: Complete capability catalog and Skills architecture.

## Key Design Principles

| Principle | Application |
|-----------|-------------|
| **First Principles** | Every decision traces back to root causes, not convention |
| **Unix Philosophy** | Small tools, single responsibility, composable via text |
| **Feynman Technique** | AI as learning partner — teaching deepens understanding |

See [architecture/design-principles.md](./architecture/design-principles.md) for details.

## By the Numbers

| Metric | Value |
|--------|-------|
| Files managed | 88,000+ |
| Active projects | 22 |
| Knowledge domains | 28 |
| Tool capabilities | 77 |
| Skills | 20 |
| Information extracted | 960+ articles/month from 6,000+ feeds |
| Noise filtered | 85% |
| Daily cost | ~¥1 |
| Journal entries (2025) | 132 |
| Content followers | 3,600+ |

See [results/metrics.md](./results/metrics.md) for context behind these numbers.

## Real-World Use Cases

The system isn't theoretical — it runs daily:

- **Auto-generated journals** from system activity detection
- **Information extraction pipeline** — hourly, fully automated
- **Knowledge analysis** — papers, articles, news through structured frameworks
- **GTD task management** — bridging thinking space and action space
- **Content creation pipeline** — from idea to platform-ready post
- **Project development** — full C.O.D.E. lifecycle with AI partner
- **Psychological growth tracking** — 45+ sessions across 1.5 years

See [results/use-cases.md](./results/use-cases.md) for detailed walkthroughs.

## Project Structure

```
ai-personal-system/
├── README.md
├── architecture/
│   ├── system-overview.md      # Four-layer architecture explained
│   ├── design-principles.md    # First Principles, Unix, Feynman
│   └── how-it-works.md         # Information flow & session lifecycle
├── promptos/
│   ├── README.md               # What PromptOS is and why
│   └── promptos-template.md    # Generalized template for your own use
├── context-system/
│   ├── README.md               # PARA + fractal mechanism explained
│   ├── fractal-protocol.md     # Self-maintenance protocol specification
│   └── examples/               # Sanitized CLAUDE.md examples
├── code-methodology/
│   ├── README.md               # C.O.D.E. methodology explained
│   └── templates/              # PROJECT_VISION and EPIC templates
├── tools-ecosystem/
│   ├── README.md               # 77-tool ecosystem overview
│   └── skills-overview.md      # Complete Skills catalog
├── results/
│   ├── metrics.md              # Quantitative evidence
│   └── use-cases.md            # Daily usage walkthroughs
└── LICENSE
```

## Related Repositories

| Repository | Description |
|-----------|-------------|
| [claude-skills](https://github.com/RyanWangFun/claude-skills) | 15 Skills — the complete open-source collection |
| [10x-information-extraction](https://github.com/RyanWangFun/10x-information-extraction) | Automated information extraction system |
| [ai-counseling-analysis](https://github.com/RyanWangFun/ai-counseling-analysis) | 6-step psychological counseling analysis framework |
| [cognitive-map](https://github.com/RyanWangFun/cognitive-map) | Problem-driven learning and knowledge mapping |
| [visualizefile](https://github.com/RyanWangFun/visualizefile) | Full-stack knowledge management interface |

## Who This Is For

- **AI power users** who want to move beyond one-off conversations to a persistent, evolving AI collaboration system
- **Knowledge workers** looking for a self-maintaining knowledge base that doesn't require manual upkeep
- **Developers** interested in prompt engineering architecture, multi-agent patterns, and Claude Code customization
- **Anyone** who believes AI should adapt to the user, not the other way around

## How to Use This Repository

This repository is **documentation and methodology** — not installable software. Use it as:

1. **Architecture reference**: Understand the four-layer pattern and adapt it to your needs
2. **Template source**: Copy PromptOS template, CLAUDE.md examples, and project templates
3. **Design inspiration**: Study the fractal protocol, C.O.D.E. methodology, and tool composition patterns
4. **Evidence of approach**: See real metrics and use cases from daily operation

## Platform

Built on [Claude Code](https://docs.anthropic.com/en/docs/claude-code) by Anthropic. The architectural patterns (PARA, fractal indexing, C.O.D.E.) are platform-agnostic. The Skills and tool integrations are Claude Code specific.

## License

MIT

---

<a name="中文说明"></a>

## 中文说明

> 基于 Claude Code 构建的完整个人 AI 操作系统 —— 将 Prompt 工程、知识管理、开发方法论和 77 个可组合工具整合为一个统一的、自维护的生态系统。

## 概述

这不是一个单独的工具或脚本集合，而是一个**四层人机协作操作系统**，在 22 个并行项目和 28 个知识领域的日常使用中设计和验证。

```
┌─────────────────────────────────────────────────────────────┐
│  PromptOS v5.7（大脑层）                                      │
│  定义 AI 如何思考、协作和决策                                   │
├─────────────────────────────────────────────────────────────┤
│  Context 系统（记忆与工作空间层）                               │
│  88K+ 文件 · PARA 结构 · 分形自维护                            │
├─────────────────────────────────────────────────────────────┤
│  C.O.D.E.（开发方法论层）                                     │
│  愿景 → 技术 → 执行 · AI 主动式项目管理                        │
├─────────────────────────────────────────────────────────────┤
│  工具生态（77 项能力）                                         │
│  18 原生 · 28 MCP · 11 命令 · 20 技能                         │
└─────────────────────────────────────────────────────────────┘
```

## 各层功能

### 第一层：[PromptOS](./promptos/) — 大脑

Master Prompt 系统（当前 v5.7，经过 5+ 次重大迭代），将通用 AI 转化为深度个性化的认知伙伴。定义思维模型、执行协议和沟通风格 —— 在数千次对话中保持一致性。

**包含**：可直接改编使用的通用化模板。

### 第二层：[Context 系统](./context-system/) — 记忆

基于 PARA 方法论（项目、领域、资源、归档）组织的纯文本知识库。独特之处：每个目录包含一个 `CLAUDE.md` 索引文件，通过**分形自维护协议**自动维护。零人工记账。

**包含**：完整协议规范和可复用的 CLAUDE.md 示例。

### 第三层：[C.O.D.E.](./code-methodology/) — 方法论

对话导向开发执行 —— 三层文档架构（愿景 → 技术 → 执行），AI 作为主动的开发伙伴。它主动记录决策、识别完成状态、维护项目日志。

**包含**：可复用的 PROJECT_VISION.md 和 Epic 模板。

### 第四层：[工具生态](./tools-ecosystem/) — 能力

77 个遵循 Unix 哲学的可组合工具。每个做好一件事；复杂工作流从组合中涌现。核心是 20 个自定义 Skills —— 覆盖内容创作、知识分析、效率提升等领域的专业能力模块。

**包含**：完整能力目录和 Skills 架构说明。

## 核心设计原则

| 原则 | 应用 |
|------|------|
| **第一性原理** | 每个决策追溯到根本原因，而非惯例 |
| **Unix 哲学** | 小工具、单一职责、通过文本可组合 |
| **费曼学习法** | AI 作为学习伙伴 —— 教学深化理解 |

详见 [architecture/design-principles.md](./architecture/design-principles.md)。

## 核心数据

| 指标 | 数值 |
|------|------|
| 管理文件总量 | 88,000+ |
| 活跃项目 | 22 |
| 知识领域 | 28 |
| 工具能力 | 77 |
| 自定义 Skills | 20 |
| 月信息萃取量 | 960+ 篇（从 6,000+ 原始条目中） |
| 噪音过滤率 | 85% |
| 日运行成本 | ~¥1 |
| 日记条目（2025） | 132 |
| 内容粉丝 | 3,600+ |

详见 [results/metrics.md](./results/metrics.md)。

## 真实使用场景

系统每天运行：

- **自动生成日记** —— 从系统活动检测中生成
- **信息萃取管线** —— 每小时自动执行
- **知识分析** —— 通过结构化框架分析论文、文章、新闻
- **GTD 任务管理** —— 打通思考空间与行动空间
- **内容创作管线** —— 从想法到平台就绪的发布
- **项目开发** —— 完整的 C.O.D.E. 生命周期，AI 作为伙伴
- **心理成长追踪** —— 1.5 年间 45+ 次咨询分析

详见 [results/use-cases.md](./results/use-cases.md)。

## 项目结构

```
ai-personal-system/
├── README.md
├── architecture/
│   ├── system-overview.md      # 四层架构详解
│   ├── design-principles.md    # 第一性原理、Unix 哲学、费曼学习法
│   └── how-it-works.md         # 信息流与会话生命周期
├── promptos/
│   ├── README.md               # PromptOS 是什么以及为什么
│   └── promptos-template.md    # 通用化模板，可直接改编使用
├── context-system/
│   ├── README.md               # PARA + 分形机制详解
│   ├── fractal-protocol.md     # 自维护协议规范
│   └── examples/               # 脱敏的 CLAUDE.md 示例
├── code-methodology/
│   ├── README.md               # C.O.D.E. 方法论详解
│   └── templates/              # PROJECT_VISION 和 EPIC 模板
├── tools-ecosystem/
│   ├── README.md               # 77 工具生态概览
│   └── skills-overview.md      # 完整 Skills 目录
├── results/
│   ├── metrics.md              # 量化证据
│   └── use-cases.md            # 日常使用详细案例
└── LICENSE
```

## 关联仓库

| 仓库 | 描述 |
|------|------|
| [claude-skills](https://github.com/RyanWangFun/claude-skills) | 15 个 Skills —— 完整开源集合 |
| [10x-information-extraction](https://github.com/RyanWangFun/10x-information-extraction) | 自动化信息萃取系统 |
| [ai-counseling-analysis](https://github.com/RyanWangFun/ai-counseling-analysis) | 六步心理咨询分析框架 |
| [cognitive-map](https://github.com/RyanWangFun/cognitive-map) | 问题驱动的学习与知识映射 |
| [visualizefile](https://github.com/RyanWangFun/visualizefile) | 全栈知识管理界面 |

## 适用人群

- **AI 深度用户**：希望从一次性对话迈向持久、进化的 AI 协作系统
- **知识工作者**：寻找不需要手动维护的自维护知识库
- **开发者**：对 Prompt 工程架构、多 Agent 模式和 Claude Code 定制感兴趣
- **所有人**：相信 AI 应该适应用户，而非用户适应 AI

## 如何使用本仓库

本仓库是**文档和方法论**，不是可安装的软件。使用方式：

1. **架构参考**：理解四层模式，适配到你自己的需求
2. **模板来源**：复制 PromptOS 模板、CLAUDE.md 示例和项目模板
3. **设计灵感**：学习分形协议、C.O.D.E. 方法论和工具组合模式
4. **方法验证**：查看真实运行中的指标和使用案例

## 平台

基于 Anthropic 的 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 构建。架构模式（PARA、分形索引、C.O.D.E.）与平台无关。Skills 和工具集成为 Claude Code 专属。

## 开源协议

MIT
