[English](./README.md) | **繁體中文**

# 🔇 no-yapping-agent

[![CI](https://github.com/LeoJan0428/no-yapping-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/LeoJan0428/no-yapping-agent/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Active Skills](https://img.shields.io/badge/Agent_Skills-15-blue.svg)](#現役-agentos-全域技能清冊-15-active-skills)
[![Tests](https://img.shields.io/badge/Pytest-32_Passed-brightgreen.svg)](./tests/)

> **不只是「叫 AI 講重點」的 Prompt**——而是一套 **會自我單元測試的 AI Agent `dotfiles`、抗 IKIWISI 動態訪談、0-Token 提醒 Hook 與全域 Git 金鑰防線套件**，跨專案自動生效於 **Antigravity、Claude Code、Cursor、GitHub Copilot 與 Aider**（並可選配 Obsidian 作為長青知識與儀表板視覺層）。

![Before vs. After — no-yapping-agent](./assets/before-after.svg)

---

## 🎯 為什麼做 `no-yapping-agent`？（對症下藥的 6 層工程防線）

| AI 協作常見病徵 | 本專案實際落地的機械化解法 | 關鍵實作檔案 |
| :--- | :--- | :--- |
| **1. 開口拍馬屁與不確定就搶答** | 禁發語詞黑名單＋預設證偽＋模糊／陌生領域先讀 `CONTEXT.md` 並聯網外檢業界實務 | [AGENTS.md](./AGENTS.md) |
| **2. 給稻草人假選項或技術考題** | 每輪 1–2 題抗 IKIWISI 動態訪談：附白話微範例、對等揭露最痛代價、品味題不預先錨定 | [grill-with-docs](./00-AgentOS/skills/grill-with-docs/SKILL.md) |
| **3. 長對話忘記交接、狂燒 Token** | `PreInvocation` Hook 精準計算輪數，第 20/30/40… 輪零 Token 消耗提醒 `/handoff` 或 `/compact` | [handoff_reminder.py](./00-AgentOS/hooks/handoff_reminder.py) |
| **4. 跨專案／換工具規則各自為政** | Windows Junction (`setup_skills_junctions.bat`) 與 macOS/Linux Symlink (`setup.sh`) 單源同步 | [setup_skills_junctions.bat](./setup_skills_junctions.bat) · [setup.sh](./setup.sh) |
| **5. 誤把 `.env`、私鑰或大檔提上 Git** | 全域 `core.hooksPath` 攔截金鑰樣式、憑證與 $>500\text{KB}$ 檔案，並清洗 AI 水印 | [pre-commit](./00-AgentOS/hooks/pre-commit) · [commit-msg](./00-AgentOS/hooks/commit-msg) |
| **6. 規則檔寫三個月就腐爛失真** | 10 項健康稽核＋32 支正負向 `pytest`＋GitHub CI 守門（行數/字元上限、斷鏈、架構卡、Hook LF） | [audit_vault.py](./scripts/audit_vault.py) · [ci.yml](./.github/workflows/ci.yml) |

---

## 🏗️ 實體目錄拓撲 (Self-Contained + Global AgentOS Layout)

```text
<WORKSPACE_ROOT>/
├── no-yapping-agent/                # 全域 AgentOS Dotfiles + 跨專案長青知識庫 (SSOT)
│   ├── AGENTS.md                    # 全域憲法 (<= 50 行 / <= 4,500 字元)，連結至 ~/.gemini/config/AGENTS.md
│   ├── 00-AgentOS/                  # 15 大技能 / Git & Antigravity Hooks / Workflows / PROFILE / GLOSSARY
│   ├── 02-Areas/                    # 長青知識資產（含 Software-Architecture/ 4 張架構模式卡）
│   ├── 05-Templates/                # 治理與筆記範本（含 Architecture_Playbook_Template.md）
│   ├── scripts/ & tests/            # 10 項治理稽核腳本與 32 支 pytest 測試
│   ├── setup_skills_junctions.bat   # Windows 一鍵掛載腳本
│   └── setup.sh                     # macOS / Linux 一鍵掛載腳本
└── repos/                           # 各專案獨立自包含 Git 倉儲
    └── <project>/                   # 同置程式碼、AGENTS.md、CONTEXT.md、SPEC.md、TICKETS.md 與 ci.yml
```

---

## ⚡ 60 秒跨平台開箱建置 (Quick Start)

詳細教學請參閱 **[SETUP.md](./SETUP.md)**。

### Windows
```cmd
.\setup_skills_junctions.bat
```

### macOS / Linux
```bash
chmod +x setup.sh && ./setup.sh
```

### 驗證全部測試與稽核（32 支 pytest + 10 項治理稽核）
```bash
pip install ruff pytest pytest-archon deptry
ruff check scripts/ tests/ 00-AgentOS/hooks/handoff_reminder.py
python scripts/audit_vault.py
pytest -q
```

---

## 🛠️ 現役 AgentOS 全域技能清冊 (15 Active Skills)

所有技能原始檔集中於 `00-AgentOS/skills/`，透過 Junction / Symlink 同步至 `.agents`、`.claude`、`.cursor` 與 `~/.gemini/config/skills/`：

| 技能名稱 (Skill Name) | 核心職責與定位 | 觸發方式 / 指令 | 必備底層依賴工具 |
| :--- | :--- | :--- | :--- |
| **`web-research`** | **外部事實查證、業界最新標準調研與第三方規範檢索**（技術查詢強制第一動作聯網） | 業界實務、API 查詢、報錯排查 | `search_web` |
| **`inbox-digest`** | **靈感收集箱自動消化、外部文章提煉與長青知識升遷**（`_inbox/` $\to$ `02-Areas/`） | 「整理收件匣」、「消化剪藏」 | Markdown, `_inbox/` |
| **`code-simplify`** | **專案代碼簡化、死代碼掃除與抗腐化**（拆解上帝物件，行為等價） | 「簡化專案」、「清理死代碼」 | `ruff`, `pytest-archon` |
| **`doc-cleanup`** | **知識庫文檔抗腐化、歷史研報歸檔與 Markdown 一致性稽核** | 「整理過期文檔」、「歸檔研報」 | Markdown, Git Log |
| **`tech-debt-audit`** | **技術債全面體檢、架構腐化審查與例外黑洞排查** | `/tech-debt-audit`、「技術債健檢」 | `ruff`, `pytest-archon` |
| **`dep-clean`** | **依賴庫瘦身、幽靈套件排查與 requirements.txt 自動校準** | 「檢查依賴套件」、「依賴減肥」 | `deptry` |
| **`tdd`** | **測試驅動開發核心流程**（紅燈 $\to$ 綠燈 $\to$ 重構） | `/tdd`、功能與修復開發 | `pytest` |
| **`implement`** | **鎖定單一工單執行實作**（自動帶動 TDD 循環） | `/implement <Ticket>` | 專案測試套件 |
| **`code-review`** | **代碼變更雙軸度審查**（標準面 + 規格面 + 模式卡反模式） | `/code-review`、提交前檢核 | Git Diff, Linter |
| **`grill-with-docs`** | **先查再問與抗 IKIWISI 動態訪談**（路由架構模式卡、每輪 1–2 題微範例對齊與變體發散） | 模糊需求／陌生領域自動觸發、`/grill-with-docs` | 知識庫架構路由、`web-research` |
| **`to-spec`** | **產出 SPEC.md（含架構模式與 ADR 取捨）並同步冷啟動專案 `AGENTS.md`** | `/to-spec` | Markdown |
| **`to-tickets`** | **將 SPEC 拆解為 Given/When/Then 微型工單** | `/to-tickets` | Markdown |
| **`handoff`** | **知識升遷、50/60 行雙上限校驗與 `CONTEXT.md` 交接** | `/handoff`、20+ 輪 Hook 自動提醒 | Git Log, `CONTEXT.md` |
| **`ask-matt`** | **AgentOS 技能與系統架構諮詢助手** | `/ask-matt` | 知識庫參照 |
| **`agent-browser`** | **零截圖高速網頁操作與互動測試**（`snapshot -i` 互動樹＋`batch` 批次執行，免每步截圖） | 測試網站／`localhost`、`/agent-browser` | `agent-browser` CLI（選配）, Chrome |

---

## 📚 核心文件與開源政策

* 🤖 **AI Agent 核心規範**：[AGENTS.md](./AGENTS.md) ｜ [00-AgentOS/AGENT_GUIDE.md](./00-AgentOS/AGENT_GUIDE.md) ｜ [00-AgentOS/PROFILE.md](./00-AgentOS/PROFILE.md)
* 🏗️ **系統架構模式庫**：[02-Areas/Software-Architecture/README.md](./02-Areas/Software-Architecture/README.md) ｜ [05-Templates/Architecture_Playbook_Template.md](./05-Templates/Architecture_Playbook_Template.md)
* 🧭 **Obsidian 看板與手冊**：[DASHBOARD.md](./DASHBOARD.md) ｜ [PROJECTS_WAR_ROOM.canvas](./PROJECTS_WAR_ROOM.canvas) ｜ [SETUP.md](./SETUP.md) ｜ [UserGuide/USER_GUIDE.md](./UserGuide/USER_GUIDE.md)
* 🛡️ **開源授權與安全政策**：[LICENSE (MIT)](./LICENSE) ｜ [SECURITY.md](./SECURITY.md) ｜ [CONTRIBUTING.md](./CONTRIBUTING.md) ｜ [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md)
