# Ancor OS MCP server

Ancor OS is agency management software for creative, marketing and digital agencies with 10 to 100 people: projects, timesheets, team capacity, client approvals and invoices in one place, with live margin on every job.

This repository documents the Ancor OS MCP server, a hosted remote server that lets AI assistants (Claude, Cursor, VS Code and other MCP clients) read an agency's clients, projects, tasks, time, deliverables, invoices and capacity, and make a few safe changes such as creating a task or logging time. There is nothing to install or run: you connect to the hosted endpoint with an API key.

## Endpoint and auth

| | |
|---|---|
| URL | `https://getancor.com/api/mcp` |
| Transport | Streamable HTTP, stateless. Send JSON-RPC requests with POST. The server keeps no session and opens no SSE stream. |
| Auth | `Authorization: Bearer YOUR_ANCOR_API_KEY` (an Ancor API key, which starts with `ak_`) |

Without a key, a client can initialize and list the tools, but every tool call is refused. The key's scopes decide which tools it sees: a tool the key cannot use is not listed.

## How to get a key

1. The API and the MCP server are switched on per agency on request. Email hello@getancor.com from your Ancor workspace to ask.
2. An owner or admin then creates a key in Ancor under **Settings, Integrations**, and picks its scopes. Money fields (invoice amounts, deal values) need the finance scope.
3. Keep the key out of shared files. The examples below read it from an environment variable or a prompt.

Don't have Ancor yet? See https://getancor.com. One flat price per team, from $99 a month, with a 14-day free trial.

## Connect

Replace `YOUR_ANCOR_API_KEY` with your key, or set the `ANCOR_API_KEY` environment variable.

### Claude Desktop

Claude Desktop connects to remote servers with a header through [`mcp-remote`](https://www.npmjs.com/package/mcp-remote). Add this to `claude_desktop_config.json` ([file](examples/claude_desktop_config.json)):

```json
{
  "mcpServers": {
    "ancor": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://getancor.com/api/mcp",
        "--header",
        "Authorization: Bearer ${ANCOR_API_KEY}"
      ],
      "env": {
        "ANCOR_API_KEY": "YOUR_ANCOR_API_KEY"
      }
    }
  }
}
```

The same command works for any client that runs local stdio servers.

### Claude Code

```bash
claude mcp add --transport http ancor https://getancor.com/api/mcp --header "Authorization: Bearer $ANCOR_API_KEY"
```

### Cursor

Add this to `~/.cursor/mcp.json` or `.cursor/mcp.json` in a project ([file](examples/cursor-mcp.json)):

```json
{
  "mcpServers": {
    "ancor": {
      "url": "https://getancor.com/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_ANCOR_API_KEY"
      }
    }
  }
}
```

### VS Code

Add this to `.vscode/mcp.json` ([file](examples/vscode-mcp.json)). VS Code asks for the key once and stores it securely:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "ancor-api-key",
      "description": "Ancor API key",
      "password": true
    }
  ],
  "servers": {
    "ancor": {
      "type": "http",
      "url": "https://getancor.com/api/mcp",
      "headers": {
        "Authorization": "Bearer ${input:ancor-api-key}"
      }
    }
  }
}
```

### Check the connection

```bash
curl -s -X POST https://getancor.com/api/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Tools

19 tools: 15 read only and 4 that write. The write tools change the agency's workspace, so a good client asks the person before calling them. Lists are newest first and page with `limit` (up to 50) and `cursor` (pass back `next_cursor`).

| Tool | What it does | Read or write |
|---|---|---|
| `list_clients` | The agency's clients. Filter by part of the name. | Read |
| `find_client` | One client by its exact name (any case), or null. | Read |
| `list_projects` | Projects (engagements). Filter by client, status (active, completed, on_hold) or part of the name. | Read |
| `get_project` | One project by id. | Read |
| `list_tasks` | Tasks. Filter by project, assignee, status (todo, in_progress, review, done) or part of the title. | Read |
| `my_work` | Open tasks assigned to the person who issued the API key. | Read |
| `get_task` | One task by id. | Read |
| `list_time_entries` | Logged time (hours per person per day). Filter by person, project, task and date range. | Read |
| `list_deliverables` | Deliverables and their review status (draft, in_review, revision_requested, approved, archived). | Read |
| `list_invoices` | Invoices with number, status and dates. Amounts only for keys with the finance scope. | Read |
| `list_deals` | The sales pipeline: deals and their stage. Values only for keys with the finance scope. | Read |
| `list_team_members` | Active team members with their role. Use the ids to assign tasks or log time. | Read |
| `over_capacity_next_week` | People booked past their capacity in the coming Monday to Sunday week, and how far over. | Read |
| `project_margin` | One project's margin: budget, spend so far, projected total and margin against target. | Read |
| `judgement_feed` | What Ancor thinks needs doing now, ranked, each with the evidence behind it and a suggested action. | Read |
| `create_task` | Create a task on a project, with optional assignee, estimate, dates, description and priority. | Write |
| `log_time` | Log hours for a team member on a task for a day. Same rules as the timesheet: no future days, at most 24 hours a day, not into a submitted or approved week. | Write |
| `create_client_request` | Log something a client asked for on a project, as a draft change request the team checks against the SOW. No price is set. | Write |
| `add_comment` | Add an internal team comment to a task, written as the person who issued the key. | Write |

Each tool's full input schema is returned by `tools/list`.

## Notes

- **Stateless.** Every request stands alone; there is no session to keep open.
- **Rate limited per key.** 60 requests a minute by default.
- **Money needs the finance scope.** Without it, invoice amounts and deal values are left out.
- **Scopes decide the tool list.** If a tool is missing, the key does not have the scope for it.
- **Data and privacy.** Agency data is hosted in Mumbai, India (Google Cloud asia-south1).

## Registry

- Official MCP Registry name: `com.getancor/ancor-os`, version 1.0.0
- Registry entry: https://registry.modelcontextprotocol.io/v0/servers?search=com.getancor
- Published manifest: [server.json](server.json)
- Docs and integrations: https://getancor.com/integrations
- Website: https://getancor.com

## Support

Email hello@getancor.com.

## License

The documentation and examples in this repository are under the [MIT License](LICENSE). The Ancor OS service itself is proprietary.
