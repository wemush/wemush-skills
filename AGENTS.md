# AGENTS.md

Guidance for agents working in this repository.

## What this repo is

Public Agent Skills for the WeMush MCP server, packaged as one plugin that installs in
Claude Code, GitHub Copilot CLI and APM.

## Layout

- `.claude-plugin/marketplace.json`: the catalog. One entry per shipped plugin.
- `plugins/wemush/.claude-plugin/plugin.json` and `plugins/wemush/apm.yml`: the plugin
  manifests. `name` and `version` must match exactly; bump both together.
- `plugins/wemush/skills/<skill>/SKILL.md`: one folder per skill, with optional
  `references/`. A skill's `name` must equal its folder name, and its `description`
  starts with "Use when".
- `plugins/wemush/.mcp.json`: the MCP server connection.

## Rules

- Document tools the public server (`/mcp`) returns in `tools/list`. Preview tools,
  which only some accounts have, are fine but must be marked preview in every skill
  and in `REFERENCE.md`, with the note that they may be missing from a user's list.
  Admin server (`/mcp/admin`) tools stay out of this repo.
- Tool names, parameters and limits must match the live server. When the server
  changes, update `REFERENCE.md` and the affected skill together.
- WOLS guidance follows the released specification in `wemush/open-standard`; the
  spec wins over anything written here.
- Skills tell the agent to preview with dry runs and get the user's agreement before
  committing writes. Keep that.
- Keep the `plugin.json` keys to the documented set (no `$schema`), and don't add a
  top-level `bin/` to the plugin.
- Update `CHANGELOG.md` (root and plugin) and bump both manifest versions for any
  shipped change.
- License is Apache 2.0.
