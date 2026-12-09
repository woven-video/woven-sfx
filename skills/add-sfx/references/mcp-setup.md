# MCP setup

The `add-sfx` skill teaches the workflow, but skill installation alone does not configure an MCP server. Connect the hosted Woven SFX connector below (recommended), or use the local stdio server for offline free-only catalog access.

## Option 1 (Recommended): Hosted Woven SFX Connector (`https://mcp.woven.video/sfx`)

Gives your agent all 35 free CC0 sound effects (`search_sfx`) **plus** custom AI sound effect generation (`quote_sfx`, `generate_sfx`, `list_my_sfx`) paid from your Woven balance (`$0.05` up to 5s, `+$0.01/s` up to 30s — no Woven subscription required). Sign in with your Woven account during OAuth setup.

### Claude (Web & Desktop)

Open **Settings → Connectors → Add custom connector** and enter:

- **Name:** `Woven SFX`
- **Remote MCP server URL:** `https://mcp.woven.video/sfx`

Complete the Woven OAuth prompt when prompted.

### ChatGPT

Open **Settings → Apps & Connectors → Create** (Developer mode) and enter:

- **MCP Server URL:** `https://mcp.woven.video/sfx`
- **Authentication:** OAuth

### Claude Code

Run once in your terminal:

```bash
claude mcp add --transport http woven-sfx https://mcp.woven.video/sfx
```

Then run `/mcp` in Claude Code to complete OAuth sign-in.

### Codex

Add to `~/.codex/config.toml`:

```toml
[mcp_servers.woven_sfx]
url = "https://mcp.woven.video/sfx"
```

Restart Codex and sign in when prompted.

### Cursor

Add to `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project):

```json
{
  "mcpServers": {
    "woven-sfx": {
      "url": "https://mcp.woven.video/sfx"
    }
  }
}
```

Restart Cursor and complete OAuth sign-in.

### Verify Hosted Tools

Confirm `search_sfx`, `quote_sfx`, `generate_sfx`, and `list_my_sfx` appear in your agent's tool list. Full agent guide: `https://www.woven.video/sfx/agents.md`.

---

## Option 2 (Offline / No Sign-in): Local stdio MCP (`woven-sfx-mcp`)

Free CC0 catalog only (`sfx_search`, `sfx_pull`, `sfx_list_installed`). No Woven account required; requires Node.js (`npx`).

### Cursor

Add to `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project):

```json
{
  "mcpServers": {
    "woven-sfx": {
      "command": "npx",
      "args": ["-y", "woven-sfx-mcp"]
    }
  }
}
```

Merge into existing `mcpServers` if the file already has other servers. Restart Cursor.

### Claude Code

Add to `.mcp.json` in your project root (merge if the file exists):

```json
{
  "mcpServers": {
    "woven-sfx": {
      "command": "npx",
      "args": ["-y", "woven-sfx-mcp"]
    }
  }
}
```

Restart Claude Code in that project.

### Claude Desktop

Open **Settings → Developer → MCP** and add a custom server:

```json
{
  "command": "npx",
  "args": ["-y", "woven-sfx-mcp"]
}
```

Restart Claude Desktop.

### Optional: pin local library path

Override where `.wav` files are cached locally:

```json
{
  "mcpServers": {
    "woven-sfx": {
      "command": "npx",
      "args": ["-y", "woven-sfx-mcp"],
      "env": {
        "WOVEN_SFX_LIBRARY": "assets/sfx"
      }
    }
  }
}
```

Or set `sfx-library` in `.claude/project.md`:

```yaml
sfx-library: assets/sfx/
```

### Local path resolution order

1. `WOVEN_SFX_LIBRARY` env var
2. `sfx-library` in nearest `.claude/project.md`
3. `./sounds/sfx/` under cwd

## Public Catalog & Guides

- Studio & browser catalog: `https://www.woven.video/sfx`
- Agent guide (Markdown): `https://www.woven.video/sfx/agents.md`
- Public catalog JSON: `https://www.woven.video/sfx/catalog.json`
