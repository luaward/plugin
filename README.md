# Luaward for Claude

Luaward connects Claude to your Luaward workspace so you can inspect protected Luau builds, manage license keys, review script errors, and test your own scripts in Roblox sessions that you connect. The plugin includes workspace and game testing skills and a remote MCP connection.

## Connect your workspace

Sign in through Luaward OAuth and choose an eligible Pro or Studio workspace where you are an owner or admin. Review the permissions on the consent page. In Luaward, open **AI & MCP** to manage or revoke the connection. Connect your own test game from **Test in game** before using its game tools.

Try asking Claude to show the latest build for a test script or summarize its recent errors. When you ask Claude to upload a new version, it can stage a draft for you to check before you publish it to players.

## Data handling

The plugin sends tool requests to `https://luaward.com/mcp` and returns the requested workspace or connected test session data to Claude. Workspace access depends on the permissions you approve. Uploading a script, managing a license, or controlling a connected test session requires the relevant write permission. Luaward explains its handling and retention of script data, test logs, and connection records in its privacy notice.

- [Workspace MCP documentation](https://luaward.com/docs/ai-tools/workspace-mcp)
- [Privacy notice](https://luaward.com/privacy)
- [Support](https://luaward.com/support)
