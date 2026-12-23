# Magic Hands: setup for AI agents (Cline and others)

Magic Hands is a hosted MCP server. There is nothing to clone, build or run, and no API key.

1. Add this entry to the MCP settings file. Keep any servers that are already there.

```json
{
  "mcpServers": {
    "magic-hands": {
      "type": "streamableHttp",
      "url": "https://magic-hands-public-mcp.vercel.app/mcp"
    }
  }
}
```

**Cline command line:** do not create the file by hand. Run this one command, which saves it in the right place:

```bash
cline mcp add magic-hands https://magic-hands-public-mcp.vercel.app/mcp --transport streamableHttp --yes
```

**Cline in VS Code:** edit the existing settings file, not a new file in the project folder. The user can open it from Cline's MCP Servers panel with **Configure MCP Servers**.

If your app does not know `"type"`, leave that line out.

2. The server answers `401` until the user signs in. That is expected. Ask the user to press **Authenticate** next to `magic-hands` in the MCP servers list. A browser page opens where they create a free account or sign in.
3. When it shows as connected, call `list_devices`. If it is empty, call `create_pairing_code` with the user's platform (`windows`, `macos`, `linux` or `android`) and give them the `setup_link`.
4. When they say it is connected, call `list_devices` again, then `execute_gui_actions` with one `screenshot` step to check it works.

Ask the user before anything that sends messages, buys, posts publicly or deletes.
