---
name: luaward-live-qa
description: Automate live Roblox in-game testing, GUI interaction, profiling, and Windows Computer Use desktop verification using Luaward Cloud MCP and the @luaward/mcp desktop bridge.
---

# Luaward Live Game QA & Windows Computer Use

Use this skill when testing Luau scripts in a connected Roblox session, automating UI clicks/screenshots, inspecting remotes/scripts, or driving Windows desktop inputs via `@luaward/mcp`.

## Phase 1: Session & Capability Check
1. Call `list_sessions` to verify an active Roblox game connection and note the session ID, place ID, and executor.
2. Check session capabilities with `inspect_session_capabilities` (cached per executor) and current avatar/game telemetry with `player_state` (available as a recipe or `run_recipe`).
3. If using the `@luaward/mcp` desktop bridge on Windows, `desktop_launch(action: "status")` verifies visible Roblox Player vs Roblox Studio windows.

## Phase 2: Safe Script Testing & Profiling
- **Run and collect output**: prefer `run_and_collect` with `clean_env: true`, `track_resources: true`, `settle_ms`, and `timeout_ms` (or pass `file_path` via `@luaward/mcp`).
- **Multi-device matrix testing**: pass `session_ids: ["all"]` (or explicit executor selectors) to `run_and_collect` to compare runtime behavior and errors across connected executors in parallel.
- **Always clean up**: call `cleanup_run(run_id)` after testing (or set `auto_cleanup: true` on `run_and_collect`) so hooks, connections, loops, and UI hubs are cleanly torn down.
- **Performance profiling**: run `benchmark_session` to collect frame-time/FPS metrics, memory delta, and Heartbeat frame percentiles.
- **Large outputs (>24,000 chars)**: when `exec` returns `page with get_result(cmd="...", offset=...)`, call `get_result` in chunks.
- **Detached or stalled runs**: check console output with `get_log`, inspect history via `list_runs` / `get_run`, or cancel via `stop`.

## Phase 3: Live UI Inspection & Safe Clicking
- **Map GUI controls**: call `gui_snapshot` to get `#n` handle IDs and element bounds.
- **Diff UI state**: pass `diff_from: "last"` to `gui_snapshot` after every action (never `"latest"`).
- **Built-in interaction**: use `ui_controls` (which enforces teleport and Marketplace purchase guards) or `screenshot`.
- **OS-level hybrid click (Windows bridge)**: use `os_click(target: "#n", verify: true)` when genuine hardware Win32 input (`Hover` + click) is needed. `@luaward/mcp` brings `RobloxPlayerBeta` to foreground with `AttachThreadInput` and verifies exact `(screenX, screenY)` top-of-z-order visibility before clicking, then returns `GetMouseLocation` + `gui_snapshot(diff_from: "last")`.
- **Camera / Keyboard / Window control**: use `desktop_mouse` (`mode: "camera"` for Raw Input rotation, `mode: "ui"` for cursor clicks), `desktop_keyboard` (ScanCode & Unicode), `desktop_screenshot` (`method: "auto"` uses `PrintWindow` when occluded), `compare_screens` (side-by-side PNG comparison of two windows), `desktop_ui_tree`, and `desktop_window`.

## Phase 4: Script, Remote & Instance Inspection
- Explore live instances and properties with `list_recipes` / `run_recipe` (`tree`, `find`, `inspect`, `remotes`, `wait_for`, `watch`).
- Search and read client scripts with `search_scripts` and `scripts_read` (requires `scripts` scope on the token), or sniff remote traffic with `spy_start` / `spy_stop` (requires `spy` scope).
- If Roblox Studio or Potassium MCP is configured directly in your AI agent, use that server's native tools alongside Luaward Cloud MCP instead of wrapping them through `@luaward/mcp`.
