# Magic Hands

**Let your AI see your screen, click, type and run commands on your own computer, from anywhere.**

Magic Hands connects ChatGPT, Claude, Gemini, Grok, Cursor, VS Code and any MCP client to your own Windows, Mac or Linux PC. Ask from any chat, even on your phone. Your AI takes a screenshot, clicks, types, opens websites and checks a fresh screenshot after each step. It can also run terminal commands and read and write files for coding.

Website: https://getmagichands.github.io/?utm_source=github

## Connect it

Connector URL (remote MCP, Streamable HTTP, OAuth sign-in):

```
https://magic-hands-public-mcp.vercel.app/mcp
```

| App | How |
| --- | --- |
| Claude (web, desktop, mobile) | Settings > Connectors > Add custom connector, paste the URL |
| ChatGPT | Settings > Apps, add the URL as a custom connector |
| Cursor / VS Code | Add to your MCP config (below) |
| Cline | Ask Cline to follow [llms-install.md](llms-install.md) |
| Gemini CLI | `gemini extensions install https://github.com/Getmagichands/magic-hands` |
| Grok Build | Install "Magic Hands" from the Grok Build Directory |

```json
{
  "mcpServers": {
    "magic-hands": {
      "url": "https://magic-hands-public-mcp.vercel.app/mcp"
    }
  }
}
```

Then say **"connect my PC"**. You get a one-click setup link:

- **Windows:** the Microsoft Store opens. Click Get, then Open, and accept the pop-up.
- **Mac / Linux:** copy one line into Terminal. On a Mac, a small Magic Hands window walks you through two switches.

Watch setup: https://getmagichands.github.io/go?utm_source=github

## What people use it for

- Tech help done for you: settings, Wi-Fi, printers, updates, a slow PC.
- Office work: copy spreadsheet rows into web forms, fill out applications, organize files.
- Web tasks in your own browser with your own logins: invoices, orders, listings, dashboards.
- Coding on your own machine: run tests, fix bugs, use git.
- From your phone: check a download or render, close a frozen app, see your screen.

## Safety

- Your AI only controls computers you pair, and you can disconnect any time ("disconnect my computer").
- It checks with you before sending, buying, posting or deleting anything.
- Results are returned once and then purged from the service.

Privacy: https://getmagichands.github.io/privacy · Terms: https://getmagichands.github.io/terms · Support: https://getmagichands.github.io/support

## Pricing

Free to start: 1,000 screen actions, then 300 more every month, plus 2,500 coding actions a month. No card needed. Pro is $14.99/month (founder price) for unlimited use.

## Tools

`list_devices`, `create_pairing_code`, `device_status`, `execute_gui_actions` (screenshot, click, type, key, open_url, sleep), `run_command`, `read_file`, `write_file`, `list_files`, `analyze_video`, `command_status`, `cancel_command`, `revoke_device`, `usage_status`, `get_profile`.

Magic Hands is a hosted service. This repository holds setup instructions and directory listing files; the service code is not published here.

Official MCP Registry: `io.github.Getmagichands/magic-hands`
