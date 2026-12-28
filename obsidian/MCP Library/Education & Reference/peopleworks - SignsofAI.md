---
type: mcp
category: Education & Reference
name: peopleworks/SignsofAI
repo: peopleworks/SignsofAI
official: false
source: https://github.com/peopleworks/SignsofAI/tree/main/src/SignsOfAI.Mcp
tags: [mcp, education-reference]
---

# peopleworks/SignsofAI

> [!info] Small context
> Explainable AI-writing detection and originality checking in English and Spanish, plus citation checks and hidden-character detection.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [peopleworks/SignsofAI](https://github.com/peopleworks/SignsofAI/tree/main/src/SignsOfAI.Mcp)
- **Official / reference server:** —
- **Listed under:** Education

## What it does
Explainable AI-writing detection and originality checking in English and Spanish, plus citation checks and hidden-character detection.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "peopleworks - signsofai": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
