# Developing and Releasing the Luaward Official Plugin

This package bundles Luaward's hosted OAuth 2.1 MCP server (`https://luaward.com/mcp`), six skills (`luaward-get-started`, `luaward-workspace`, `luaward-pulse`, `luau-performance`, `luaward-keys-gateways`, `luaward-player-support`), safety rules (`rules/AGENTS.md`), and marketplace metadata.

## Local installation & strict validation

Validate and test locally with Antigravity:

```sh
agy plugin validate . --strict --json
agy plugin install .
agy plugin list --json
```

## Package contents

- `plugin.json`: Antigravity plugin identity, marketplace metadata, logo reference, and 3 starter prompts.
- `mcp_config.json`: Hosted Luaward Cloud MCP endpoint (`https://luaward.com/mcp` with OAuth 2.1 + PKCE discovery via `.well-known/oauth-authorization-server` and `.well-known/oauth-protected-resource/mcp`).
- `assets/logo.svg`: Square (`128x128` viewBox with padding) Luaward brand mark.
- `rules/AGENTS.md`: Safety guardrails (untrusted game output handling, `pulse_execqa` + `pulse_cleanup`, `pulse_snapshot(diff_from="last")`, draft-first builds).
- `skills/luaward-get-started/SKILL.md`: Workspace onboarding, connection verification, and routing across Luaward skills.
- `skills/luaward-workspace/SKILL.md`: Projects, protected builds, draft -> test -> promote, build comparisons, canary rollouts, and update logs.
- `skills/luaward-pulse/SKILL.md`: Live game inspection, profiling, UI automation, server rejoin, and resource cleanup with Pulse.
- `skills/luau-performance/SKILL.md`: Portable Luau performance optimization guide for raw Luau and protected/compiled builds alike.
- `skills/luaward-keys-gateways/SKILL.md`: License keys, limits, HWID resets, key systems, multi-game gateways, services, whitelists, and player moderation.
- `skills/luaward-player-support/SKILL.md`: Production error triage, player conversations and broadcasts, audit logs, webhooks, and Discord connections.
- `.claude-plugin/marketplace.json`: Marketplace catalog metadata for Claude Code (`/plugin marketplace add luaward/plugin`).
- `.codex-plugin/plugin.json`, `.codex-plugin/mcp.json`, and `.agents/plugins/marketplace.json`: Codex & ChatGPT plugin manifest, MCP config, and repo marketplace catalog (`codex plugin marketplace add luaward/plugin`).

## Antigravity Partner Marketplace release checklist

Before publishing to `github.com/luaward/plugin` and submitting to the Antigravity Partner Marketplace:

1. Run `agy plugin validate . --strict --json` and confirm 0 errors and 0 warnings.
2. Install locally and verify the logo, display name (`Luaward`), and all 3 `suggestedPrompts` render cleanly on both dark and light themes.
3. Complete a fresh OAuth sign-in via **Authenticate** on `https://luaward.com/mcp` and verify cloud tools appear in `tools/list`.
4. Test `list_projects`, `list_my_scripts`, and `pulse_sessions` against a live workspace, restart Antigravity, and verify token refresh/reconnect succeeds.
5. Bump `version` in `plugin.json` on each release, tag in Git (`v2.30.1`), and keep `packages/mcp/server.json` in sync for the Official MCP Registry (`mcp-publisher publish`).

## Publishing to other marketplaces

- **Claude Code Marketplace**: Host this directory at `github.com/luaward/plugin`; users can install via `/plugin marketplace add luaward/plugin`.
- **ChatGPT & Codex (OpenAI Platform)**: Users can add the GitHub repo marketplace immediately via `codex plugin marketplace add luaward/plugin`. To build the clean Portable Agent Plugins ZIP for `https://platform.openai.com/plugins`, run `python3 infra/scripts/build_openai_plugin_zip.py` from the monorepo root.
- **Official MCP Registry**: See `/home/luaward/packages/mcp/server.json` and publish from `packages/mcp` with `mcp-publisher publish`.
