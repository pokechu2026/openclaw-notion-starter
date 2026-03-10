---
name: notion-task-manager
description: Notion-based personal task manager — create, query, update, and organize tasks via Notion API.
homepage: https://developers.notion.com
metadata: {"openclaw":{"emoji":"🦞"}}
---

# notion-task-manager 🦞

使用 Notion API 管理個人任務。支援新增、查詢、更新任務及添加備註。

## Setup（首次使用請完成）

1. 前往 https://notion.so/my-integrations 建立一個 Integration
2. 複製 API Key（以 `ntn_` 或 `secret_` 開頭）
3. 儲存 API Key：

```bash
mkdir -p ~/.config/notion
echo "ntn_your_key_here" > ~/.config/notion/api_key
```

4. 在 Notion 中，將目標頁面或資料庫「Connect to」你的 Integration
5. 記下你的任務資料庫 ID（從 URL 複製，格式為 32 字元 UUID）

## Configuration

將你的任務資料庫 ID 記錄到 workspace 的 `TOOLS.md`：

```markdown
## Notion 任務板
- Database ID: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
- Data Source ID: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

> **Note:** Notion API v2025-09-03 中，databases 也稱為 data sources。
> - 建立頁面時使用 `database_id`（`parent: {"database_id": "..."}`）
> - 查詢資料時使用 `data_source_id`（`POST /v1/data_sources/{id}/query`）

## API Basics

所有請求都需要以下 headers：

```bash
NOTION_KEY=$(cat ~/.config/notion/api_key)
# 所有 curl 請求都要帶上：
# -H "Authorization: Bearer $NOTION_KEY"
# -H "Notion-Version: 2025-09-03"
# -H "Content-Type: application/json"
```

## 任務操作

### 新增任務

```bash
NOTION_KEY=$(cat ~/.config/notion/api_key)
curl -s -X POST "https://api.notion.com/v1/pages" \
  -H "Authorization: Bearer $NOTION_KEY" \
  -H "Notion-Version: 2025-09-03" \
  -H "Content-Type: application/json" \
  -d '{
    "parent": {"database_id": "YOUR_DATABASE_ID"},
    "properties": {
      "Name": {"title": [{"text": {"content": "任務標題"}}]},
      "Status": {"select": {"name": "📋 待辦"}},
      "Priority": {"select": {"name": "🟡 中"}},
      "Due Date": {"date": {"start": "2026-03-15"}}
    }
  }'
```

### 查詢所有待辦任務

```bash
NOTION_KEY=$(cat ~/.config/notion/api_key)
curl -s -X POST "https://api.notion.com/v1/data_sources/YOUR_DATA_SOURCE_ID/query" \
  -H "Authorization: Bearer $NOTION_KEY" \
  -H "Notion-Version: 2025-09-03" \
  -H "Content-Type: application/json" \
  -d '{
    "filter": {
      "property": "Status",
      "select": {"does_not_equal": "✅ 已完成"}
    },
    "sorts": [{"property": "Due Date", "direction": "ascending"}]
  }'
```

### 更新任務狀態

```bash
NOTION_KEY=$(cat ~/.config/notion/api_key)
curl -s -X PATCH "https://api.notion.com/v1/pages/PAGE_ID" \
  -H "Authorization: Bearer $NOTION_KEY" \
  -H "Notion-Version: 2025-09-03" \
  -H "Content-Type: application/json" \
  -d '{"properties": {"Status": {"select": {"name": "✅ 已完成"}}}}'
```

### 在任務頁面添加備註

```bash
NOTION_KEY=$(cat ~/.config/notion/api_key)
curl -s -X PATCH "https://api.notion.com/v1/blocks/PAGE_ID/children" \
  -H "Authorization: Bearer $NOTION_KEY" \
  -H "Notion-Version: 2025-09-03" \
  -H "Content-Type: application/json" \
  -d '{
    "children": [
      {
        "object": "block",
        "type": "paragraph",
        "paragraph": {
          "rich_text": [{"text": {"content": "這是一條備註"}}]
        }
      }
    ]
  }'
```

### 搜尋任務

```bash
NOTION_KEY=$(cat ~/.config/notion/api_key)
curl -s -X POST "https://api.notion.com/v1/search" \
  -H "Authorization: Bearer $NOTION_KEY" \
  -H "Notion-Version: 2025-09-03" \
  -H "Content-Type: application/json" \
  -d '{"query": "關鍵字"}'
```

## 建議的資料庫結構

建立 Notion 資料庫時，建議包含以下欄位：

| 欄位名稱 | 類型 | 選項 |
|----------|------|------|
| Name | Title | — |
| Status | Select | 📋 待辦 / 🔵 進行中 / ✅ 已完成 / 🔴 卡關 |
| Priority | Select | 🔴 高 / 🟡 中 / 🟢 低 |
| Due Date | Date | — |
| Category | Select | 🎓 學業 / 💼 工作 / 🏠 生活 / 📚 學習 |
| Notes | Rich Text | — |

### 一鍵建立資料庫

```bash
NOTION_KEY=$(cat ~/.config/notion/api_key)
curl -s -X POST "https://api.notion.com/v1/data_sources" \
  -H "Authorization: Bearer $NOTION_KEY" \
  -H "Notion-Version: 2025-09-03" \
  -H "Content-Type: application/json" \
  -d '{
    "parent": {"page_id": "YOUR_PAGE_ID"},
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

## Property Types 速查

| 類型 | JSON 格式 |
|------|----------|
| Title | `{"title": [{"text": {"content": "..."}}]}` |
| Rich Text | `{"rich_text": [{"text": {"content": "..."}}]}` |
| Select | `{"select": {"name": "Option"}}` |
| Multi-select | `{"multi_select": [{"name": "A"}, {"name": "B"}]}` |
| Date | `{"date": {"start": "2026-01-15"}}` |
| Checkbox | `{"checkbox": true}` |
| Number | `{"number": 42}` |
| URL | `{"url": "https://..."}` |

## 多 Agent 擴充指南

本技能設計為可在多 Agent 環境中複用：

1. **複製技能到新 Agent**：
   ```bash
   cp -r <main-workspace>/skills/notion-task-manager <new-workspace>/skills/
   ```

2. **共用技能**（所有 Agent 可用）：
   ```bash
   cp -r <main-workspace>/skills/notion-task-manager ~/.openclaw/skills/
   ```

3. **不同 Agent 使用不同資料庫**：
   - 在各 Agent 的 `TOOLS.md` 中記錄不同的 Database ID
   - 例如：Main Agent 追蹤「開發任務」，Helper Agent 追蹤「教學任務」

## Notes

- Page / Database ID 都是 UUID（帶或不帶連字號皆可）
- API 速率限制：平均約 3 requests/second
- 使用 `is_inline: true` 可將資料庫嵌入頁面中
