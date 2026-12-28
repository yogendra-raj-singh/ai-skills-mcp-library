---
type: mcp
category: Media & Entertainment
name: google/three-live
repo: google/three-live
official: true
source: https://github.com/google/three-live
tags: [mcp, media-entertainment]
---

# google/three-live

> [!info] Small context
> Compile, lint, simulate (60 Hz), and render headless 4-up 3D contact sheets from Three.js to GLB, USDZ, Android (Filament / Jetpack XR), iOS/visionOS (RealityKit), and WebXR.

- **Category:** [[00 - Media & Entertainment Index]]
- **Source:** [google/three-live](https://github.com/google/three-live)
- **Official / reference server:** ✅ yes
- **Listed under:** Gaming

## What it does
Compile, lint, simulate (60 Hz), and render headless 4-up 3D contact sheets from Three.js to GLB, USDZ, Android (Filament / Jetpack XR), iOS/visionOS (RealityKit), and WebXR.

## Add to your MCP config
Add the server to your agent's MCP config (for this CLI: `~/.free-pi/agent/mcp.json`, then `/mcp login <server>`).

```json
{
  "mcpServers": {
    "google - three-live": {
      "command": "npx",
      "args": ["-y", "<package-from-repo-readme>"]
    }
  }
}
```

Check the repository README for the exact package name, required API keys and Docker options.
