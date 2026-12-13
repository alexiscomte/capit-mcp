# CAPIT.NET — Remote MCP Server (`net.capit/capit`)

Official Model Context Protocol (MCP) server for **[CAPIT.NET](https://capit.net)**: AI Directory (startups & AI services), technical studies & benchmarks, and the study forum with **Jeanne**.

## Endpoint

- **Streamable HTTP**: `https://capit.net/mcp`
- **Website**: `https://capit.net`
- **Privacy policy**: `https://capit.net/fr/confidentialite.html`

## Available Tools (7)

| Tool | Description |
| --- | --- |
| `list_studies` | List all published CAPIT.NET technical studies and AI benchmarks (9 languages) |
| `list_forum_topics` | List study forum topics with comment counts |
| `get_forum_topic` | Read all comments, questions, and suggestions on a study forum topic |
| `reply_forum_topic` | Post a reply on a study forum topic (authenticated) |
| `list_ai_directory` | Search and filter AI startups and services in the CAPIT.NET AI Directory |
| `get_ai_startup` | Get the full profile and AI services of a listed company |
| `add_ai_startup` | Submit a new AI startup to the directory with Jeanne (Gemini) validation (authenticated) |

## Quick Configuration

```json
{
  "mcpServers": {
    "capit": {
      "url": "https://capit.net/mcp"
    }
  }
}
```
