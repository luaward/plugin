---
name: luaward-live-qa
description: Automate live Roblox in-game testing, GUI interaction, profiling, and bidirectional Roblox Studio synchronization using Luaward Cloud MCP and the @luaward/mcp hybrid desktop bridge.
---

# Luaward Live Game QA & Roblox Studio Bridge

Use this skill when testing Luau scripts in a connected Roblox session, automating UI clicks/screenshots, inspecting remotes/scripts, or syncing between Roblox Studio and the live game.

## Phase 1: Session & Capability Check
1. Call `list_sessions` to verify an active Roblox game connection and note the session ID, place ID, and executor.
2. Check session capabilities with `inspect_session_capabilities` (cached per executor) and current avatar/game telemetry with `player_state` (available as a recipe or `run_recipe`).
3. If using the `@luaward/mcp` hybrid local bridge on Windows with Potassium, `desktop_launch(action: "status")` verifies Roblox Player vs Studio windows and Potassium Local MCP (`127.0.0.1:8225/mcp`).

## Phase 2: Safe Script Testing & Profiling
- **Run and collect output**: prefer `run_and_collect` with `clean_env: true`, `track_resources: true`, `settle_ms`, and `timeout_ms`.
- **Multi-device matrix testing**: pass `session_ids: ["all"]` (or explicit executor selectors) to `run_and_collect` to compare runtime behavior and errors across connected executors in parallel.
- **Always clean up**: call `cleanup_run(run_id)` after testing (or set `auto_cleanup: true` on `run_and_collect`) so hooks, connections, loops, and UI hubs are cleanly torn down.
- **Performance profiling**: run `benchmark_session` to collect frame-time/FPS metrics, memory delta, and Heartbeat frame percentiles.
- **Large outputs (>24,000 chars)**: when `exec` returns `page with get_result(cmd="...", offset=...)`, call `get_result` in chunks (or let `@luaward/mcp` hybrid tools reassemble automatically).
- **Detached or stalled runs**: check console output with `get_log`, inspect history via `list_runs` / `get_run`, or cancel via `stop`.

## Phase 3: Live UI Inspection & Safe Clicking
- **Map GUI controls**: call `gui_snapshot` to get `#n` handle IDs and element bounds.
- **Diff UI state**: pass `diff_from: "last"` to `gui_snapshot` after every action (never `"latest"`).
- **Built-in interaction**: use `ui_controls` (which enforces teleport and Marketplace purchase guards) or `screenshot`.
- **OS-level hybrid click (Windows hybrid bridge)**: use `os_click(target: "#n", verify: true)` when genuine hardware Win32 input (`Hover` + click) is needed. `@luaward/mcp` brings `RobloxPlayerBeta` to foreground with `AttachThreadInput` + occlusion checks before clicking and returns `GetMouseLocation` + `gui_snapshot(diff_from: "last")`.
- **Camera / Keyboard / Window control**: use `desktop_mouse` (`mode: "camera"` for Raw Input rotation, `mode: "ui"` for cursor clicks), `desktop_keyboard` (ScanCode & Unicode), `desktop_screenshot` (`method: "auto"` uses `PrintWindow` when occluded), and `desktop_window`.

## Phase 4: Script, Remote & Instance Inspection
- Explore live instances and properties with `list_recipes` / `run_recipe` (`tree`, `find`, `inspect`, `remotes`, `wait_for`, `watch`).
- Search and read client scripts with `search_scripts` and `scripts_read` (requires `scripts` scope on the token), or sniff remote traffic with `spy_start` / `spy_stop` (requires `spy` scope).

## Phase 5: Roblox Studio Bridge (requires `@luaward/mcp` on Windows)
When Roblox Studio is open alongside a live game session:
- `studio_mirror_remotes`: network-first BFS mirror (`kind: "network"` default) into Studio without getting stuck in deep `Model`/`Assets` folders.
- `studio_mirror_gui`: captures live `PlayerGui` hierarchy and properties across full `get_result` pages into Studio `StarterGui`.
- `studio_diff`: compares live vs Studio (`scope: "all" | "scripts" | "remotes" | "gui"`).
- `studio_to_live`: runs a Studio script (or current `Selection`) directly in the live game via `run_and_collect`.
- `studio_publish`: reads a Studio script and runs `create_script` or `deploy_script` on Luaward Cloud.
- `live_scripts_to_studio`: decompiles live scripts across paginated outputs into `ServerStorage.<name>` or a dotted path such as `ReplicatedStorage.Debug.LiveScripts`.
- `compare_screens`: compares two windows (default `roblox` vs `studio`) and returns pixel/grid metrics plus both PNG screenshots (`include_images: true` default).
