# Rig Index MCP server

[Rig Index](https://rigindex.dev/?ref=github) is a directory of agent harnesses, agent infrastructure and MCP servers. A script starts each one, or connects to it, every week and records what happened: whether it answered, the tools it listed, and the date. Nobody pays to rank.

This repo is the public front door for its MCP server. The server is remote, read-only and needs no key.

```
https://rigindex.dev/mcp
```

## Connect

Claude Code:

```
claude mcp add --transport http rig-index https://rigindex.dev/mcp
```

Any client that reads an `mcpServers` block:

```json
{ "mcpServers": { "rig-index": { "type": "http", "url": "https://rigindex.dev/mcp" } } }
```

Try it without a client:

```
npx @modelcontextprotocol/inspector --server-url https://rigindex.dev/mcp --transport http
```

More ways to connect are on the [connect page](https://rigindex.dev/connect/?ref=github).

## Tools

| Tool | What it does |
|---|---|
| `search_listings` | Search listings. Ranks name hits first, then tool names, then maker and summary. |
| `get_listing` | One listing by slug, with its tool names and recent check history. |
| `find_by_tool` | Listings that recorded a tool whose name contains the text. |
| `recent_changes` | What changed in the last days: new listings, status changes, tool count changes, retirements. |
| `is_it_up` | The last recorded check status and date for a listing. Not a live probe. |

Every answer comes from the same data the site publishes. The server makes no calls out.

## Open data

- All live listings: https://rigindex.dev/index.json
- What changed this week: https://rigindex.dev/changes.xml
- New MCP servers: https://rigindex.dev/new.xml
- How a check works: https://rigindex.dev/methodology/

The data is CC BY 4.0: use it, and credit Rig Index.

## Is your tool listed?

Claiming a listing is free. What a maker gets is on [For makers](https://rigindex.dev/for-makers/?ref=github).

## Registry

Listed on the official MCP registry as `dev.rigindex/rig-index`. The entry is `server.json` in this repo.
