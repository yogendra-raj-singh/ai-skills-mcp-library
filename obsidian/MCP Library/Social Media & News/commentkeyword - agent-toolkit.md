---
type: mcp
category: Social Media & News
name: commentkeyword/agent-toolkit
repo: commentkeyword/agent-toolkit
official: true
source: https://github.com/commentkeyword/agent-toolkit
tags: [mcp, social-media-news]
---

# commentkeyword/agent-toolkit

> [!info] Small context
> Create, re-target, pause and delete Instagram comment-to-DM keyword automations in CommentKeyword, including one armed for the next post or reel. Ships with an agent skill that writes the "comment X" CTA and the DM.

- **Category:** [[00 - Social Media & News Index]]
- **Source:** [commentkeyword/agent-toolkit](https://github.com/commentkeyword/agent-toolkit)
- **Official / reference server:** ✅ yes
- **Listed under:** Social Media

## What it does
Create, re-target, pause and delete Instagram comment-to-DM keyword automations in CommentKeyword, including one armed for the next post or reel. Ships with an agent skill that writes the "comment X" CTA and the DM.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "commentkeyword - agent-toolkit": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
