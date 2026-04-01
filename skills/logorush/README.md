# LogoRush Skill

Generate AI-powered logos and export production-ready icon systems via the LogoRush MCP server.

## Structure

- `SKILL.md` — Skill definition and entry point
- `metadata.json` — Version, organization, and references
- `README.md` — This file

## How It Works

When invoked, the skill checks if the LogoRush MCP server is already connected. If not, it walks the user through setup:

1. Prompts for a LogoRush API key (from [logoru.sh/mcp](https://logoru.sh/mcp))
2. Connects the MCP server automatically
3. Exposes 10 tools for logo generation, asset management, and export

## Available Tools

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
| `export-size-pack` | Multi-size ZIP with platform presets |
| `get-plan-status` | Check plan limits & usage |

## Export Presets

- `chrome-extension` — 16-128px
- `framer-favicon` — 16-180px
- `pwa-icons` — 72-512px
- `mobile-app` — 20-1024px

## Logo Providers

- `nano-banana-2` — Default, fast
- `nano-banana-pro` — Best quality (Gemini)
- `flux-pro`, `flux-dev`, `flux-schnell`
