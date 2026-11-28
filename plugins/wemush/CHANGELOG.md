# Changelog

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
