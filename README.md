<div align="center">

# 🧠 AI Skills & MCP Library

**A curated, Obsidian-friendly library of agent skills and MCP servers for everyday life.**

[![Skills](https://img.shields.io/badge/agent%20skills-1040-4f46e5)](#-skill-library)
[![MCP servers](https://img.shields.io/badge/MCP%20servers-960-0891b2)](#-mcp-library)
[![Categories](https://img.shields.io/badge/categories-50-0f766e)](#-table-of-contents)
[![Obsidian](https://img.shields.io/badge/Obsidian-ready-7c3aed)](#-use-with-obsidian)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

</div>

---

## ✨ What is this?

One place for **1040 open-source agent skills** (26 categories) and **960 MCP servers** (24 categories), plus a curated set of **32 video & motion design skills** — each with a short context, source link, star count and a one-line install command.

Built for **Claude Code, Codex, Cursor, OpenCode, Antigravity** and any agent that reads `SKILL.md` or speaks **MCP** — and structured so it drops straight into an **Obsidian vault**.

---

## 📦 What's inside

| Library | Count | Layout |
|---|---|---|
| 🛠 [Skill Library](#-skill-library) | 1040 skills · 26 categories | `skills/<category>/README.md` |
| 🔌 [MCP Library](#-mcp-library) | 960 servers · 24 categories | `mcp/<category>/README.md` |
| 🎬 [Video & Motion](#-video--motion-design) | 32 curated notes | `video-motion/README.md` |
| 🗂 [Obsidian vault notes](#-use-with-obsidian) | full note set + canvas | `obsidian/` |
| 📊 [Machine-readable data](#-data-files) | JSON datasets | `data/*.json` |

---

## 📚 Table of contents

- [Quick start](#-quick-start)
- [Skill library](#-skill-library)
- [MCP library](#-mcp-library)
- [Video & motion design](#-video--motion-design)
- [Use with Obsidian](#-use-with-obsidian)
- [Data files](#-data-files)
- [Featured picks](#-featured-picks)
- [Disclaimer](#-disclaimer)
- [Contributing](#-contributing)
- [Credits & License](#-credits--license)

---

## 🚀 Quick start

**Install an agent skill**

```bash
npx skills add <owner>/<repo>
# example
npx skills add Vincentwei1021/video-shotcraft
```

**Connect an MCP server**

Add it to your agent's MCP config (FreePi: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`):

```json
{
  "mcpServers": {
    "server-name": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

> Always check the source repository for the exact package name, API keys and Docker options.

---

## 🛠 Skill library

**26 categories × 40 skills = 1040 skill packs.** Every entry links to its GitHub repo, its stars and the `npx skills add` command.

| Category | Skills | Top picks |
|---|---|---|
| [Software Engineering & Coding](skills/software-engineering-coding/README.md) | 40 | `coreyhaines31/marketingskills`, `zhaoxuya520/reverse-skill` |
| [Agent Frameworks & Orchestration](skills/agent-frameworks-orchestration/README.md) | 40 | `LibreChat-AI/LibreChat`, `gadievron/raptor` |
| [Web Frontend & UI Design](skills/web-frontend-ui-design/README.md) | 40 | `oil-oil/oil-ui`, `wilwaldon/Claude-Code-Frontend-Design-Toolkit` |
| [Backend & APIs](skills/backend-apis/README.md) | 40 | `teng-lin/notebooklm-py`, `kajisho5/ffmpeg-skill` |
| [Databases & SQL](skills/databases-sql/README.md) | 40 | `Farenhytee/database-sentinel`, `jonfdag-dot/postgres-claude-skills-generator` |
| [DevOps, Cloud & Infrastructure](skills/devops-cloud-infrastructure/README.md) | 40 | `Agents365-ai/drawio-skill`, `BagelHole/DevOps-Security-Agent-Skills` |
| [Testing & QA](skills/testing-qa/README.md) | 40 | `proffesor-for-testing/agentic-qe`, `petrkindlmann/qa-skills` |
| [Security & AppSec](skills/security-appsec/README.md) | 40 | `dagoSte/squadra`, `aiskillstore/marketplace` |
| [AI, ML & LLM Engineering](skills/ai-ml-llm-engineering/README.md) | 40 | `MemTensor/MemOS`, `NVIDIA/skills` |
| [Data Science & Analytics](skills/data-science-analytics/README.md) | 40 | `AlphaGBM/skills`, `gaasher/Agent-Loop-Skills` |
| [Video Editing & Motion Design](skills/video-editing-motion-design/README.md) | 40 | `Vincentwei1021/video-shotcraft`, `nateherkai/herk-edit-kit` |
| [Image Generation & Visual Design](skills/image-generation-visual-design/README.md) | 40 | `ConardLi/garden-skills`, `AgriciDaniel/banana-claude` |
| [Audio, Voice & Music](skills/audio-voice-music/README.md) | 40 | `artokun/comfyui-mcp`, `AgriciDaniel/claude-shorts` |
| [Writing, Content & Copywriting](skills/writing-content-copywriting/README.md) | 40 | `blader/humanizer`, `zenstory-ai/oh-story` |
| [Research & Web Scraping](skills/research-web-scraping/README.md) | 40 | `affaan-m/ECC`, `Imbad0202/academic-research-skills` |
| [Documents, PDF & Office](skills/documents-pdf-office/README.md) | 40 | `genspark-ai/genoffice`, `yusufkaraaslan/Skill_Seekers` |
| [Knowledge Management & Obsidian](skills/knowledge-management-obsidian/README.md) | 40 | `917Dhj/DeepPaperNote`, `chenxiachan/xhs-claude-skills` |
| [Marketing, SEO & Growth](skills/marketing-seo-growth/README.md) | 40 | `kostja94/marketing-skills`, `Affitor/affiliate-skills` |
| [Business, Finance & Spreadsheets](skills/business-finance-spreadsheets/README.md) | 40 | `LeoYeAI/agent-master-skills`, `agiprolabs/claude-trading-skills` |
| [Productivity & Automation](skills/productivity-automation/README.md) | 40 | `ComposioHQ/awesome-claude-skills`, `refly-ai/refly` |
| [Mobile Development](skills/mobile-development/README.md) | 40 | `dickwu/apple-design-skill`, `ai-dashboad/flutter-skill` |
| [Game Development & 3D](skills/game-development-3d/README.md) | 40 | `gamedev-skills/awesome-gamedev-agent-skills`, `htdt/godogen` |
| [Presentations & Diagrams](skills/presentations-diagrams/README.md) | 40 | `ningzimu/image-to-editable-ppt-skill`, `addsumtech/slides_maker` |
| [Prompt Engineering & Evals](skills/prompt-engineering-evals/README.md) | 40 | `NVIDIA/SkillSpector`, `nidhinjs/prompt-master` |
| [Data Engineering & Pipelines](skills/data-engineering-pipelines/README.md) | 40 | `dbt-labs/dbt-agent-skills`, `DataWithBaraa/claude-code-data-engineering-skills` |
| [Browser Automation & Playwright](skills/browser-automation-playwright/README.md) | 40 | `SawyerHood/dev-browser`, `AKCodez/higgsfield-claude-skills` |

---

## 🔌 MCP library

**24 categories × 40 servers = 960 MCP servers** for everyday tools — chat, email, notes, tasks, files, search, social, finance, shopping, travel, health, smart home, media, food, education, dev tools, databases, cloud, AI, scraping, translation, desktop and weather.

| Category | Servers | Note |
|---|---|---|
| [Messaging & Chat](mcp/messaging-chat/README.md) | 40 | 8 official |
| [Email & Calendar](mcp/email-calendar/README.md) | 40 | 6 official |
| [Notes & Knowledge](mcp/notes-knowledge/README.md) | 40 | 2 official |
| [Tasks & Project Management](mcp/tasks-project-management/README.md) | 40 | 6 official |
| [Files & Cloud Storage](mcp/files-cloud-storage/README.md) | 40 | 16 official |
| [Search & Browsing](mcp/search-browsing/README.md) | 40 | 26 official |
| [Social Media & News](mcp/social-media-news/README.md) | 40 | 17 official |
| [Productivity & Office](mcp/productivity-office/README.md) | 40 | 18 official |
| [Finance & Payments](mcp/finance-payments/README.md) | 40 | 40 official |
| [Shopping & E-commerce](mcp/shopping-e-commerce/README.md) | 40 | 8 official |
| [Travel & Maps](mcp/travel-maps/README.md) | 40 | 23 official |
| [Health & Fitness](mcp/health-fitness/README.md) | 40 | 9 official |
| [Smart Home & IoT](mcp/smart-home-iot/README.md) | 40 | 6 official |
| [Media & Entertainment](mcp/media-entertainment/README.md) | 40 | 24 official |
| [Food & Lifestyle](mcp/food-lifestyle/README.md) | 40 | 3 official |
| [Education & Reference](mcp/education-reference/README.md) | 40 | 1 official |
| [Developer Tools & Git](mcp/developer-tools-git/README.md) | 40 | 40 official |
| [Databases & Storage](mcp/databases-storage/README.md) | 40 | 29 official |
| [Cloud & DevOps](mcp/cloud-devops/README.md) | 40 | 35 official |
| [AI & LLM Tools](mcp/ai-llm-tools/README.md) | 40 | 10 official |
| [Web Scraping & Automation](mcp/web-scraping-automation/README.md) | 40 | 12 official |
| [Communication & Translation](mcp/communication-translation/README.md) | 40 | 19 official |
| [Local System & Desktop](mcp/local-system-desktop/README.md) | 40 | 0 official |
| [Weather & Environment](mcp/weather-environment/README.md) | 40 | 5 official |

---

## 🎬 Video & motion design

A curated set of 32 notes with fuller context covering video editing, motion design, Remotion / Lottie / code-drawn animation, plus the **Obsidian** and **Andrej Karpathy coding** skills.

→ **[Open the curated list](video-motion/README.md)**

---

## 🗂 Use with Obsidian

Copy the `obsidian/` folder into your vault (or open it as a vault). It contains:

- `00 - MASTER INDEX.md` and per-category index notes with wikilinks
- one note per skill / MCP server with YAML properties and `> [!info] Small context` callouts
- `AI Library Map.canvas` — a single JSON Canvas linking all three libraries

Tags: `#skill` `#mcp` `#video-editing` `#motion-design` and per-category tags like `#frontend`, `#security`.

---

## 📊 Data files

| File | Contents |
|---|---|
| [`data/skills.json`](data/skills.json) | 1040 skills — category, repo, stars, description, url, install |
| [`data/mcp.json`](data/mcp.json) | 960 MCP servers — category, name, url, official flag, description |
| [`data/video-motion.json`](data/video-motion.json) | curated video & motion notes |

---

## ⭐ Featured picks

| Skill | Category | ★ | Why |
|---|---|---|---|
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | Research & Web Scraping | 330.7k | The agent harness performance optimization system. Skills, instincts, memory, security, and research-first dev |
| [blader/humanizer](https://github.com/blader/humanizer) | Writing, Content & Copywriting | 85.2k | Agent skill that removes signs of AI-generated writing from text |
| [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | Productivity & Automation | 82.4k | A curated list of awesome Claude Skills, resources, and tools for customizing Claude AI workflows |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | Software Engineering & Coding | 68.9k | Marketing skills for Claude Code and AI agents. CRO, copywriting, SEO, analytics, and growth engineering. |
| [Imbad0202/academic-research-skills](https://github.com/Imbad0202/academic-research-skills) | Research & Web Scraping | 62k | Academic Research Skills for Claude Code: research → write → review → revise → finalize |
| [LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat) | Agent Frameworks & Orchestration | 48.7k | The open-source, self-hosted AI platform. Unified access to OpenAI, Claude, Gemini, DeepSeek, local models & m |
| [zhaoxuya520/reverse-skill](https://github.com/zhaoxuya520/reverse-skill) | Software Engineering & Coding | 47k | Reverse Engineering / Authorized Penetration Testing / Security Research Skill Router Pack AI-powered routing  |
| [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) | Software Engineering & Coding | 31.7k | 410 Claude Code skills & agent skills & plugins (120+ Agents, custom commands, 410+ skills, customizable refer |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | Prompt Engineering & Evals | 30.9k | Security scanner for AI agent skills. Detect vulnerabilities, malicious patterns, security risks, prompt injec |
| [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) | Video Editing & Motion Design | 29.5k | AI video skill for Claude Code & Codex — cinematic, editable product promos with Remotion: 124 shot recipe car |

---

## ⚠️ Disclaimer

This repository is a **curated index**. It does not contain the code of the listed skills or MCP servers — each entry links to its original repository and license. Star counts and descriptions were collected from GitHub and the [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) index; verify each project's README and license before installing. Never commit API keys or secrets to your MCP config.

---

## 🤝 Contributing

Found a great skill or MCP server that is missing?

1. Fork the repo
2. Add it to the right category page (and, if you can, `data/*.json`)
3. Keep the one-line context and source link
4. Open a PR

---

## 🙏 Credits & License

- MCP listings derived from [punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)
- Video/motion directory inspired by [zhuyansen/awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills)
- All listed projects belong to their respective authors

This index is released under the [MIT License](LICENSE).
