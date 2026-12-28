---
type: mcp
category: Files & Cloud Storage
name: ltspace/dowse
repo: ltspace/dowse
official: false
source: https://github.com/ltspace/dowse
tags: [mcp, files-cloud-storage]
---

# ltspace/dowse

> [!info] Small context
> Read-only full-disk search on Windows over file names, document contents and OCR'd screenshot text.

- **Category:** [[00 - Files & Cloud Storage Index]]
- **Source:** [ltspace/dowse](https://github.com/ltspace/dowse)
- **Official / reference server:** —
- **Listed under:** File Systems

## What it does
Read-only full-disk search on Windows over file names, document contents and OCR'd screenshot text.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ltspace - dowse": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
