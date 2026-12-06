<img src="assets/logo.png" alt="Timeclock.Kiwi" width="96" align="right">

# Timeclock.Kiwi MCP server

Connect your AI assistant or coding agent to [Timeclock.Kiwi](https://timeclock.kiwi): ask about your team's hours, rosters, time off and jobs, and make changes with your own permissions.

The server is hosted, there's nothing to install or run:

```
https://timeclock.kiwi/mcp
```

It uses Streamable HTTP and OAuth 2.1. Your app registers itself and opens a browser window where you sign in to Timeclock.Kiwi and allow access. No API key. You need a Timeclock.Kiwi account, sign up is free at https://timeclock.kiwi.

This repository only holds the files AI apps and plugin marketplaces need to connect to it. The setup guide for every app is at **https://timeclock.kiwi/ai**.

## Connect

**Claude** (claude.ai, Claude Desktop): Settings > Connectors > Add custom connector, URL `https://timeclock.kiwi/mcp`.

**Claude Code**

```
claude mcp add --transport http timeclock https://timeclock.kiwi/mcp
```

**Gemini CLI**

```
gemini extensions install https://github.com/timeclock-kiwi/timeclock-kiwi-mcp
```

**Google Antigravity**: install the plugin in [`plugins/timeclock-kiwi`](plugins/timeclock-kiwi), or add a remote MCP server with the URL `https://timeclock.kiwi/mcp`.

**VS Code** (GitHub Copilot agent mode), in `.vscode/mcp.json`:

```json
{
  "servers": {
    "timeclock": { "type": "http", "url": "https://timeclock.kiwi/mcp" }
  }
}
```

**Any other MCP client**: add a remote (Streamable HTTP) server with the URL `https://timeclock.kiwi/mcp`.

## You stay in control

- The AI app acts as you, with your permissions. Admins see the whole company, managers the groups they manage, everyone else only their own times.
- Risky changes (deleting anything, permissions, pay rates, settings, publishing a roster, notifying staff, sending to payroll) wait until you confirm them on a Timeclock.Kiwi page.
- Billing, closing the account, passwords and sign in security are never available to AI apps.
- You or an admin can disconnect any AI app at any time in Settings > API.

The tools are listed in the [plugin README](plugins/timeclock-kiwi/README.md).

## What's here

| File | For |
| --- | --- |
| [`gemini-extension.json`](gemini-extension.json) | Gemini CLI extension |
| [`plugins/timeclock-kiwi/`](plugins/timeclock-kiwi) | Google Antigravity plugin |
| [`server.json`](server.json) | Official MCP Registry entry (`kiwi.timeclock/timeclock`) |

## Support

support@timeclock.kiwi · [Privacy policy](https://timeclock.kiwi/privacypolicy) · [Terms](https://timeclock.kiwi/terms)
