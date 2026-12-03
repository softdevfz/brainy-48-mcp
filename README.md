# Brainy 48 MCP Server

Brainy 48 builds custom, model-agnostic AI automations deployed in your own cloud accounts for companies of 10 to 200 people in the UAE and Spain.  
It offers a free 48-hour diagnosis (parallel team interviews, map of repetitive hours, and a fixed quote) plus a free receipt-to-Excel tool with no sign-up required.

## Endpoint

- **URL:** `https://48.brainy.ae/mcp`
- **Transport:** Streamable HTTP (`POST`)
- **Authentication:** None (public, read-only tools)
- **Official MCP Registry:** `ae.brainy/brainy-48` ([server.json](server.json))
- **Glama:** [![Brainy 48 MCP connector](https://glama.ai/mcp/connectors/ae.brainy/brainy-48/badges/score.svg)](https://glama.ai/mcp/connectors/ae.brainy/brainy-48)

## Tools

See the [Brainy 48 website](https://48.brainy.ae) and [AI cost calculator](https://48.brainy.ae/ai-costs) for current rates and catalogue details.

| Tool | Description | Required arguments |
| --- | --- | --- |
| `list_automations` | Lists catalogue automations, current rates on the site, and estimated delivery days for the UAE or Spain. | `country` (`"UAE"` \| `"Spain"`), `language` (`"en"` \| `"es"`) |
| `estimate_diagnosis` | Compares the 48-hour parallel diagnosis against sequential interviews and checks 10+ team eligibility. | `country`, `language`, `team_size` (`integer`, 1–100000) |
| `request_free_diagnosis` | Returns eligibility conditions and a pre-filled WhatsApp link for owners or general managers to request the free diagnosis or a quote. | `country`, `language`, `team_size` (`integer`, 1–100000) |
| `receipts_to_spreadsheet_free` | Returns the free receipt-to-Excel tool URL, usage limits, and privacy details. | None |
| `compare_ai_seat_costs` | Compares 12-month AI seat subscription costs against owning a custom automation across supported currencies. | `country`, `language`, `people`, `plan`, `billing` (`"annual"` \| `"monthly"`), `automation_id`, `runs_per_month`, `model` |

Allowed values for `plan`, `automation_id` and `model`, and the limits for `people` and `runs_per_month`, are in the input schema returned by `tools/list`.

## Connect

### Claude Desktop

Add this to your `claude_desktop_config.json` (see [examples/claude_desktop_config.json](examples/claude_desktop_config.json)):

```json
{
  "mcpServers": {
    "brainy-48": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://48.brainy.ae/mcp"
      ]
    }
  }
}
```

### Cursor

Add this to `.cursor/mcp.json` (see [examples/cursor_mcp.json](examples/cursor_mcp.json)):

```json
{
  "mcpServers": {
    "brainy-48": {
      "url": "https://48.brainy.ae/mcp"
    }
  }
}
```

### VS Code

Add this to `.vscode/mcp.json` (see [examples/vscode_mcp.json](examples/vscode_mcp.json)):

```json
{
  "servers": {
    "brainy-48": {
      "type": "http",
      "url": "https://48.brainy.ae/mcp"
    }
  }
}
```

### curl

Run `initialize` and `tools/list` against `https://48.brainy.ae/mcp` (see [examples/curl.sh](examples/curl.sh)):

```bash
curl -sS -X POST https://48.brainy.ae/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"curl-example","version":"1.0.0"}}}'

curl -sS -X POST https://48.brainy.ae/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-03-26" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
```

## Links

- Website: https://48.brainy.ae
- Developer documentation: https://48.brainy.ae/developers
- LLMs index: https://48.brainy.ae/llms.txt
- Privacy: https://48.brainy.ae/privacy

## Maintainer & License

Maintained by **SOFT DEV FZ LLC** (Fujairah, UAE).

This repository holds documentation and client configuration only, released under the [MIT License](LICENSE). The server itself is hosted by Brainy 48 and its source code is not published.
