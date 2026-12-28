---
type: mcp
category: Communication & Translation
name: daisys-ai/daisys-mcp
repo: daisys-ai/daisys-mcp
official: false
source: https://github.com/daisys-ai/daisys-mcp
tags: [mcp, communication-translation]
---

# daisys-ai/daisys-mcp

> [!info] Small context
> Generate text-to-speech and text-to-voice audio with the DAISYS platform, and play and store the generated audio.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [daisys-ai/daisys-mcp](https://github.com/daisys-ai/daisys-mcp)
- **Official / reference server:** —
- **Listed under:** Text-to-Speech

## What it does
Generate text-to-speech and text-to-voice audio with the DAISYS platform, and play and store the generated audio.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "daisys-ai - daisys-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
