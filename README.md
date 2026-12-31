# Luaward for Claude

Luaward connects Claude to your Luaward workspace so you can inspect protected Luau builds, manage license keys, review script errors, and test your own scripts in Roblox sessions that you connect. The plugin includes three skills for getting started, managing a workspace, and testing in a connected game. It uses Luaward’s hosted MCP service.

## Connect your workspace

Sign in through Luaward OAuth and choose a workspace you own or administer. The Free plan supports creating your first project. Pulse live testing is available on Pro and Studio. Review the permissions on the consent page. In Luaward, open **AI & MCP** to manage or revoke the connection. Connect your own test game from **Pulse** before using its game tools.

Try asking Claude to help create your first project. Confirm its name before Claude creates it. If you qualify for a 7-day Pro trial, Claude can point you to the [plans page](https://dash.luaward.com/dashboard?settings=billing/plans). The trial requires a card and renews as a paid subscription unless canceled before it ends.

You can also ask Claude to show the latest build for a test script or summarize its recent errors. When you ask Claude to upload a new version, it can stage a draft for you to check before you publish it to players.

## Data handling

The plugin sends tool requests to `https://luaward.com/mcp` and returns the requested workspace or connected test session data to Claude. Workspace access depends on the permissions you approve. Uploading a script, managing a license, or controlling a connected test session requires the relevant write permission. Luaward explains its handling and retention of script data, test logs, and connection records in its privacy notice.

- [Workspace MCP documentation](https://luaward.com/docs/ai-tools/workspace-mcp)
- [Privacy notice](https://luaward.com/privacy)
- [Support](https://luaward.com/support)
