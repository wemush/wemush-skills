# Changelog

## 2.1.0 (2026-11-28)

### Added

- Preview skills `wemush-workflows`, `wemush-grow-operations` and
  `wemush-label-printing`, covering the 37 preview tools on the WeMush MCP server:
  workflows and template authoring, check-ins, tracking templates, the dashboard,
  forecasts, production goals, lab and contamination metrics, grow operations, grow
  rooms and alerts, notifications, label templates and print links.
- `create_specimen` in `wemush-specimen-batches`, and `create_strain` and
  `propose_species` in `wemush-mycology-assistant`, all marked preview.
- A preview tools section in `REFERENCE.md`.

### Changed

- The assistant's routing table, scopes and tiers include the preview tools.
- `wemush-wols-labels` points to `wemush-label-printing` for making labels.

## 2.0.0 (2026-11-28)

### Added

- Claude Code marketplace (`.claude-plugin/marketplace.json`) with one `wemush`
  plugin, installable from Claude Code, GitHub Copilot CLI and APM.
- `.mcp.json` in the plugin, connecting `https://wemush.com/mcp`.
- Skills: `wemush-grow-logging`, `wemush-specimen-batches`, `wemush-grow-health`,
  `wemush-harvests` and `wemush-wols-labels`, covering the bulk, audit, triage,
  derive, harvest, comparison and undo tools added to the WeMush MCP server since 1.0.
- WOLS 1.5.0 label guidance and a quick reference.
- `AGENTS.md`, with `CLAUDE.md` and `.github/copilot-instructions.md` pointing to it.

### Changed

- `wemush-mycology-assistant` moved to `plugins/wemush/skills/` and was rewritten for
  the current server: endpoint, scopes, tiers, error codes, prompts and resources.
- `REFERENCE.md` lists the 50 public tools with their current parameters.

### Removed

- The SSE connection instructions. The server is Streamable HTTP only.

## 1.0.0

- First release: the `wemush-mycology-assistant` skill.
