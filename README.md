# LogoRush Skills

Claude Code skills for [LogoRush](https://logoru.sh).

## Available Skills

### logorush

Generate AI logos, manage brand assets, and export production-ready icon packs — all from Claude Code or any MCP-compatible agent.

## Installation

```bash
npx skills add https://github.com/YCorp/logorush-skills --skill logorush
```

## Setup

1. Sign up at [logoru.sh](https://logoru.sh) and activate a plan
2. Generate an API key from the [MCP page](https://logoru.sh/mcp)
3. Install the skill and invoke `/logorush` — it will guide you through connecting the MCP server

Or connect the MCP server manually:

```bash
claude mcp add --transport http logorush https://mcp.logoru.sh/mcp \
  --header "Authorization: Bearer ib_your_key"
```
