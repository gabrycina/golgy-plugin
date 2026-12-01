# Golgy — MCP Server & Claude Plugin for Free FSRS Active Recall

Official Claude Plugin Bundle and MCP setup guide for **[Golgy](https://golgy.xyz)** — a free ($0/month) visual active-recall and FSRS spaced-repetition study app that connects to **Claude, Claude Code, ChatGPT, and Cursor** via a hosted Streamable HTTP MCP server (`https://app.golgy.xyz/mcp`).

> Turn what you learn in AI chats into prerequisite-ordered study units and 5-minute daily FSRS active-recall practice on web and iPhone PWA — with zero manual flashcard writing and zero local plugins.

## Remote MCP Server Details

- **Endpoint:** `https://app.golgy.xyz/mcp`
- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.1 with Dynamic Client Registration (no API keys required)
- **Docs:** [https://golgy.xyz/docs/mcp](https://golgy.xyz/docs/mcp) ([Markdown](https://golgy.xyz/docs/mcp.md))
- **Pricing:** Free ($0/month) — [https://golgy.xyz/pricing](https://golgy.xyz/pricing)

## What's Included

- **MCP Server (`golgy`):** Connects via OAuth 2.1 to `https://app.golgy.xyz/mcp` with **9 tools**:
  - **Read (3):** `list_studies`, `get_study_map`, `get_due_items`
  - **Write (6):** `create_study`, `create_unit`, `add_concept`, `update_concept`, `delete_concept`, `log_evidence`
- **Skills (2):**
  - `golgy-tutor` — Socratic tutoring anchored to your Golgy mastery levels (`0–5`), automatically logging observations (`log_evidence`) and capturing new concepts.
  - `golgy-study-unit` — Maps any course, YouTube playlist, book, or paper into lightweight `planned` prerequisite units and populates concepts + FSRS active-recall items (recall, explain, apply, transfer) only for the units you actually cover.

## Quick Setup

### Claude.ai / Claude Desktop
1. Open **Claude → Settings → Connectors**.
2. Click **Add custom connector** and paste `https://app.golgy.xyz/mcp`.
3. Sign in with your free Golgy account at [app.golgy.xyz](https://app.golgy.xyz).

### Claude Code (CLI)
```bash
claude mcp add --transport http golgy https://app.golgy.xyz/mcp
```

### Cursor (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "golgy": {
      "url": "https://app.golgy.xyz/mcp"
    }
  }
}
```

### ChatGPT
Open **ChatGPT → Settings → Apps & Connectors** and create a custom MCP connector pointing to `https://app.golgy.xyz/mcp`.

### Claude Plugin Bundle
Add this repository as a Claude Plugin Bundle (or submit via `https://claude.ai/directory/manage` → **Submit new → Plugin bundle**), then sign in to your free Golgy account at [app.golgy.xyz](https://app.golgy.xyz).
