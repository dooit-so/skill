# Dooit skill

An [agent skill](https://code.claude.com/docs/en/skills) that teaches Claude to
plan your [Dooit](https://dooit.so) tasks – your lists and your Today –
capture new ones, and work a weekly review.

It works through Dooit's remote MCP server, so it reads and writes your real
tasks, in your own timezone, with your own permissions.

## Install

```sh
npx skills add dooit-so/skill
```

Then connect the MCP server once:

```sh
claude mcp add --transport http dooit https://app.dooit.so/mcp
```

Other clients (Claude Desktop, claude.ai, ChatGPT, Cursor) take the same URL as
a custom connector. Sign-in is OAuth – there is no API key to copy.

You need a [Dooit](https://app.dooit.so) Premium account ($5/month or
$50/year): the MCP connection is a Premium feature, for reads and writes alike.

## What it adds

The MCP server is the hands; this skill is the manual. It carries the things a
tool description can't: call `list_projects` before anything else and never
invent an id, derive dates from the user's timezone rather than your own, leave
a task undated rather than invent a date, add a whole brain dump in one call,
archive instead of delete, and the
named plays – *plan my day*, *plan my week*, *clear my day*, *weekly review*,
*capture this*.

## Links

- [MCP server](https://dooit.so/mcp) – connection guide, tools, limits
- [Agent guide](https://dooit.so/llm-info) – the same reference, written for LLMs

## License

MIT
