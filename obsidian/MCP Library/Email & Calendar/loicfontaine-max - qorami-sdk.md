---
type: mcp
category: Email & Calendar
name: loicfontaine-max/qorami-sdk
repo: loicfontaine-max/qorami-sdk
official: false
source: https://github.com/loicfontaine-max/qorami-sdk/tree/main/mcp
tags: [mcp, email-calendar]
---

# loicfontaine-max/qorami-sdk

> [!info] Small context
> Check an email before an AI agent sends it: returns send, ask-a-human or block, with machine reason codes and prompt-injection detection.

- **Category:** [[00 - Email & Calendar Index]]
- **Source:** [loicfontaine-max/qorami-sdk](https://github.com/loicfontaine-max/qorami-sdk/tree/main/mcp)
- **Official / reference server:** —
- **Listed under:** Communication

## What it does
Check an email before an AI agent sends it: returns send, ask-a-human or block, with machine reason codes and prompt-injection detection.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "loicfontaine-max - qorami-sdk": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
