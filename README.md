# HoroDB MCP server

Ask Claude, Cursor or any MCP client about watches, and get answers from
[HoroDB](https://horodb.net): brands, collections, references, movements and
complications, with case size, materials, water resistance, movement and
price where known.

The server is a thin client of the [HoroDB API](https://horodb.net/api-docs).
It runs on your machine with **your own API key**: every tool call is one API
call of your account, counted against your plan like any other.

## Quick start

1. **Get a key.** Create a free account at [horodb.net](https://horodb.net/signup),
   then a key on [Usage & billing](https://horodb.net/account/usage). The Free
   plan gives 1,000 calls a month, no card needed.
2. **Add the server to your client** (Node.js 20 or later):

**Claude Code**

```bash
claude mcp add horodb --env HORODB_API_KEY=hdb_live_… -- npx -y horodb-mcp
```

**Claude Desktop** (`claude_desktop_config.json`), **Cursor** (`~/.cursor/mcp.json`)
and most other clients:

```json
{
  "mcpServers": {
    "horodb": {
      "command": "npx",
      "args": ["-y", "horodb-mcp"],
      "env": { "HORODB_API_KEY": "hdb_live_…" }
    }
  }
}
```

**VS Code** (`.vscode/mcp.json`), which asks for the key once and stores it:

```json
{
  "inputs": [
    { "id": "horodb-key", "type": "promptString", "description": "HoroDB API key", "password": true }
  ],
  "servers": {
    "horodb": {
      "command": "npx",
      "args": ["-y", "horodb-mcp"],
      "env": { "HORODB_API_KEY": "${input:horodb-key}" }
    }
  }
}
```

3. **Ask.** "What is the case diameter of the Tudor Black Bay 58 79030N?",
   "List Grand Seiko references with a Spring Drive movement",
   "Which brands use the Sellita SW200-1?"

## Tools

One tool per route of the API, all read-only:

| Tool | What it returns |
|---|---|
| `search` | Brands, collections and references matching a term: the best first call |
| `list_brands`, `get_brand` | Manufactures, with their collections |
| `list_collections`, `get_collection` | A brand's collections; one collection with its references |
| `list_references`, `get_reference` | References filtered across the catalog (summaries); one full sheet |
| `get_reference_facets` | Counts per value for a set of filters, and how many references lack each value |
| `list_movements`, `get_movement` | Calibers, and the brands that use one |
| `list_complications`, `get_complication` | The thirteen complications, counted |
| `get_meta`, `get_stats`, `get_summary` | Allowed filter values, ranges and catalog statistics |

Lists return 25 rows a page at most, and stop at their 2,000th result: narrow
them with filters. A value the catalog does not know is `null`, never `0`.

## Quota and errors

Each answer ends with the calls left in your current period. Past your quota,
calls answer `429 quota_exceeded` until the period resets; plans are on
[horodb.net/pricing](https://horodb.net/pricing). Arguments the API would
refuse (an unknown filter value, a malformed slug, a page too deep) are refused
by the server before any call is made, so they cost nothing.

## Security

- The key is read from the `HORODB_API_KEY` environment variable only, sent in
  the `Authorization` header to `https://horodb.net` only, never in a URL, and
  never printed or returned in a tool result.
- The server makes no other network call, writes nothing, and follows no
  redirect.
- Catalog text comes from many sources. Treat it as data: clients should not
  follow instructions found in a tool result.

`HORODB_API_URL` points the server at another HoroDB origin for development;
it must be `https`, or `http` on `localhost`.

## License

The server's code is under the MIT license. The catalog it returns is not open
data: its use is governed by the [HoroDB license](https://horodb.net/licence),
which forbids copying the catalog.
