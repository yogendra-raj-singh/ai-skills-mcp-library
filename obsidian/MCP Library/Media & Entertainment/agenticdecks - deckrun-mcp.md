---
type: mcp
category: Media & Entertainment
name: agenticdecks/deckrun-mcp
repo: agenticdecks/deckrun-mcp
official: false
source: https://github.com/agenticdecks/deckrun-mcp
tags: [mcp, media-entertainment]
---

# agenticdecks/deckrun-mcp

> [!info] Small context
> Generate presentation PDFs, narrated videos and MP3 audio from Markdown.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [agenticdecks/deckrun-mcp](https://github.com/agenticdecks/deckrun-mcp)
- **Official / reference server:** —
- **Listed under:** Multimedia Process

## What it does
Generate presentation PDFs, narrated videos and MP3 audio from Markdown.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "agenticdecks - deckrun-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
