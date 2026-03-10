# TOOLS.md - 工具筆記

## Notion API

- API Key 儲存位置：`~/.config/notion/api_key`
- Notion Version：`2025-09-03`
- 任務資料庫 ID：`[在 setup-guide 完成後填入]`

## 常用指令備忘

```bash
# 讀取 API Key
NOTION_KEY=$(cat ~/.config/notion/api_key)

# 搜尋頁面
curl -X POST "https://api.notion.com/v1/search" \
  -H "Authorization: Bearer $NOTION_KEY" \
  -H "Notion-Version: 2025-09-03" \
  -H "Content-Type: application/json" \
  -d '{"query": "關鍵字"}'
```
