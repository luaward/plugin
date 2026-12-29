---
name: luaward-live-qa
description: Test live Roblox sessions with Pulse through Luaward Cloud MCP. Inspect the in-game UI, interact with controls, profile scripts, and rejoin servers.
---

# Luaward Pulse Live QA

Use this skill to test Luau scripts in a connected Roblox session, inspect the UI, remotes and scripts, or rejoin game servers.

## Phase 1: Session & Capability Check
1. Call `pulse_sessions` to verify an active Pulse connection and note the session ID, place ID, and executor.
2. Check session capabilities with `pulse_capabilities` (cached per executor), run diagnostics with `pulse_healthcheck`, and inspect current avatar/game telemetry with `pulse_player`.
3. If no game is connected, open Roblox manually, join the game and pair it from Pulse. Check `pulse_sessions` again before testing.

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
- **Built-in interaction**: use `pulse_click`, `pulse_type`, `pulse_key`, or `pulse_controls` (`list`, `set_toggle`, `set_option` for single/multi dropdowns, sliders, and inputs, `click_button`, `set_many`, `reset_all` with teleport and purchase guards). If a control needs manual input, ask the tester to perform the action, then check the UI again.
- **Screenshots**: try `pulse_screenshot`. If the game cannot return a PNG, use `pulse_snapshot` to inspect the UI or ask the tester for a screenshot.
- **Compare images**: with the local `@luaward/mcp` bridge, pass two base64-encoded PNG images as `base64_a` and `base64_b` to `compare_screens`.

## Phase 4: Script, Remote & Instance Inspection
- Explore live instances, remotes, and runtime conditions directly with `pulse_tree`, `pulse_find`, `pulse_inspect`, `pulse_remotes`, `pulse_wait`, and `pulse_watch` (`action: "add" | "remove" | "clear" | "list"`).
- List, search, sync, and read workspace/client scripts with `pulse_listfile`, `pulse_searchfile`, `pulse_syncfile`, and `pulse_readfile` (requires `scripts` scope on the token).
- If Roblox Studio MCP is configured directly in your AI agent, use its native tools alongside Luaward Cloud MCP.
