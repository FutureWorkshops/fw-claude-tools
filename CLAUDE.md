# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

The official Future Workshops Claude Code plugin marketplace. The marketplace manifest lives at `.claude-plugin/marketplace.json`; each plugin lives under `plugins/<name>/`.

## Layout

- `.claude-plugin/marketplace.json` — marketplace manifest. The `plugins` array must contain an entry for every plugin directory.
- `plugins/<name>/.claude-plugin/plugin.json` — per-plugin manifest.
- `plugins/<name>/.mcp.json` — MCP servers shipped by the plugin.
- `plugins/<name>/skills/<skill>/SKILL.md` — skills shipped by the plugin (namespaced as `/<plugin>:<skill>` once installed).

## Adding a plugin

Two coupled changes are always required:

1. New directory under `plugins/` with at minimum a `.claude-plugin/plugin.json`.
2. New entry in the `plugins` array of `.claude-plugin/marketplace.json` pointing at it (`"source": "./plugins/<name>"`).

Bump the relevant `version` field when shipping changes — installs only update on version bumps unless the entry omits `version` (which falls back to git-SHA-based updates).

## Verify a change locally

From any other directory, add this checkout as a marketplace and install the plugin:

```
/plugin marketplace add /Users/matt/Development/fw-plugins
/plugin install <name>@fw-plugins
```

Then check `/mcp` for any servers the plugin should register and `/plugin` for the plugin itself.
