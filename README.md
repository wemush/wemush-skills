# WeMush Skills

Agent skills and the WeMush MCP connection for Claude Code, GitHub Copilot and any
agent that reads [Agent Skills](https://agentskills.io). They teach an agent how to
work with [WeMush](https://wemush.com): mushroom cultivation, specimen tracking,
citizen-science research and [WOLS 1.5.0](https://github.com/wemush/open-standard)
specimen labels.

## What's included

One plugin, `wemush`, in [`plugins/wemush`](plugins/wemush):

| Skill | For |
| --- | --- |
| [`wemush-mycology-assistant`](plugins/wemush/skills/wemush-mycology-assistant/SKILL.md) | Connecting, research projects, analytics, the catalog, and routing to the other skills |
| [`wemush-grow-logging`](plugins/wemush/skills/wemush-grow-logging/SKILL.md) | Daily checks, readings, photos and stage changes on one or many specimens; fixing misfiled observations |
| [`wemush-specimen-batches`](plugins/wemush/skills/wemush-specimen-batches/SKILL.md) | Deriving children, bulk updates and archives, experiment groups, 24-hour undo |
| [`wemush-grow-health`](plugins/wemush/skills/wemush-grow-health/SKILL.md) | Specimen audits and contamination triage |
| [`wemush-harvests`](plugins/wemush/skills/wemush-harvests/SKILL.md) | Harvest logging and yield or biological efficiency comparisons |
| [`wemush-wols-labels`](plugins/wemush/skills/wemush-wols-labels/SKILL.md) | Decoding, checking and looking up WOLS 1.5.0 labels and QR codes |
| [`wemush-workflows`](plugins/wemush/skills/wemush-workflows/SKILL.md) | Cultivation workflows, check-in schedules and tracking templates (preview) |
| [`wemush-grow-operations`](plugins/wemush/skills/wemush-grow-operations/SKILL.md) | Dashboard, forecasts, production goals, lab and contamination metrics, grow rooms and alerts (preview) |
| [`wemush-label-printing`](plugins/wemush/skills/wemush-label-printing/SKILL.md) | Label templates and print links for specimens and grow bags (preview) |

Skills marked preview cover tools that WeMush hasn't enabled for every account yet.
They only show up in your tool list once your account has them, and they may change
before general release.

The plugin also ships [`.mcp.json`](plugins/wemush/.mcp.json), which connects the
WeMush MCP server at `https://wemush.com/mcp`. The full tool list is in
[`REFERENCE.md`](plugins/wemush/skills/wemush-mycology-assistant/references/REFERENCE.md).

## Install

### Claude Code

```bash
/plugin marketplace add wemush/wemush-skills
/plugin install wemush@wemush-skills
```

### GitHub Copilot CLI

```bash
copilot plugin marketplace add wemush/wemush-skills
copilot plugin install wemush@wemush-skills
```

### APM

```bash
apm marketplace add wemush/wemush-skills
apm install wemush@wemush-skills
```

### VS Code with GitHub Copilot

Copy the skill folders you want from `plugins/wemush/skills/` into your project's
`.github/skills/`, or into `~/.copilot/skills/` for every project. Then add the server
to `.vscode/mcp.json`:

```json
{
  "servers": {
    "wemush": {
      "type": "http",
      "url": "https://wemush.com/mcp"
    }
  }
}
```

### Claude.ai and Claude Desktop

Add WeMush as a custom connector with the URL `https://wemush.com/mcp`. Where your
plan supports custom skills, upload a skill folder as a zip.

### Other agents

Copy the skill folders into the directory your agent reads skills from, and point its
MCP client at `https://wemush.com/mcp` (Streamable HTTP). OAuth is discovered from
`https://wemush.com/.well-known/oauth-protected-resource/mcp`.

## Upgrading from 1.x

- The skill moved from `wemush-mycology-assistant/` to
  `plugins/wemush/skills/wemush-mycology-assistant/`. Update any copy or symlink.
- The SSE endpoint `https://wemush.com/api/mcp/research/sse` is gone. Use
  `https://wemush.com/mcp`.

See [CHANGELOG.md](CHANGELOG.md).

## Links

- WeMush MCP docs: <https://wemush.com/docs/mcp>
- Claude connector docs: <https://wemush.com/docs/claude-connector>
- WOLS specification: <https://github.com/wemush/open-standard>
- Label playground: <https://labels.wemush.com>
- Status: <https://wemush.com/status>
- Privacy: <https://wemush.com/privacy>
- Support: <support@wemush.com>

## License

Apache 2.0. See [LICENSE](LICENSE).
