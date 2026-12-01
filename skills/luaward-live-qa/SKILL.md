---
name: luaward-live-qa
description: Automate live Roblox in-game testing with Pulse, GUI interaction, profiling, server rejoin, and Windows Computer Use desktop verification using Luaward Cloud MCP and the @luaward/mcp desktop bridge.
---

# Luaward Pulse Live QA & Windows Computer Use

Use this skill when testing Luau scripts in a connected Pulse Roblox session, automating UI clicks/screenshots, inspecting remotes/scripts, rejoining game servers, or driving Windows desktop inputs via `@luaward/mcp`.

## Phase 1: Session & Capability Check
1. Call `pulse_sessions` to verify an active Pulse connection and note the session ID, place ID, and executor.
2. Check session capabilities with `pulse_capabilities` (cached per executor), run diagnostics with `pulse_healthcheck`, and inspect current avatar/game telemetry with `pulse_player`.
3. If using the `@luaward/mcp` desktop bridge on Windows, `desktop_launch(action: "status")` verifies visible Roblox Player vs Roblox Studio windows.

## Phase 2: Safe Script Testing & Profiling
- **Run and collect output**: prefer `pulse_execqa` with `clean_env: true`, `track_resources: true`, `settle_ms`, and `timeout_ms` (or pass `file_path` via `@luaward/mcp`).
- **Multi-device matrix testing**: pass `session_ids: ["all"]` (or explicit executor selectors) to `pulse_execqa` to compare runtime behavior and errors across connected executors in parallel.
- **Always clean up**: call `pulse_cleanup(run_id)` after testing (or set `auto_cleanup: true` on `pulse_execqa`) so hooks, connections, loops, and UI hubs are cleanly torn down.
- **Performance profiling**: run `pulse_benchmark` to collect frame-time/FPS metrics, memory delta, and Heartbeat frame percentiles.
- **Large outputs (>24,000 chars)**: when `pulse_exec` returns `page with pulse_result(cmd="...", offset=...)`, call `pulse_result` in chunks.
- **Detached or stalled runs**: check console output with `pulse_logs`, inspect history via `pulse_runs` (pass optional `run` for step timeline), or cancel via `pulse_stop`.
- **Rejoin server**: use `pulse_rejoin` (`mode: "same" | "fresh" | "place"`) with `re_pair: true` to automatically queue an ephemeral pair token across TeleportService transitions and optionally wait for reconnect (`wait_reconnect`).

## Phase 3: Live UI Inspection & Safe Clicking
- **Map GUI controls**: call `pulse_snapshot` to get `#n` handle IDs and element bounds.
- **Diff UI state**: pass `diff_from: "last"` to `pulse_snapshot` after every action (never `"latest"`).
- **Built-in interaction**: use `pulse_click`, `pulse_type`, `pulse_key`, `pulse_controls` (which enforce teleport and Marketplace purchase guards), or `pulse_screenshot`.
- **OS-level hybrid click (Windows bridge)**: use `os_click(target: "#n", verify: true)` when genuine hardware Win32 input (`Hover` + click) is needed. `@luaward/mcp` brings `RobloxPlayerBeta` to foreground with `AttachThreadInput` and verifies exact `(screenX, screenY)` top-of-z-order visibility before clicking, then returns `GetMouseLocation` + `pulse_snapshot(diff_from: "last")`.
- **Camera / Keyboard / Window control**: use `desktop_mouse` (`mode: "camera"` for Raw Input rotation, `mode: "ui"` for cursor clicks), `desktop_keyboard` (ScanCode & Unicode), `desktop_screenshot` (`method: "auto"` uses `PrintWindow` when occluded), `compare_screens` (side-by-side PNG comparison of two windows), `desktop_ui_tree`, and `desktop_window`.

## Phase 4: Script, Remote & Instance Inspection
- Explore live instances, remotes, and runtime conditions directly with `pulse_tree`, `pulse_find`, `pulse_inspect`, `pulse_remotes`, `pulse_wait`, and `pulse_watch` (`action: "add" | "remove" | "clear" | "list"`).
- List, search, sync, and read workspace/client scripts with `pulse_listfile`, `pulse_searchfile`, `pulse_syncfile`, and `pulse_readfile` (requires `scripts` scope on the token).
- If Roblox Studio MCP is configured directly in your AI agent, use its native tools alongside Luaward Cloud MCP.
