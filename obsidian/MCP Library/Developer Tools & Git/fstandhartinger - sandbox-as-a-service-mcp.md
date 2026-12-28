---
type: mcp
category: Developer Tools & Git
name: fstandhartinger/sandbox-as-a-service-mcp
repo: fstandhartinger/sandbox-as-a-service-mcp
official: true
source: https://github.com/fstandhartinger/sandbox-as-a-service-mcp
tags: [mcp, developer-tools-git]
---

# fstandhartinger/sandbox-as-a-service-mcp

> [!info] Small context
> Dedicated Linux VM sandboxes for untrusted, model-generated code: run commands, move files, expose a preview URL and destroy the VM.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [fstandhartinger/sandbox-as-a-service-mcp](https://github.com/fstandhartinger/sandbox-as-a-service-mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Code Execution

## What it does
Dedicated Linux VM sandboxes for untrusted, model-generated code: run commands, move files, expose a preview URL and destroy the VM.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "fstandhartinger - sandbox-as-a-service-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
