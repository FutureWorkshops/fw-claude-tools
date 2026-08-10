# xero

FW Xero integration for Claude Code.

## What's in it

- **`fw-xero` MCP connection** — points at FW's hosted Xero MCP server (`https://xero-mcp.fws.io/mcp`). Auth is handled server-side.
- **`consolidated-pnl` skill** — combines P&L across a caller-supplied set of FW entities (FWL / FWE / FWSA) for a caller-supplied period. (Currently a stub — logic lands in a follow-up.)

## Install

From this marketplace:

```
/plugin marketplace add FutureWorkshops/fw-claude-tools
/plugin install xero@fw-claude-tools
```

## Notes

- The `.mcp.json` uses `type: "http"` against the server root. If the server expects a specific path (e.g. `/mcp`, `/sse`) or a different transport, update `plugins/xero/.mcp.json` accordingly.
