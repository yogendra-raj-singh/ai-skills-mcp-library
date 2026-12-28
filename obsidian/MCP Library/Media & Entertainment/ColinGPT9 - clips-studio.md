---
type: mcp
category: Media & Entertainment
name: ColinGPT9/clips-studio
repo: ColinGPT9/clips-studio
official: true
source: https://github.com/ColinGPT9/clips-studio
tags: [mcp, media-entertainment]
---

# ColinGPT9/clips-studio

> [!info] Small context
> Drive the Clips Kitty desktop clipper over stdio: queue a Twitch, Kick or YouTube VOD or a local video, start the queue, follow the job, list the 9:16 clips it picked, read their captions, schedule posts to the user's own connected accounts and read each post's live link. Transcription, highlight picking and speaker tracking run on the user's PC.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [ColinGPT9/clips-studio](https://github.com/ColinGPT9/clips-studio)
- **Official / reference server:** ✅ yes
- **Listed under:** Multimedia Process

## What it does
Drive the Clips Kitty desktop clipper over stdio: queue a Twitch, Kick or YouTube VOD or a local video, start the queue, follow the job, list the 9:16 clips it picked, read their captions, schedule posts to the user's own connected accounts and read each post's live link. Transcription, highlight picking and speaker tracking run on the user's PC.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "colingpt9 - clips-studio": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
