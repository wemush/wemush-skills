# WeMush plugin

Skills and the MCP connection for working with [WeMush](https://wemush.com) from
Claude Code, GitHub Copilot and APM. See the [repository README](../../README.md) for
every install option and the list of skills.

```bash
/plugin install wemush --marketplace wemush/wemush-skills
```

The plugin connects `https://wemush.com/mcp` through [`.mcp.json`](.mcp.json). The
first tool call opens WeMush's OAuth sign-in; approve the scopes the work needs.

- Privacy: <https://wemush.com/privacy>
- Terms: <https://wemush.com/terms>

License: Apache 2.0.
