---
type: mcp
category: Education & Reference
name: Connectry-io/connectrylab-architect-cert-mcp
repo: Connectry-io/connectrylab-architect-cert-mcp
official: false
source: https://github.com/Connectry-io/connectrylab-architect-cert-mcp
tags: [mcp, education-reference]
---

# Connectry-io/connectrylab-architect-cert-mcp

> [!info] Small context
> Claude Certified Architect exam prep: scenario-based questions, practice exams, concept handouts, a guided capstone build and spaced repetition.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [Connectry-io/connectrylab-architect-cert-mcp](https://github.com/Connectry-io/connectrylab-architect-cert-mcp)
- **Official / reference server:** —
- **Listed under:** Education

## What it does
Claude Certified Architect exam prep: scenario-based questions, practice exams, concept handouts, a guided capstone build and spaced repetition.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "connectry-io - connectrylab-architect-cert-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
