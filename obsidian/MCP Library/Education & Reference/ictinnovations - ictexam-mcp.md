---
type: mcp
category: Education & Reference
name: ictinnovations/ictexam-mcp
repo: ictinnovations/ictexam-mcp
official: false
source: https://github.com/ictinnovations/ictexam-mcp
tags: [mcp, education-reference]
---

# ictinnovations/ictexam-mcp

> [!info] Small context
> Read exam papers, classes, subjects, the gradebook and per-question item analysis from ICTExam, an exam authoring and auto-grading platform.

- **Category:** [[00 - Education & Reference Index]]
- **Source:** [ictinnovations/ictexam-mcp](https://github.com/ictinnovations/ictexam-mcp)
- **Official / reference server:** —
- **Listed under:** Education

## What it does
Read exam papers, classes, subjects, the gradebook and per-question item analysis from ICTExam, an exam authoring and auto-grading platform.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "ictinnovations - ictexam-mcp": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
