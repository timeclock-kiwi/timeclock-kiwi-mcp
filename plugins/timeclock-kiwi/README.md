# Timeclock.Kiwi

Ask about your team's hours, rosters, time off and jobs in [Timeclock.Kiwi](https://timeclock.kiwi), and make changes, from your AI agent.

Timeclock.Kiwi is time clock, rostering and leave software for teams that clock in on a kiosk, phone or browser. This plugin connects the Timeclock.Kiwi MCP server (`https://timeclock.kiwi/mcp`).

## Before you start

- You need a Timeclock.Kiwi account. Sign up is free at https://timeclock.kiwi.
- The first time a tool is used, a browser window asks you to sign in to Timeclock.Kiwi and allow access. Nothing else to set up: no API key.

## You stay in control

- The agent acts as you, with your permissions. Admins see the whole company, managers the groups they manage, everyone else only their own times.
- Everyday changes are saved straight away and recorded in the company's audit log as made by you through the agent.
- Risky changes (deleting anything, permissions, pay rates, settings, publishing a roster, notifying staff, anything billed, sending to payroll) wait until you confirm them on a Timeclock.Kiwi page.
- Billing, closing the account, passwords, API keys and sign in security are never available to AI apps. Passwords, PINs and keys are never shown.
- You or an admin can disconnect the agent at any time in Settings > API.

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
| `search_portal_actions`, `describe_portal_action`, `run_portal_action` | Reach almost everything else in the Timeclock.Kiwi portal |
| `check_confirmation` | Check whether you have confirmed a risky change |

## Example prompts

- "Who is clocked in right now?"
- "How many hours did my team work last week?"
- "Show me the time off requests waiting for approval and approve Sam's."
- "Jordan forgot to clock out yesterday, they finished at 5pm. Fix it."
- "Add a 9 to 5 shift for Priya on Saturday in the Cafe roster."

## Support

- Setup guide: https://timeclock.kiwi/ai
- Email: support@timeclock.kiwi
- Privacy policy: https://timeclock.kiwi/privacypolicy
