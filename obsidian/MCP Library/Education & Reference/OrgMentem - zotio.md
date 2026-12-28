---
type: mcp
category: Education & Reference
name: OrgMentem/zotio
repo: OrgMentem/zotio
official: false
source: https://github.com/OrgMentem/zotio
tags: [mcp, education-reference]
---

# OrgMentem/zotio

> [!info] Small context
> Zotero integration with preview-first, journaled writes: reads via the local Zotero desktop API without a key, writes via the Web API.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [OrgMentem/zotio](https://github.com/OrgMentem/zotio)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
Zotero integration with preview-first, journaled writes: reads via the local Zotero desktop API without a key, writes via the Web API.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "orgmentem - zotio": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
