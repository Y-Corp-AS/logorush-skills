<p align="center">
  <img src="assets/logo.png" alt="LogoRush" width="120" />
</p>

# LogoRush — AI Coding Agent Skill

Generate AI logos, manage brand assets, and export production-ready icon packs — from any AI coding agent that supports skills.

Describe a logo, remix variations until it feels right, and ship platform-ready icons without leaving your editor.

## Prerequisites

- An AI coding agent with skill support (Claude Code, Codex, etc.)
- A [LogoRush](https://logoru.sh) account with an **active plan**
- An **API key** — generate one from [logoru.sh/mcp](https://logoru.sh/mcp)

## Quick Start

**1. Install the skill**

```bash
npx skills add YCorp/logorush
```

**2. Use it**

Invoke the skill in your agent (e.g. type `/logorush` in Claude Code). It will ask for your API key and connect the MCP server automatically.

Then just ask naturally:

> "Generate a minimal logo for my project and export it as a Chrome Extension icon pack"

## Manual MCP Setup

If your agent doesn't support skills, or you prefer to connect the MCP server yourself:

### Claude Code

```bash
claude mcp add --transport http logorush https://mcp.logoru.sh/mcp \
  --header "Authorization: Bearer ib_your_api_key"
```

### Cursor, Windsurf & other MCP clients

Add this to your editor's MCP config (`.cursor/mcp.json` or similar):

```json
{
  "mcpServers": {
    "logorush": {
      "url": "https://mcp.logoru.sh/mcp",
      "headers": {
        "Authorization": "Bearer ib_your_api_key"
      }
    }
  }
}
```

## Available Tools

10 MCP tools available once connected. Your AI agent picks the right one automatically.

| Tool | Description |
|------|-------------|
| `create-project` | Create a brand project |
| `list-projects` | List all projects |
| `get-project` | Get project details & assets |
| `generate-logo` | AI logo from a text prompt |
| `upload-asset` | Upload an existing image |
| `convert-asset` | Convert between SVG, PNG, WebP, ICO |
| `download-asset` | Download asset data |
| `delete-asset` | Delete an asset |
| `export-size-pack` | Multi-size ZIP (PWA, Chrome Extension, mobile, favicon presets) |
| `get-plan-status` | Check plan limits & usage |

## Example Workflows

**Generate a logo and export for PWA:**

> "Create a project called Acme Corp, generate a minimal geometric logo in blue and white, then export as a PWA icon pack"

**Create a Chrome Extension icon set:**

> "Generate a simple flat shield icon and export it with the chrome-extension preset"

**Upload an existing logo and convert formats:**

> "Upload my logo.svg, convert it to PNG and ICO, then export a mobile app size pack"

## Links

- [LogoRush](https://logoru.sh) — sign up & manage projects
- [Get an API key](https://logoru.sh/mcp) — required to connect
- [MCP Docs](https://modelcontextprotocol.io) — learn about the Model Context Protocol
