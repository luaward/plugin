---
name: luaward-workspace
description: Manage Luaward projects, protected Luau builds, canary rollouts, build comparisons, game bindings, protection settings, and public update logs. Use whenever the user wants to create, deploy, stage, compare, promote, roll back, or roll out a Luaward script, upload large Luau files over HTTP MCP, configure script games or protection presets, check project/script stats, or draft and post update logs.
---

# Luaward Workspace, Builds & Rollouts

Use this skill for script lifecycle management: creating and deploying protected builds, staging drafts, running canary rollouts, rolling back safely, and publishing release notes.

## 1. Discover Workspace Assets

- **Projects & stats**: `list_projects`, `get_project`, `create_project`, `update_project`, `get_project_stats`, `list_recent_games`, `find_roblox_game`.
- **Scripts & builds**:
  - `list_my_scripts` lists protected scripts with active live build IDs (`live vX [build <id>]`), ready draft builds, and presets.
  - Script tools accept a script ID, exact name, or `"Project/Name"` (unmatched names return ranked closest matches).
  - `list_builds` shows recent builds with `[LIVE/ACTIVE]` and `[DRAFT]` badges, build `#N`, engine/version, preset source, and build IDs.
  - `get_build` accepts a `build_id`, `"live"` / `"active"`, or `"latest"`.
  - `get_script`, `get_script_stats`, `get_protection`, and `get_script_games` inspect current configuration and usage.
- **Persistent workspace notes**: Use `get_notes`, `save_note`, and `delete_note` to store per-place or per-script release checklists across sessions.
- **Source retention**: Encrypted source is retained only for internal rebuilds and cannot be read back. Always edit from the user's local original file and re-deploy.

## 2. Safe Build & Promotion Pipeline (`draft -> test -> promote`)

### Uploading large Luau files
- **Direct HTTP MCP (`/mcp`)**: `file_path` is unavailable. Call `prepare_upload(purpose: "deploy", filename?)` to get a short-lived signed `PUT` URL (up to 2 MB), upload raw UTF-8 bytes with `curl -fsS -X PUT -H "X-Luaward-Upload-Token: <token>" --data-binary @script.luau "<upload_url>"`, then pass `upload_id` to `create_script` or `deploy_script`.
- **Local bridge (`@luaward/mcp`)**: Pass `file_path` directly when the file sits inside the bridge working directory or `LUAWARD_MCP_ALLOWED_ROOTS`.

### Staging, testing, and promoting
1. **Stage a draft without affecting live users**:
   - Call `deploy_script` with `script`, `source` (or `upload_id`), optional `preset` (`fast`, `balanced`, `max`), `wait` (`0..60`), and `publish: false` (or `draft: true`).
   - If a build fails transiently, retry with `retry_build` and attach release context with `set_build_note`.
2. **Compare & verify**:
   - Call `compare_builds(project_id, script_id, from_build_id, to_build_id)` to inspect size, preset, and build deltas before release.
   - Test the staged build in a live session with `pulse_run(script, mode: "build", build_id?)` (see `luaward-pulse`), or check performance against `luau-performance`.
3. **Promote or roll back**:
   - Promote explicitly with `promote_build` once verified.
   - Mark proven production builds with `mark_stable_build(project_id, script_id, build_id, stable: true)` for fast rollback reference.
   - To roll back, call `promote_build` targeting an earlier verified `build_id` from `list_builds`.

## 3. Gradual Canary Rollouts

For high-traffic scripts, use staged rollouts instead of an immediate 100% cutover:
1. Start a rollout on a ready draft build: `start_rollout(project_id, script_id, build_id, rollout)`.
2. Monitor `list_script_errors` and `get_script_stats` while ramping traffic with `update_rollout`.
3. Complete full release with `release_rollout`, or abort cleanly back to the stable live build with `cancel_rollout`.

## 4. Script Configuration & Lifecycle

- **Protection & game scope**: Use `set_protection(scope, scope_id, choice)` to adjust protection choices, `set_script_games(project_id, script_id, mode, place_ids?, lock?)` to restrict supported games, and `update_script` for metadata.
- **Pause, retire, or rotate**:
  - `toggle_script` pauses/resumes delivery or changes presets.
  - `archive_script` / `restore_script` retires or restores unused scripts.
  - `rotate_script_loader` rotates a script's loader identifier (confirm with the user first because existing loader snippets must be updated).
- **Approvals**: If workspace approval mode is enabled and a write returns a pending approval ID, inform the user and track it with `get_approval`.

## 5. Public Update Logs

- Draft and preview before posting: `save_update_log` -> `preview_update_log` -> `post_update_log` (and `edit_update_log` / `delete_update_log` / `list_update_logs` / `get_update_log`).
- Write public update logs in **user-facing outcome language** (what improved for players or script owners: faster load, bug fixes, smoother FPS, new features). Never expose internal build internals, security mechanisms, or private IDs in public announcements.
