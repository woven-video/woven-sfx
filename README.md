# Woven SFX

Sound effects studio, open CC0 catalog, and MCP connector for video editing workflows and AI agents — by [Woven](https://www.woven.video).

**Studio & Catalog:** [www.woven.video/sfx](https://www.woven.video/sfx) · **Hosted MCP:** `https://mcp.woven.video/sfx` · **Agent Guide:** [www.woven.video/sfx/agents.md](https://www.woven.video/sfx/agents.md) · **Skill:** [skills.sh/woven-video/skills/add-sfx](https://skills.sh/woven-video/skills/add-sfx)

## What Woven SFX includes

- **35 free CC0 `.wav` sound effects:** Whooshes, clicks, camera shutters, dings, impacts, pops, glitches, applause, gasps, and typing — free for any commercial or personal video, no account required.
- **Custom AI sound effect studio:** Generate any custom sound effect in your browser at [www.woven.video/sfx](https://www.woven.video/sfx) or through your AI app (`$0.05` up to 5 seconds, `+$0.01/s` up to 30 seconds, paid from your Woven balance — no subscription required).
- **Hosted OAuth MCP connector (`https://mcp.woven.video/sfx`):** Works in Claude, ChatGPT, Claude Code, Codex, and Cursor with `search_sfx` (free), `quote_sfx`, `generate_sfx`, and `list_my_sfx`, plus an inline waveform player in chat apps.
- **Open-source local stdio fallback (`woven-sfx-mcp`):** Offline/no-sign-in MCP server (`npx -y woven-sfx-mcp`) for searching and caching the 35 CC0 catalog `.wav` files directly into `./sounds/sfx/`.

## Quick start (Hosted MCP + Skill)

### 1. Connect the hosted MCP server

Add `https://mcp.woven.video/sfx` to your AI app (see [skills/add-sfx/references/mcp-setup.md](skills/add-sfx/references/mcp-setup.md) for Claude, ChatGPT, Codex, and Cursor):

```bash
claude mcp add --transport http woven-sfx https://mcp.woven.video/sfx
```

Tools available once connected:

```js
search_sfx({ query: "camera shutter", limit: 5 })             // Free CC0 catalog
quote_sfx({ duration_seconds: 2 })                            // Check exact price & balance
generate_sfx({ prompt: "crisp wooden desk knock", duration_seconds: 1 }) // Custom AI SFX
list_my_sfx({ limit: 20 })                                    // Reuse generated sounds
```

### 2. Install the `add-sfx` agent skill

```bash
npx skills add woven-video/skills --skill add-sfx
```

For a non-interactive install, add `--agent codex -y`, `--agent claude-code -y`, or `--agent cursor -y`.

## Offline / No-Sign-In Fallback (Local stdio `woven-sfx-mcp`)

If you only need the 35 free CC0 `.wav` files with no account:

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

Then search and pull sounds into `./sounds/sfx/` (or wherever `WOVEN_SFX_LIBRARY` / `.claude/project.md` points):

```js
sfx_search({ query: "camera shutter", limit: 5 })
sfx_pull({ id: "camera-shutter-release" })
```

Or pull the entire CC0 library locally in one command:

```bash
cd your-reel-project
bash ./.agents/skills/add-sfx/scripts/pull-library.sh
```

**One-shot script:** `curl -fsSL https://www.woven.video/sfx/install.sh | bash`

## Repository layout

```
woven-sfx/
├── skills/
│   └── add-sfx/      # Skill source — synced to woven-video/skills and woven-video/public/sfx/skill.md
├── packages/
│   ├── core/         # Catalog search and pull helpers
│   └── mcp/          # Local stdio MCP server (woven-sfx-mcp)
├── catalog/          # Open CC0 sound metadata (JSON)
├── sounds/           # Source CC0 .wav files (served from https://assets.sfx.woven.video/sfx/*)
├── apps/web/public/  # Synced catalog.json, peaks/*.json, skill.md, install.sh
└── scripts/          # Build catalog, generate peaks, sync skill
```

> **Note:** The web studio at `https://www.woven.video/sfx` is now hosted natively in `woven-video` and syncs the 35 CC0 catalog items, peaks, `skill.md`, and `install.sh` from this repository.

## Development

```bash
pnpm install
pnpm build
pnpm test
pnpm sync:skill        # copy SKILL.md -> apps/web/public/skill.md
pnpm sync:skills-repo  # copy skill -> ../woven-video-skills for skills.sh
pnpm build:catalog     # rebuild catalog.json from catalog/ + sounds/
pnpm generate:peaks    # regenerate apps/web/public/peaks/*.json
pnpm update:durations
```

## License

- Code: [MIT](LICENSE)
- Catalog sounds: [CC0 1.0](SOUNDS_LICENSE)
