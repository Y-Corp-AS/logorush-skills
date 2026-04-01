---
name: logorush
description: |
  Generate AI logos, manage brand assets, and export production-ready icon packs using LogoRush.
  Use when the user wants to create logos, generate icons, convert image formats, or export
  platform-specific icon bundles (PWA, Chrome Extension, iOS, Android).
---

# LogoRush

Generate AI-powered logos and export production-ready icon systems via the LogoRush MCP server.

## Auto-Setup

When this skill is invoked, **before doing anything else**, check if the LogoRush MCP server is already connected by looking for it in the available tools. If tools like `list-projects`, `generate-logo`, or `create-project` from an `logorush` MCP server are available, skip setup and proceed directly to the user's request.

If the LogoRush MCP tools are NOT available, run the setup automatically:

1. Tell the user: "I need to connect to LogoRush first. I'll set up the MCP server."
2. Ask the user for their LogoRush API key. Tell them they can get one at https://logoru.sh/mcp
3. Once they provide the key (it starts with `ib_`), run this command:

```bash
claude mcp add --transport http logorush https://mcp.logoru.sh/mcp --header "Authorization: Bearer <THEIR_API_KEY>"
```

4. Confirm the connection is set up and proceed with their original request.

## Available Tools

Once connected, the following MCP tools are available:

### Project Management
- **list-projects** — List all brand projects
- **get-project** `{ projectId }` — Get project details with all assets
- **create-project** `{ name, description?, tags? }` — Create a new brand project

### Logo Generation
- **generate-logo** `{ projectId, prompt, provider? }` — Generate an AI logo from a text description
  - **Providers**: `nano-banana-2` (default, fast), `nano-banana-pro` (Gemini, best quality), `flux-pro`, `flux-dev`, `flux-schnell`

### Asset Operations
- **upload-asset** `{ projectId, name, fileName, fileBase64, kind? }` — Upload an image
- **convert-asset** `{ projectId, assetId, targetFormat }` — Convert between `svg`, `png`, `webp`, `ico`
- **download-asset** `{ projectId, assetId }` — Download asset data
- **delete-asset** `{ projectId, assetId }` — Delete an asset

### Export
- **export-size-pack** `{ projectId, assetId, preset?, sizes?, format? }` — Generate multi-size ZIP
  - **Presets**: `chrome-extension` (16-128px), `framer-favicon` (16-180px), `pwa-icons` (72-512px), `mobile-app` (20-1024px)
  - Or provide custom `sizes` array

### Account
- **get-plan-status** — Check plan limits and current usage

## Example Workflows

### Generate a logo and export for PWA
```
1. create-project { name: "Acme Corp", tags: ["saas"] }
2. generate-logo { projectId: "...", prompt: "minimal geometric logo, blue and white, abstract letter A" }
3. convert-asset { projectId: "...", assetId: "...", targetFormat: "svg" }
4. export-size-pack { projectId: "...", assetId: "...", preset: "pwa-icons" }
```

### Create a Chrome Extension icon set
```
1. generate-logo { projectId: "...", prompt: "simple flat icon, shield with checkmark, monochrome" }
2. export-size-pack { projectId: "...", assetId: "...", preset: "chrome-extension" }
```

### Upload existing logo and generate all formats
```
1. upload-asset { projectId: "...", name: "Main Logo", fileName: "logo.svg", fileBase64: "..." }
2. convert-asset { projectId: "...", assetId: "...", targetFormat: "png" }
3. convert-asset { projectId: "...", assetId: "...", targetFormat: "ico" }
4. export-size-pack { projectId: "...", assetId: "...", preset: "mobile-app" }
```

## Best Practices

- Always check `list-projects` first to see if the user already has a project to work with, rather than creating a new one unnecessarily.
- When generating logos, use `nano-banana-pro` (Gemini) for best quality unless the user requests speed.
- After generating a logo, offer to convert it to SVG for scalability and export a size pack for their target platform.
- Use descriptive project names and tags — it helps users organize their brand assets.
