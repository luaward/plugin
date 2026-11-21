# Developing and Releasing the Luaward Official Plugin

This package bundles Luaward's hosted OAuth 2.1 MCP server (`https://luaward.com/mcp`), `luaward-workspace` and `luaward-live-qa` skills, safety rules (`rules/AGENTS.md`), and marketplace metadata.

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
- `rules/AGENTS.md`: Safety guardrails (untrusted game output handling, `run_and_collect` + `cleanup_run`, `gui_snapshot(diff_from="last")`, draft-first builds).
- `skills/luaward-workspace/SKILL.md`: Workspace, build promotion, license keys, and error triage workflows.
- `skills/luaward-live-qa/SKILL.md`: Live game QA, profiling, UI automation, and Roblox Studio bridge workflows.
- `.claude-plugin/marketplace.json`: Marketplace catalog metadata for Claude Code (`/plugin marketplace add luaward/antigravity-plugin`).

## Antigravity Partner Marketplace release checklist

Before publishing to `github.com/luaward/antigravity-plugin` and submitting to the Antigravity Partner Marketplace:

1. Run `agy plugin validate . --strict --json` and confirm 0 errors and 0 warnings.
2. Install locally and verify the logo, display name (`Luaward`), and all 3 `suggestedPrompts` render cleanly on both dark and light themes.
3. Complete a fresh OAuth sign-in via **Authenticate** on `https://luaward.com/mcp` and verify cloud tools appear in `tools/list`.
4. Test `list_projects`, `list_my_scripts`, and `list_sessions` against a live workspace, restart Antigravity, and verify token refresh/reconnect succeeds.
5. Bump `version` in `plugin.json` on each release, tag in Git (`v0.2.6`), and keep `packages/mcp/server.json` in sync for the Official MCP Registry (`mcp-publisher publish`).

## Publishing to other marketplaces

- **Claude Code Marketplace**: Host this directory at `github.com/luaward/antigravity-plugin`; users can install via `/plugin marketplace add luaward/antigravity-plugin`.
- **Official MCP Registry**: See `/home/luaward/packages/mcp/server.json` and publish from `packages/mcp` with `mcp-publisher publish`.
- **VS Code / OpenVSX (Cursor & Windsurf)**: See `/home/luaward/packages/vscode` (`luaward-vscode`) and publish with `vsce publish` / `ovsx publish`.
