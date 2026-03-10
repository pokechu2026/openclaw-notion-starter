# 設定教學 — OpenClaw × Notion 完整設定指南

本文件將帶你從零開始，完成 OpenClaw Agent 與 Notion 任務管理系統的整合。

---

## 目錄

1. [Step 1: 建立 Notion Integration](#step-1-建立-notion-integration)
2. [Step 2: 取得 API Key](#step-2-取得-api-key)
3. [Step 3: 建立任務資料庫](#step-3-建立任務資料庫)
4. [Step 4: 取得 Page ID 與 Database ID](#step-4-取得-page-id-與-database-id)
5. [Step 5: 連接 Integration 到頁面](#step-5-連接-integration-到頁面)
6. [Step 6: 設定 OpenClaw Agent](#step-6-設定-openclaw-agent)
7. [Step 7: 驗證連線](#step-7-驗證連線)
8. [Step 8: 開始使用](#step-8-開始使用)

---

## Step 1: 建立 Notion Integration

1. 開啟 https://notion.so/my-integrations
2. 點擊 **「+ New integration」**
3. 填寫基本資訊：
   - **Name:** `Lobster Task Manager`（或你喜歡的名字）
   - **Associated workspace:** 選擇你的 Notion workspace
   - **Type:** Internal
4. 點擊 **「Submit」**

> 💡 **小技巧**：建議將 Integration 命名與 Agent 名稱相關，方便日後辨識。

---

## Step 2: 取得 API Key

1. 在 Integration 設定頁面，找到 **「Internal Integration Secret」**
2. 點擊 **「Show」** 然後 **「Copy」**
3. 這個 Key 會以 `ntn_` 或 `secret_` 開頭

⚠️ **保管好你的 API Key！** 不要將它提交到公開的 Git repo。

### 儲存 API Key

在你的終端機中執行（Mac / Linux）：

```bash
mkdir -p ~/.config/notion
echo "ntn_你的API_KEY" > ~/.config/notion/api_key
chmod 600 ~/.config/notion/api_key
```

### 驗證儲存

```bash
cat ~/.config/notion/api_key
# 應該看到你的 API Key
```

---

## Step 3: 建立任務資料庫

### 方法 A：在 Notion 中手動建立

1. 在 Notion 中開一個新頁面（例如「🦞 我的任務板」）
2. 輸入 `/database` → 選擇 **「Database - Full page」** 或 **「Database - Inline」**
3. 新增以下欄位：

| 欄位名稱 | 類型 | 選項 |
|----------|------|------|
| Name | Title | （預設已有） |
| Status | Select | 📋 待辦 / 🔵 進行中 / ✅ 已完成 / 🔴 卡關 |
| Priority | Select | 🔴 高 / 🟡 中 / 🟢 低 |
| Due Date | Date | — |
| Category | Select | 🎓 學業 / 💼 工作 / 🏠 生活 / 📚 學習 |
| Notes | Rich Text | — |

### 方法 B：使用 API 一鍵建立

先準備一個 Notion 頁面的 Page ID（下一步教你怎麼找），然後：

```bash
NOTION_KEY=$(cat ~/.config/notion/api_key)
curl -s -X POST "https://api.notion.com/v1/data_sources" \
  -H "Authorization: Bearer $NOTION_KEY" \
  -H "Notion-Version: 2025-09-03" \
  -H "Content-Type: application/json" \
  -d '{
    "parent": {"page_id": "你的PAGE_ID"},
    "title": [{"text": {"content": "🦞 Lobster Task Board"}}],
    "properties": {
      "Name": {"title": {}},
      "Status": {"select": {"options": [
        {"name": "📋 待辦", "color": "default"},
        {"name": "🔵 進行中", "color": "blue"},
        {"name": "✅ 已完成", "color": "green"},
        {"name": "🔴 卡關", "color": "red"}
      ]}},
      "Priority": {"select": {"options": [
        {"name": "🔴 高", "color": "red"},
        {"name": "🟡 中", "color": "yellow"},
        {"name": "🟢 低", "color": "green"}
      ]}},
      "Due Date": {"date": {}},
      "Category": {"select": {"options": [
        {"name": "🎓 學業"},
        {"name": "💼 工作"},
        {"name": "🏠 生活"},
        {"name": "📚 學習"}
      ]}},
      "Notes": {"rich_text": {}}
    }
  }'
```

---

## Step 4: 取得 Page ID 與 Database ID

### 從 Notion URL 取得 ID

Notion 的每個頁面和資料庫都有一個唯一 ID，藏在 URL 中：

```
https://www.notion.so/My-Page-Title-abcdef1234567890abcdef1234567890
                                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                                     這就是 Page ID（32 字元）
```

格式化為 UUID：`abcdef12-3456-7890-abcd-ef1234567890`

> 💡 直接使用 32 字元（不帶連字號）也可以。

### 使用 API 搜尋 ID

```bash
NOTION_KEY=$(cat ~/.config/notion/api_key)
curl -s -X POST "https://api.notion.com/v1/search" \
  -H "Authorization: Bearer $NOTION_KEY" \
  -H "Notion-Version: 2025-09-03" \
  -H "Content-Type: application/json" \
  -d '{"query": "Lobster Task Board"}' | python3 -m json.tool
```

在回傳結果中找到：
- `"id"` — 這就是你需要的 ID
- `"object": "database"` 或 `"object": "data_source"` 表示是資料庫

### 兩種 ID 的差異（重要！）

Notion API v2025-09-03 中，每個資料庫有兩個 ID：

| ID 類型 | 用途 | 範例 API |
|---------|------|----------|
| `database_id` | 建立新頁面時使用 | `POST /v1/pages` 的 `parent` |
| `data_source_id` | 查詢資料時使用 | `POST /v1/data_sources/{id}/query` |

---

## Step 5: 連接 Integration 到頁面

**這是最容易忘記的步驟！** 沒有連接，API 會回傳權限錯誤。

1. 開啟你的任務資料庫頁面
2. 點擊右上角的 **「•••」** 選單
3. 找到 **「Connections」** 區塊
4. 點擊 **「Connect to」**
5. 搜尋並選擇你在 Step 1 建立的 Integration（如 `Lobster Task Manager`）
6. 確認 **「Confirm」**

> ⚠️ 如果資料庫在某個父頁面下，你也需要對父頁面做同樣的連接操作。

---

## Step 6: 設定 OpenClaw Agent

### 6-1：複製 workspace 檔案

將本專案的 `workspace/` 目錄內容複製到你的 OpenClaw workspace：

```bash
# 假設你的 OpenClaw workspace 在預設位置
cp -r workspace/* ~/.openclaw/workspace/
```

或者，如果你在 Docker 環境中：

```bash
cp -r workspace/* ~/OpenClaw_Docker/config/workspace/
```

### 6-2：更新 TOOLS.md

打開 `TOOLS.md`，填入你的資料庫 ID：

```markdown
## Notion 任務板
- Database ID: 你的_database_id
- Data Source ID: 你的_data_source_id
```

### 6-3：個人化 Workspace 檔案

- **USER.md** — 填入你的名字、時區和偏好
- **SOUL.md** — 可自由調整人格與風格（或保持預設）
- **IDENTITY.md** — 修改 Agent 名稱和 Emoji（或保持 🦞）

### 6-4：重啟 Gateway

```bash
openclaw gateway restart
```

---

## Step 7: 驗證連線

### 測試 API 連線

```bash
NOTION_KEY=$(cat ~/.config/notion/api_key)
curl -s -X POST "https://api.notion.com/v1/search" \
  -H "Authorization: Bearer $NOTION_KEY" \
  -H "Notion-Version: 2025-09-03" \
  -H "Content-Type: application/json" \
  -d '{"query": "Lobster"}' | python3 -m json.tool
```

如果看到你的資料庫資訊，表示連線成功 ✅

### 測試新增任務

```bash
NOTION_KEY=$(cat ~/.config/notion/api_key)
curl -s -X POST "https://api.notion.com/v1/pages" \
  -H "Authorization: Bearer $NOTION_KEY" \
  -H "Notion-Version: 2025-09-03" \
  -H "Content-Type: application/json" \
  -d '{
    "parent": {"database_id": "你的_DATABASE_ID"},
    "properties": {
      "Name": {"title": [{"text": {"content": "✅ 測試任務 — 可刪除"}}]},
      "Status": {"select": {"name": "📋 待辦"}}
    }
  }'
```

### 測試 Agent 對話

```bash
openclaw agent --message "查看我的 Notion 待辦任務"
```

---

## Step 8: 開始使用

設定完成！你可以透過以下方式與 Agent 互動：

### 日常用語範例

| 你說 | Agent 做 |
|------|---------|
| 「幫我新增任務：完成 AI 作業，截止 3/20」 | 在 Notion 建立新任務 |
| 「查看我的待辦事項」 | 查詢並列出未完成任務 |
| 「把 XX 任務標記為完成」 | 更新任務狀態 |
| 「這週有哪些到期的任務？」 | 篩選本週到期任務 |
| 「在 XX 任務加上備註：需要準備簡報」 | 在任務頁面添加 block |

---

## 常見問題

### Q: API 回傳 401 Unauthorized？
A: 確認 `~/.config/notion/api_key` 中的 Key 正確，且以 `ntn_` 開頭。

### Q: API 回傳 403 Forbidden？
A: 確認已完成 Step 5（Connect to Integration）。

### Q: 找不到資料庫？
A: 用 Search API 搜尋，確認 Integration 有存取權限。

### Q: 如何修改資料庫欄位？
A: Notion API 目前不支援修改資料庫 schema，需從 Notion UI 操作。

---

> **恭喜！** 你現在擁有一個由 AI Agent 驅動的個人任務管理系統 🦞
