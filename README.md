# fw-claude-tools

The official Future Workshops Claude Code plugin marketplace.

## Add the marketplace

```
/plugin marketplace add FutureWorkshops/fw-claude-tools
```

Then browse / install via `/plugin`.

## Plugins

| Plugin | Description |
| --- | --- |
| [`xero`](plugins/xero) | FW Xero MCP connection + finance skills (starting with consolidated P&L across FW entities). |

## Adding a new plugin

1. Create `plugins/<name>/` with at minimum `.claude-plugin/plugin.json`.
2. Add the plugin's MCP servers (`.mcp.json`), skills (`skills/<name>/SKILL.md`), agents, hooks etc. as needed.
3. Add a matching entry to the `plugins` array in [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json).
