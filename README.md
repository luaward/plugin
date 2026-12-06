<p align="center">
  <a href="https://luaward.com" target="_blank" rel="noopener noreferrer">
    <img width="64" src="assets/logo.svg" alt="Luaward logo">
  </a>
</p>
<h1 align="center">
  Luaward Official AI Plugin
</h1>
<h3 align="center">
  Luau script protection, licensing, and live Roblox in-game and Studio QA for Claude, Antigravity, Gemini CLI, Codex, and MCP agents
</h3>
<p align="center">
  Protect, build, test in a live Roblox session, inspect GUI and remotes, and sync with Roblox Studio directly from your coding agent.
</p>

## Overview

The **Luaward** plugin connects Antigravity to your Luaward workspace over Luaward's hosted MCP server (`https://luaward.com/mcp`) using OAuth 2.1, and pairs two specialized skills (`luaward-workspace` and `luaward-live-qa`) plus workspace safety rules (`rules/AGENTS.md`).

- **Workspace & Protection**: create and deploy protected Luau scripts (`fast`, `balanced`, `max`), reference scripts by ID, exact name, or `"Project/Name"` (with closest-match suggestions), upload large files via `prepare_upload` + `upload_id` over HTTP, stage drafts (`publish: false`), inspect live vs draft builds (`list_builds`, `get_build(build_id="live")`) with engine/version and preset source visibility, test builds with automatic hub cleanup (`pulse_run(replace=true)`), promote/roll back live versions (`promote_build`), manage license keys/HWID resets, and resolve player error reports.
- **Live Game QA & Profiling (Pulse)**: inspect connected sessions (`pulse_sessions`), run isolated tests (`pulse_execqa` with `clean_env` and cleanup via `pulse_cleanup`), filter and deduplicate `pulse_exec` console output (`console`, `log_prefix_filter`, immediate `detach` acks, 45s safe per-call waits on `pulse_result` / `pulse_logs` with disconnect recovery), rejoin servers reliably with live readiness pings (`pulse_rejoin`), profile FPS/memory (`pulse_benchmark`), inspect UI handles (`pulse_snapshot`), and control toggles, dropdowns (including Multi), sliders, inputs, and buttons safely (`pulse_controls` `set_toggle` & `set_option`).
- **Windows Desktop & Visual QA (Optional Hybrid Bridge)**: combine Luaward Cloud (`https://luaward.com/mcp`) and local `file_path` script loading with `@luaward/mcp` (`npx -y @luaward/mcp`) on Windows for hardware Win32 input (`os_click`, `desktop_mouse`, `desktop_keyboard`), OS PNG screenshots and visual diffs (`desktop_screenshot`, `compare_screens`), window/process control (`desktop_launch`, `desktop_window`, `desktop_ui_tree`).

## Quick start

### 1. Install the plugin

From Antigravity **Customizations -> Plugins** (once published to the Marketplace), find **Luaward** and click **Install**. Or install directly from a local checkout or via Codex CLI:

```sh
agy plugin validate .
agy plugin install .

# Or add the Codex plugin marketplace directly from GitHub:
codex plugin marketplace add luaward/plugin
```

### 2. Connect your Luaward account (OAuth 2.1)

**Installing the plugin enables its skills and rules. Sign in to unlock Luaward Cloud MCP tools.**

1. Open **Agent settings -> Customizations**.
2. Click **Authenticate** next to the `luaward` MCP server entry in the **Luaward** plugin.
3. Sign in to your Luaward account in the browser and authorize your workspace.
4. Copy the authorization code if prompted, paste it into the authentication field in settings, and click **Submit**.

Antigravity refreshes OAuth access tokens automatically. You can also generate a personal scoped MCP token (`lwm_...`) anytime at [dash.luaward.com/dashboard/ai](https://dash.luaward.com/dashboard/ai).

### 3. Optional: Set up the local bridge (`@luaward/mcp`)

Use the local bridge with Node.js 20 or later for local Luau files and Windows desktop tools. Connect your game from **Pulse** before using live game tools.

```json
{
  "mcpServers": {
    "luaward": {
      "command": "npx",
      "args": ["-y", "@luaward/mcp"],
      "env": {
        "LUAWARD_MCP_TOKEN": "lwm_YOUR_48_HEX_TOKEN"
      }
    }
  }
}
```

### 4. Try it out

Ask Antigravity:

> List my Luaward projects, scripts, and connected live Roblox game sessions.

Or try:

- Run a live in-game QA check on my Roblox session and inspect GUI controls and remotes.
- Diff my open Roblox Studio place against the live game and mirror missing remotes or GUI.
- Deploy a draft build from my script, test it in-game, and promote it when clean.

## Troubleshooting

### Installed, but Luaward tools do not appear

Check that the **Luaward** plugin is enabled in **Agent settings -> Customizations**, then click **Authenticate** on the `luaward` MCP server entry (or check that your workspace has an active session/token).

### Browser OAuth finished, but Antigravity is still waiting

Copy the authorization code shown after approving access on `luaward.com/oauth`, paste it into the authentication prompt inside Antigravity settings, and click **Submit**.

### Live game tools return `"no game is connected"`

Connect a live game session from the Luaward Dashboard (**Pulse**), or run the workspace pair snippet inside your connected Roblox executor session.

## Links & Development

- **Workspace MCP Docs**: [luaward.com/docs/ai-tools/workspace-mcp](https://luaward.com/docs/ai-tools/workspace-mcp)
- **NPM Hybrid Bridge (`@luaward/mcp`)**: [npmjs.com/package/@luaward/mcp](https://www.npmjs.com/package/@luaward/mcp)
- **Release & Marketplace Guide**: [RELEASING.md](RELEASING.md)
