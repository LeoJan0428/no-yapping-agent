**English** | [繁體中文](./README.zh-TW.md)

# 🔇 no-yapping-agent

[![CI](https://github.com/LeoJan0428/no-yapping-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/LeoJan0428/no-yapping-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Active Skills](https://img.shields.io/badge/Agent_Skills-15-blue.svg)](#active-skills-15-active-skills)
[![Tests](https://img.shields.io/badge/Pytest-32_Passed-brightgreen.svg)](./tests/)

> **Not just another "be concise" prompt.**  
> `no-yapping-agent` is a **self-testing `AGENTS.md` dotfiles, anti-IKIWISI discovery, 0-token turn-reminder hook, and Git secret-shield kit** that keeps coding agents honest across **Antigravity, Claude Code, Cursor, GitHub Copilot, and Aider** — with optional Obsidian dashboards and architecture playbooks.

![Before vs. After — no-yapping-agent](./assets/before-after.svg)

---

## 🎯 Why `no-yapping-agent`?

Most `AGENTS.md` templates rot in a month, and simple verbosity prompts only shorten filler without stopping agents from guessing requirements, inventing strawman choices, burning tokens over 40-turn sessions, or staging `.env` files.

| Common Agent Failure Mode | Mechanical / Behavioral Defense in This Repo | Source of Truth |
| :--- | :--- | :--- |
| **1. Sycophancy & blind guessing** | Banned filler openers, adversarial trade-off checks, mandatory `CONTEXT.md` pre-read + live web verification for technical queries | [AGENTS.md](./AGENTS.md) |
| **2. Strawman choices in unfamiliar domains** | Auto-triggered anti-IKIWISI discovery (`1–2` questions/turn, concrete micro-examples, equal options with symmetric costs, no fake defaults on taste questions) | [grill-with-docs](./00-AgentOS/skills/grill-with-docs/SKILL.md) |
| **3. Long-session token rot** | Deterministic `PreInvocation` hook counts real turns and surfaces `/handoff` / `/compact` reminders at turn `20, 30, 40...` with **0 model tokens** | [handoff_reminder.py](./00-AgentOS/hooks/handoff_reminder.py) |
| **4. Rule drift across repos & AI IDEs** | One-command Windows Junctions (`setup_skills_junctions.bat`) and macOS/Linux Symlinks (`setup.sh`) sync rules, skills, playbooks, templates & hooks globally | [setup_skills_junctions.bat](./setup_skills_junctions.bat) · [setup.sh](./setup.sh) |
| **5. Accidental secret & artifact commits** | Global `core.hooksPath` blocks `.env`, private keys, credential JSONs, `>500KB` binaries, and AI co-author trailers across every local repo | [pre-commit](./00-AgentOS/hooks/pre-commit) · [commit-msg](./00-AgentOS/hooks/commit-msg) |
| **6. Unverified markdown & dead links** | 10 automated governance audits (line/char budgets, link/canvas integrity, skill SSOT sync, LF hooks) backed by 32 `pytest` tests & CI | [audit_vault.py](./scripts/audit_vault.py) · [ci.yml](./.github/workflows/ci.yml) |

---

## ⚡ 60-Second Quick Start

1. **Create your own repository** via GitHub's **Use this template** button (recommended: **Private** if you store personal project notes inside).
2. **Clone alongside your project repos** and run the OS setup script once:

### Windows
```cmd
git clone https://github.com/<YOUR_USERNAME>/no-yapping-agent.git
cd no-yapping-agent
.\setup_skills_junctions.bat
```

### macOS / Linux
```bash
git clone https://github.com/<YOUR_USERNAME>/no-yapping-agent.git
cd no-yapping-agent
chmod +x setup.sh && ./setup.sh
```

3. **Verify the test & governance suite locally**:
```bash
pip install ruff pytest pytest-archon deptry
ruff check scripts/ tests/ 00-AgentOS/hooks/handoff_reminder.py
python scripts/audit_vault.py
pytest -q
```

4. **Open any project repo directly** (`<WORKSPACE_ROOT>/repos/<project>/`) in Claude Code, Cursor, Antigravity, Copilot, or Aider — global rules, skills, playbooks, and Git secret shields apply automatically. See [SETUP.md](./SETUP.md) for Obsidian setup.

---

## 🏗️ Repository Topology

```text
<WORKSPACE_ROOT>/
├── no-yapping-agent/                # Global AgentOS dotfiles + Evergreen Knowledge Vault (SSOT)
│   ├── AGENTS.md                    # Global constitution (<= 50 lines / <= 4,500 chars)
│   ├── 00-AgentOS/                  # 15 skills, Git & Antigravity hooks, workflows, PROFILE, GLOSSARY
│   ├── 02-Areas/                    # Evergreen notes + Software-Architecture/ playbooks
│   ├── 05-Templates/                # Project & note templates (Core Obsidian compatible)
│   ├── scripts/ & tests/            # 10 governance audits + 32 pytest tests
│   ├── setup_skills_junctions.bat   # Windows Junction + HardLink bootstrapper
│   └── setup.sh                     # macOS / Linux Symlink bootstrapper
└── repos/                           # Independent, self-contained project repositories
    └── <project>/                   # Code + local AGENTS.md, CONTEXT.md, SPEC.md, TICKETS.md & CI
```

---

## 🛠️ Active Skills (15 Active Skills)

Canonical skills live in `00-AgentOS/skills/` and are mapped into `.agents/skills`, `.claude/skills`, `.cursor/skills`, and `~/.gemini/config/skills/`.

> [!NOTE]
> The core README, license, security policy, and setup scripts are in English, while the bundled internal `SKILL.md` files and architecture playbooks are currently written in Traditional Chinese / bilingual Markdown. Contributions providing English translations are very welcome via [CONTRIBUTING.md](./CONTRIBUTING.md).

| Skill Name | Core Responsibility | Trigger / Command | Required Tools |
| :--- | :--- | :--- | :--- |
| **`web-research`** | **External fact-checking & official spec lookup** (enforces live web verification before technical claims) | Industry practices, APIs, error triage | `search_web` |
| **`inbox-digest`** | **Distill clipped notes & ideas from `_inbox/` into evergreen `02-Areas/` notes** | Inbox triage / digest | Markdown, `_inbox/` |
| **`code-simplify`** | **Dead-code removal & behavior-preserving simplification** (refactor bloated modules) | Simplify code / remove dead code | `ruff`, `pytest-archon` |
| **`doc-cleanup`** | **Context-rot defense & stale report archiving** (50/60-line window & link hygiene) | Clean stale docs / archive reports | Markdown, Git Log |
| **`tech-debt-audit`** | **Architecture smell & silent-exception audit** | `/tech-debt-audit` | `ruff`, `pytest-archon` |
| **`dep-clean`** | **Dependency pruning & phantom package detection** | Check/prune dependencies | `deptry` |
| **`tdd`** | **Strict Red-Green-Refactor test-driven loop** | `/tdd`, features & bug fixes | `pytest` |
| **`implement`** | **Single-ticket scoped implementation** (drives TDD loop) | `/implement <Ticket>` | Project test suite |
| **`code-review`** | **Dual-axis diff review** (engineering standards + spec/playbook invariants) | `/code-review`, pre-commit review | Git Diff, Linter |
| **`grill-with-docs`** | **Research-first, anti-IKIWISI dynamic interview** (1–2 Qs/round, concrete micro-examples, variant proposals) | Auto-triggered on vague/unfamiliar tasks, `/grill-with-docs` | Playbooks, `web-research` |
| **`to-spec`** | **Generate `SPEC.md` (with playbook/ADR alignment) & bootstrap project `AGENTS.md`** | `/to-spec` | Markdown |
| **`to-tickets`** | **Decompose `SPEC.md` into Given/When/Then micro-tickets** | `/to-tickets` | Markdown |
| **`handoff`** | **Knowledge promotion, 50/60-line window trim & `CONTEXT.md` handoff** | `/handoff`, 20-turn hook prompt | Git Log, `CONTEXT.md` |
| **`ask-matt`** | **AgentOS skill & workflow advisor** | `/ask-matt` | Vault docs |
| **`agent-browser`** | **Zero-screenshot fast browser testing & web interaction** (`snapshot -i` interactive tree + `batch` execution) | Test website / `localhost`, `/agent-browser` | `agent-browser` CLI (optional), Chrome |

---

## 📚 Documentation & Open-Source Policies

* **AgentOS Core**: [AGENTS.md](./AGENTS.md) · [00-AgentOS/AGENT_GUIDE.md](./00-AgentOS/AGENT_GUIDE.md) · [00-AgentOS/PROFILE.md](./00-AgentOS/PROFILE.md) · [00-AgentOS/GLOSSARY.md](./00-AgentOS/GLOSSARY.md)
* **Architecture Playbooks**: [02-Areas/Software-Architecture/README.md](./02-Areas/Software-Architecture/README.md) · [05-Templates/Architecture_Playbook_Template.md](./05-Templates/Architecture_Playbook_Template.md)
* **Obsidian & Setup Guides**: [SETUP.md](./SETUP.md) · [DASHBOARD.md](./DASHBOARD.md) · [PROJECTS_WAR_ROOM.canvas](./PROJECTS_WAR_ROOM.canvas) · [UserGuide/USER_GUIDE.md](./UserGuide/USER_GUIDE.md) · [UserGuide/SYSTEM_COMPONENTS.md](./UserGuide/SYSTEM_COMPONENTS.md)
* **Policies**: [LICENSE (MIT)](./LICENSE) · [SECURITY.md](./SECURITY.md) · [CONTRIBUTING.md](./CONTRIBUTING.md) · [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md)
