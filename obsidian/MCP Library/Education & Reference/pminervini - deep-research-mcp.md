---
type: mcp
category: Education & Reference
name: pminervini/deep-research-mcp
repo: pminervini/deep-research-mcp
official: false
source: https://github.com/pminervini/deep-research-mcp
tags: [mcp, education-reference]
---

# pminervini/deep-research-mcp

> [!info] Small context
> Deep research via the OpenAI Responses API or Open Deep Research (smolagents), with web search and code interpreter support.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [pminervini/deep-research-mcp](https://github.com/pminervini/deep-research-mcp)
- **Official / reference server:** —
- **Listed under:** Research

## What it does
Deep research via the OpenAI Responses API or Open Deep Research (smolagents), with web search and code interpreter support.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "pminervini - deep-research-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
