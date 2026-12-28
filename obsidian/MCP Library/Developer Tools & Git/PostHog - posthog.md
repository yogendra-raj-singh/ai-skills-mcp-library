---
type: mcp
category: Developer Tools & Git
name: PostHog/posthog
repo: PostHog/posthog
official: true
source: https://github.com/PostHog/posthog/tree/master/services/mcp
tags: [mcp, developer-tools-git]
---

# PostHog/posthog

> [!info] Small context
> Interact with PostHog analytics, feature flags, error tracking and more.

- **Category:** [[00 - Developer Tools & Git Index]]
- **Source:** [PostHog/posthog](https://github.com/PostHog/posthog/tree/master/services/mcp)
- **Official / reference server:** ✅ yes
- **Listed under:** Developer Tools

## What it does
Interact with PostHog analytics, feature flags, error tracking and more.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "posthog - posthog": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
