---
name: luaward-keys-gateways
description: Manage Luaward license keys, device/player limits, HWID resets, rotating public keys, key systems, multi-game gateways, services, whitelists, and player moderation (bans and kicks). Use whenever the user asks to inspect, create, extend, ban, unban, revoke, or limit keys, reset HWID, configure key system steps or blocks, create or edit gateways or services, update project/key whitelists, or ban, unban, kick, or forget players.
---

# Luaward Keys, Gateways & Access Control

Use this skill to manage license keys, key systems, multi-game gateways, services, whitelists, and player moderation across a Luaward workspace.

## 1. License Keys & Limits

- **Inspect keys & execution history**:
  - `list_keys` searches by project, script, note, key, or device (`page`, `limit` 1..50) and returns `devices_used`, `device_limit`, and `player_limit`.
  - `list_executions(project_id, script_id?, user_key?, status?, limit?)` inspects recent authentication/execution outcomes for troubleshooting key issues.
- **Issue & modify keys**:
  - `create_test_key` creates a temporary QA key; `revoke_key` revokes MCP test keys.
  - `update_key` edits key attributes; `extend_keys(project_id, user_keys, days)` extends one or more keys in bulk.
  - `set_key_limits(project_id, key_ids, device_limit?, player_limit?)` updates limits (`0` removes limit, `null` inherits project default, omitted stays unchanged).
- **HWID & key enforcement**:
  - `reset_hwid` clears one bound device when `identifier` is provided, or resets all bound devices when omitted.
  - `ban_key(project_id, user_key, reason?, until?)` and `unban_key(project_id, user_key)` suspend or restore a key.
  - `delete_key` permanently removes a key (confirm explicitly with the user first).
- **Public rotating keys**: Manage shared rotating keys with `get_public_key`, `set_public_key(project_id, every_hours, guild_id?, channel_id?)`, `rotate_public_key`, and `disable_public_key`.

## 2. Key Systems (Ad/Checkpoint Flows)

- **Inspect & configure**:
  - `list_key_systems(project_id)` and `get_key_system` inspect key system setups and step IDs.
  - `update_key_system(project_id, key_system_id, ...)` configures `enabled`, `key_hours`, `require_discord`, `block_vpn`, `blocked_countries`, `enforce_ip_match`, `allow_extending`, `allow_forgetting`, `max_keys_per_visitor`, and `session_timeout_seconds`.
  - `update_key_step(project_id, key_system_id, step_id, active?, title?, required_seconds?)` adjusts individual checkpoints.
- **Analytics & abuse blocks**:
  - `get_key_system_stats(project_id, key_system_id, days?)` and `list_key_system_visits` monitor conversion and traffic.
  - `list_key_system_blocks`, `add_key_system_block(project_id, key_system_id, discord_id, reason?)`, and `remove_key_system_block` manage blocked Discord users.

## 3. Multi-Game Gateways & Services

- **Services**: Organize projects and player moderation scope with `list_services`, `get_service`, `create_service(name, kind)`, `update_service`, and `delete_service`.
- **Gateways (single universal loader routing to per-game scripts)**:
  - `list_gateways`, `create_gateway(name, service_id?, projects?)`, `update_gateway(gateway_id, enabled?, name?, unsupported_mode?, unsupported_message?)`, and `delete_gateway`.
  - Attach/detach scripts and projects with `add_gateway_script`, `remove_gateway_script`, `set_gateway_projects`, and configure per-game routing with `set_gateway_game(gateway_id, game_id, enabled)` / `remove_gateway_game`.

## 4. Whitelists & Player Moderation

- **Whitelists**:
  - `get_whitelist(project_id, key_id?, kind?, search?, cursor?, limit?)` inspects project-level or per-key allow/deny lists.
  - `set_whitelist(project_id, lists, key_ids?)` updates project or bulk key (1..200) whitelist rules.
- **Player lookup & moderation (service-scoped)**:
  - Discover `service_id` via `list_services`, then inspect players with `list_players(service_id, q?, script_id?, online?, page?)` and `get_player(service_id, user_id)`.
  - Moderate with `list_bans`, `ban_players(service_id, targets, hours?, reason?)`, `unban_player(service_id, ban_id)`, and `kick_players(service_id, user_ids, message?)`.
  - `forget_player(user_id, confirm_user_id)` permanently erases player records.

## Safety Confirmations

- Always confirm target IDs, counts, and impact with the user before destructive or mass actions (`delete_key`, `delete_gateway`, `delete_service`, `ban_players`, `kick_players`, `forget_player`, or bulk `set_whitelist` / `extend_keys`).
- Never print raw license keys or secrets unnecessarily in public logs or commit messages.
