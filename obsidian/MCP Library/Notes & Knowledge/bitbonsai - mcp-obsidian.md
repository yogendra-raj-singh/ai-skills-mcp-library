---
type: mcp
category: Notes & Knowledge
name: bitbonsai/mcp-obsidian
repo: bitbonsai/mcp-obsidian
official: false
source: https://github.com/bitbonsai/mcp-obsidian
tags: [mcp, notes-knowledge]
---

# bitbonsai/mcp-obsidian

> [!info] Small context
> Safe read/write access to Obsidian vaults: search, batch operations, tag management and frontmatter handling.

- **Category:** [[00 - Notes & Knowledge Index]]
- **Source:** [bitbonsai/mcp-obsidian](https://github.com/bitbonsai/mcp-obsidian)
- **Official / reference server:** —
- **Listed under:** Knowledge & Memory

## What it does
Safe read/write access to Obsidian vaults: search, batch operations, tag management and frontmatter handling.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "bitbonsai - mcp-obsidian": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
