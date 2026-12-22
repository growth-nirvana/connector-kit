# Connector Kit for Growth Nirvana

Build a data connector for any source with your own Claude or Cursor. You write a small Python
connector with [aria-kit](https://pypi.org/project/aria-kit/); Growth Nirvana builds it, runs it in a
sandbox on a schedule, and loads it into your warehouse.

## Install

**Claude Code**

```
/plugin marketplace add growth-nirvana/connector-kit
/plugin install connector-kit@growth-nirvana-connector-kit
```

**Cursor:** copy `cursor/connector-kit.mdc` into your project's `.cursor/rules/`.

**Both need** the Growth Nirvana MCP connected at `https://mcp.growthnirvana.com/client/mcp` (in Claude: Settings → Connectors → Add custom connector; in Claude Code: `claude mcp add --transport http growth-nirvana https://mcp.growthnirvana.com/client/mcp`) and `pip install aria-kit`.

Then ask: "Build a connector for <source> in Growth Nirvana."

## What's here

- `plugins/connector-kit/skills/connector-kit/SKILL.md`: the workflow your agent follows.
- `cursor/connector-kit.mdc`: the same, as a Cursor rule.

The full reference is the MCP guide `get_guide("connector_kit")`.
