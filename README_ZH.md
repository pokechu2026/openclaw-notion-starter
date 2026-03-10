# 🦞 OpenClaw × Notion 新手入門套件

> 一套即用的模板，讓你用 [OpenClaw](https://openclaw.ai) 和 [Notion](https://notion.so) 快速建立 AI 驅動的個人任務管理系統。

## 這是什麼？

這個入門套件提供一個完整、預配置的 OpenClaw Agent 工作區，整合 Notion 進行任務管理。只要 Clone 這個 repo，按照設定教學操作，你就能擁有一個 AI 助手（代號：**龍蝦學長 🦞**），它可以：

- ✅ 在 Notion 資料庫中**建立任務**
- 📋 **查詢與列出**待辦任務
- 🔄 **更新任務狀態**（待辦 → 進行中 → 已完成）
- 📝 在任務頁面**添加備註**
- 🔍 **搜尋** Notion 工作區內容
- 💓 透過心跳機制**主動檢查**並提醒即將到期的任務

## 前置條件

- 已安裝 [OpenClaw](https://openclaw.ai) 且 Gateway 正常運行
- 擁有 [Notion](https://notion.so) 帳號
- 終端機存取（macOS / Linux）

## 快速開始

### 1. Clone 這個 repo

```bash
git clone https://github.com/YOUR_USERNAME/openclaw-notion-starter.git
cd openclaw-notion-starter
```

### 2. 設定 Notion API

1. 前往 https://notion.so/my-integrations
2. 點擊 **「+ New integration」** → 命名為 `Lobster Task Manager`
3. 複製 **Internal Integration Secret**（以 `ntn_` 開頭）
4. 儲存 API Key：

```bash
mkdir -p ~/.config/notion
echo "ntn_你的KEY" > ~/.config/notion/api_key
chmod 600 ~/.config/notion/api_key
```

### 3. 在 Notion 建立任務資料庫

在 Notion 新增一個頁面，然後建立資料庫，包含以下欄位：

| 欄位 | 類型 | 選項 |
|------|------|------|
| Name | Title | — |
| Status | Select | 📋 待辦 / 🔵 進行中 / ✅ 已完成 / 🔴 卡關 |
| Priority | Select | 🔴 高 / 🟡 中 / 🟢 低 |
| Due Date | Date | — |
| Category | Select | 🎓 學業 / 💼 工作 / 🏠 生活 / 📚 學習 |
| Notes | Rich Text | — |

> **⚠️ 重要：** 點擊 **「•••」→「Connect to」→ 選擇你的 Integration** 授予 API 存取權限。

### 4. 複製 workspace 到 OpenClaw

```bash
cp -r workspace/* ~/.openclaw/workspace/
```

### 5. 個人化你的 Agent

編輯 `~/.openclaw/workspace/` 中的以下檔案：

- **`USER.md`** — 你的名字、時區、偏好
- **`TOOLS.md`** — 貼上你的 Notion Database ID
- **`SOUL.md`** — 自訂人格風格（可選）

### 6. 重啟並測試

```bash
openclaw gateway restart
openclaw agent --message "列出我的 Notion 待辦任務"
```

## 專案結構

```
openclaw-notion-starter/
├── README.md                  # English version
├── README_ZH.md               # 繁體中文版（本檔案）
├── setup-guide.md             # 詳細設定教學
├── workspace/
│   ├── AGENTS.md              # Agent 操作指引
│   ├── SOUL.md                # Agent 人格與價值觀
│   ├── USER.md                # 你的資訊（記得修改！）
│   ├── IDENTITY.md            # Agent 名稱與 Emoji
│   ├── TOOLS.md               # 工具筆記與 API 參考
│   ├── HEARTBEAT.md           # 週期性檢查設定
│   └── skills/
│       └── notion-task-manager/
│           └── SKILL.md       # Notion API 技能定義
└── .gitignore
```

## 擴充到多 Agent

本模板設計為單 Agent 使用，但已預設多 Agent 擴充能力：

### 新增第二個 Agent

```bash
openclaw agents add helper
```

### 共享 Notion 技能

```bash
# 複製到共享技能（所有 Agent 可用）
cp -r ~/.openclaw/workspace/skills/notion-task-manager ~/.openclaw/skills/

# 或複製到特定 Agent 的 workspace
cp -r ~/.openclaw/workspace/skills/notion-task-manager ~/.openclaw/workspace-helper/skills/
```

### 不同 Agent 使用不同資料庫

每個 Agent 可以在各自的 `TOOLS.md` 中設定不同的 Database ID，連接到不同的 Notion 資料庫。

詳細的多 Agent 設定請參閱 [OpenClaw Multi-Agent 文件](https://docs.openclaw.ai/concepts/multi-agent)。

## 客製化靈感

- 🌅 **晨間日報**：新增 Cron Job 自動產出每日任務摘要
- 📊 **週報回顧**：自動化每週進度報告
- 🤖 **看門狗 Agent**：第二個 Agent 專門監控任務截止日
- 📅 **行事曆整合**：連接 Google Calendar 進行排程

## 疑難排解

| 問題 | 解決方法 |
|------|---------|
| `401 Unauthorized` | 檢查 `~/.config/notion/api_key` 中的 API Key |
| `403 Forbidden` | 確認已將 Integration 連接到 Notion 頁面 |
| Agent 沒有回應 | 執行 `openclaw status` 和 `openclaw doctor` |
| 技能未載入 | 重啟 Gateway：`openclaw gateway restart` |

## 延伸學習

- [OpenClaw 官方文件](https://docs.openclaw.ai)
- [Notion API 參考](https://developers.notion.com)
- [OpenClaw Skills 指南](https://docs.openclaw.ai/tools/skills)
- [Multi-Agent 路由](https://docs.openclaw.ai/concepts/multi-agent)

## 授權

MIT
