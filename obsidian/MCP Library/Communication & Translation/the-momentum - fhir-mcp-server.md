---
type: mcp
category: Communication & Translation
name: the-momentum/fhir-mcp-server
repo: the-momentum/fhir-mcp-server
official: false
source: https://github.com/the-momentum/fhir-mcp-server
tags: [mcp, communication-translation]
---

# the-momentum/fhir-mcp-server

> [!info] Small context
> Connect to FHIR servers, for example to query patient history in natural language.

- **Category:** [[00 - Communication & Translation Index]]
- **Source:** [the-momentum/fhir-mcp-server](https://github.com/the-momentum/fhir-mcp-server)
- **Official / reference server:** —
- **Listed under:** Biology, Medicine and Bioinformatics

## What it does
Connect to FHIR servers, for example to query patient history in natural language.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "the-momentum - fhir-mcp-server": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
