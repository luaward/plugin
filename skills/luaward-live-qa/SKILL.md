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
- **Run and collect output**: prefer `pulse_execqa` with `clean_env: true`, `track_resources: true`, `settle_ms`, and `timeout_ms`. For large scripts over direct HTTP MCP, call `prepare_upload(purpose: "exec")` + `PUT` and pass `upload_id` (or pass `file_path` when using the local `@luaward/mcp` bridge).
- **Multi-device matrix testing**: pass `session_ids: ["all"]` (or explicit executor selectors) to `pulse_execqa` to compare runtime behavior and errors across connected executors in parallel.
- **Always clean up**: call `pulse_cleanup(run_id)` after testing (or set `auto_cleanup: true` on `pulse_execqa`) so hooks, connections, loops, and UI hubs are cleanly torn down. When running protected builds with `pulse_run`, `replace: true` is enabled by default to tear down prior hub instances before starting a fresh run.
- **Performance profiling**: run `pulse_benchmark` to collect frame-time/FPS metrics, memory delta, and Heartbeat frame percentiles.
- **Large outputs (>24,000 chars), clean console & long timeouts**: `pulse_exec` omits duplicate `returned:` echoes by default (`echo_console: false`), isolates unrelated game errors from your command stream, and supports `console: "all" | "errors" | "none"` plus `log_prefix_filter`. Detached calls (`detach: true`) acknowledge start immediately before compiling large scripts, and `timeout > 45` auto-detaches cleanly at 45s. Poll with `pulse_result(cmd="...", wait<=45, offset=...)` (each wait caps cleanly at 45s to stay under 60s MCP client timeouts).
- **Detached, stalled, or disconnected runs**: `pulse_result(cmd)` and `pulse_logs(cmd, wait<=45)` recover stored results and console output by `cmd` even after a disconnect or session reconnect (no `session` argument required). Inspect run history via `pulse_runs` (pass optional `run` for step timeline), or cancel via `pulse_stop`.
- **Rejoin server**: use `pulse_rejoin` (`mode: "same" | "fresh" | "place"`) with `re_pair: true` and `wait_ready: true` (default, 35s default wait) to queue a guarded ephemeral pair token, prevent `session: "latest"` from targeting the dying old client, and confirm the replacement session answers a live ping with `game:IsLoaded() == true` before returning `new_sid`.

## Phase 3: Live UI Inspection & Safe Clicking
- **Map GUI controls**: call `pulse_snapshot` to get `#n` handle IDs and element bounds.
- **Diff UI state**: pass `diff_from: "last"` to `pulse_snapshot` after every action (never `"latest"`).
- **Built-in interaction**: use `pulse_click`, `pulse_type`, `pulse_key`, `pulse_controls` (`list`, `set_toggle`, `set_option` for single/multi dropdowns, sliders, and inputs, `click_button`, `set_many`, `reset_all` with teleport and purchase guards), or `pulse_screenshot` (note: if in-game capture is blocked over direct HTTP MCP, `desktop_screenshot` is unavailable without the local `@luaward/mcp` bridge; use `pulse_snapshot` instead).
- **OS-level hybrid click (Windows bridge)**: use `os_click(target: "#n", verify: true)` when genuine hardware Win32 input (`Hover` + click) is needed. `@luaward/mcp` brings `RobloxPlayerBeta` to foreground with `AttachThreadInput` and verifies exact `(screenX, screenY)` top-of-z-order visibility before clicking, then returns `GetMouseLocation` + `pulse_snapshot(diff_from: "last")`.
- **Camera / Keyboard / Window control**: use `desktop_mouse` (`mode: "camera"` for Raw Input rotation, `mode: "ui"` for cursor clicks), `desktop_keyboard` (ScanCode & Unicode), `desktop_screenshot` (`method: "auto"` uses `PrintWindow` when occluded), `compare_screens` (side-by-side PNG comparison of two windows), `desktop_ui_tree`, and `desktop_window`.

## Phase 4: Script, Remote & Instance Inspection
- Explore live instances, remotes, and runtime conditions directly with `pulse_tree`, `pulse_find`, `pulse_inspect`, `pulse_remotes`, `pulse_wait`, and `pulse_watch` (`action: "add" | "remove" | "clear" | "list"`).
- List, search, sync, and read workspace/client scripts with `pulse_listfile`, `pulse_searchfile`, `pulse_syncfile`, and `pulse_readfile` (requires `scripts` scope on the token).
- If Roblox Studio MCP is configured directly in your AI agent, use its native tools alongside Luaward Cloud MCP.
