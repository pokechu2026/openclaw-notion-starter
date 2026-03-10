# 🦞 OpenClaw × Notion Starter Kit

> A ready-to-use template for building your personal AI-powered task management system with [OpenClaw](https://openclaw.ai) and [Notion](https://notion.so).

## What is this?

This starter kit gives you a complete, pre-configured OpenClaw Agent workspace that integrates with Notion for task management. Clone this repo, follow the setup guide, and you'll have an AI assistant (codename: **Lobster 🦞**) that can:

- ✅ **Create tasks** in your Notion database
- 📋 **Query and list** pending tasks
- 🔄 **Update task status** (To-Do → In Progress → Done)
- 📝 **Add notes** to task pages
- 🔍 **Search** across your Notion workspace
- 💓 **Proactively check** and remind you about upcoming deadlines via Heartbeat

## Prerequisites

- [OpenClaw](https://openclaw.ai) installed and running (Gateway active)
- A [Notion](https://notion.so) account
- Terminal access (macOS / Linux)

## Quick Start

### 1. Clone this repo

```bash
git clone https://github.com/YOUR_USERNAME/openclaw-notion-starter.git
cd openclaw-notion-starter
```

### 2. Set up Notion API

1. Go to https://notion.so/my-integrations
2. Click **"+ New integration"** → name it `Lobster Task Manager`
3. Copy the **Internal Integration Secret** (starts with `ntn_`)
4. Store the API key:

```bash
mkdir -p ~/.config/notion
echo "ntn_YOUR_KEY_HERE" > ~/.config/notion/api_key
chmod 600 ~/.config/notion/api_key
```

### 3. Create a task database in Notion

Create a new page in Notion, then add a database with these columns:

| Column | Type | Options |
|--------|------|---------|
| Name | Title | — |
| Status | Select | 📋 待辦 / 🔵 進行中 / ✅ 已完成 / 🔴 卡關 |
| Priority | Select | 🔴 高 / 🟡 中 / 🟢 低 |
| Due Date | Date | — |
| Category | Select | 🎓 學業 / 💼 工作 / 🏠 生活 / 📚 學習 |
| Notes | Rich Text | — |

> **Important:** Click **"•••" → "Connect to" → select your integration** to grant API access.

### 4. Copy workspace to OpenClaw

```bash
cp -r workspace/* ~/.openclaw/workspace/
```

### 5. Personalize your agent

Edit these files in `~/.openclaw/workspace/`:

- **`USER.md`** — Your name, timezone, preferences
- **`TOOLS.md`** — Paste your Notion database ID
- **`SOUL.md`** — Customize personality (optional)

### 6. Restart and test

```bash
openclaw gateway restart
openclaw agent --message "List my Notion tasks"
```

## Project Structure

```
openclaw-notion-starter/
├── README.md                  # This file (English)
├── README_ZH.md               # 繁體中文版
├── setup-guide.md             # Detailed step-by-step setup guide
├── workspace/
│   ├── AGENTS.md              # Agent operating instructions
│   ├── SOUL.md                # Agent personality & values
│   ├── USER.md                # Your info (customize this!)
│   ├── IDENTITY.md            # Agent name & emoji
│   ├── TOOLS.md               # Tool notes & API references
│   ├── HEARTBEAT.md           # Periodic check configuration
│   └── skills/
│       └── notion-task-manager/
│           └── SKILL.md       # Notion API skill definition
└── .gitignore
```

## Extending to Multi-Agent

This template is designed for single-agent use but built for future multi-agent expansion:

### Adding a second agent

```bash
openclaw agents add helper
```

### Sharing the Notion skill

```bash
# Copy to shared skills (available to ALL agents)
cp -r ~/.openclaw/workspace/skills/notion-task-manager ~/.openclaw/skills/

# Or copy to a specific agent's workspace
cp -r ~/.openclaw/workspace/skills/notion-task-manager ~/.openclaw/workspace-helper/skills/
```

### Different databases per agent

Each agent can target a different Notion database by configuring its own `TOOLS.md` with a unique Database ID.

For detailed multi-agent setup, see the [OpenClaw Multi-Agent docs](https://docs.openclaw.ai/concepts/multi-agent).

## Customization Ideas

- 🌅 **Morning Briefing**: Add a cron job for daily task summaries
- 📊 **Weekly Review**: Automated weekly progress reports
- 🤖 **Watchdog Agent**: A second agent that monitors task deadlines
- 📅 **Calendar Integration**: Connect Google Calendar for scheduling

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `401 Unauthorized` | Check your API key in `~/.config/notion/api_key` |
| `403 Forbidden` | Connect the integration to your Notion page |
| Agent doesn't respond | Run `openclaw status` and `openclaw doctor` |
| Skill not loading | Restart gateway: `openclaw gateway restart` |

## Learn More

- [OpenClaw Documentation](https://docs.openclaw.ai)
- [Notion API Reference](https://developers.notion.com)
- [OpenClaw Skills Guide](https://docs.openclaw.ai/tools/skills)
- [Multi-Agent Routing](https://docs.openclaw.ai/concepts/multi-agent)

## License

MIT
