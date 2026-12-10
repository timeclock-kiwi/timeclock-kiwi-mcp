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

**GitHub Copilot in VS Code** (agent mode): install Timeclock.Kiwi from the MCP servers list in the Extensions view, or add it to `.vscode/mcp.json`:

```json
{
  "servers": {
    "timeclock": { "type": "http", "url": "https://timeclock.kiwi/mcp" }
  }
}
```

Start the server, sign in to Timeclock.Kiwi in the browser window that opens, then ask Copilot Chat in agent mode.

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

**Any other MCP client**: add a remote (Streamable HTTP) server with the URL `https://timeclock.kiwi/mcp`.

## You stay in control

- The AI app acts as you, with your permissions. Admins see the whole company, managers the groups they manage, everyone else only their own times.
- Risky changes (deleting anything, permissions, pay rates, settings, publishing a roster, notifying staff, sending to payroll) wait until you confirm them on a Timeclock.Kiwi page.
- Billing, closing the account, passwords and sign in security are never available to AI apps.
- You or an admin can disconnect any AI app at any time in Settings > API.

## Tools

| Tool | What it does |
| --- | --- |
| `get_my_account` | Who you are, your company, today's date and timezone |
| `list_people`, `list_groups` | People and groups you can see |
| `get_live_status` | Who is clocked in, on a break or not started yet |
| `get_timesheets` | Worked times and hours for people, groups and pay periods |
| `get_roster` | Rostered shifts between two dates |
| `get_attendance_report` | No-shows, late starts, early finishes and missed clock outs against the roster |
| `list_time_off` | Time off requests and approved leave |
| `list_jobs` | Jobs with their budget, due date and hours logged |
| `review_time_off_request`, `add_time_off` | Approve or decline time off, or add approved time off |
| `fix_shift_times`, `add_worked_shift` | Fix a missed clock out, add worked time |
| `add_roster_shift`, `create_roster_week` | Add rostered shifts, or create a draft roster week (optionally copying another week) |
| `create_job`, `update_job` | Create or change jobs |
| `search_portal_actions`, `describe_portal_action`, `run_portal_action` | Reach almost everything else in the Timeclock.Kiwi portal: people, groups, kiosks, time off, tasks, visitors, safety and payroll exports |
| `check_confirmation` | Check whether you have confirmed a risky change |

## Example prompts

- "Who is clocked in right now?"
- "How many hours did my team work last week?"
- "Show me the time off requests waiting for approval and approve Sam's."
- "Jordan forgot to clock out yesterday, they finished at 5pm. Fix it."
- "Add a 9 to 5 shift for Priya on Saturday in the Cafe roster."
- "Who was late or didn't turn up for their shift this week?"

## What's here

| File | For |
| --- | --- |
| [`gemini-extension.json`](gemini-extension.json) | Gemini CLI extension |
| [`plugins/timeclock-kiwi/`](plugins/timeclock-kiwi) | Google Antigravity plugin |
| [`server.json`](server.json) | Official MCP Registry entry (`kiwi.timeclock/timeclock`) |

## Support

support@timeclock.kiwi · [Privacy policy](https://timeclock.kiwi/privacypolicy) · [Terms](https://timeclock.kiwi/terms)
