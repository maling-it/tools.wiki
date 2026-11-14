# Agent Support

Mools is built to be used by AI agents as well as people. The same tools are available four ways.

| Surface | What it is | Where |
| --- | --- | --- |
| `llms.txt` | A short summary of the site with links to every tool | https://maling-it.github.io/tools/llms.txt |
| `tools.json` | All pages plus the JSON Schema of every callable tool | https://maling-it.github.io/tools/tools.json |
| WebMCP | Tools registered in the browser through `navigator.modelContext` | Every page, in browsers that support it |
| MCP server | A stdio Model Context Protocol server | `mcp/server.js` in the repository |

Pages also use labeled form fields and `SoftwareApplication` JSON-LD, so browser agents can drive the UI directly.

## Running the MCP server

```bash
git clone https://github.com/maling-it/tools.git
cd tools
bun install
bun run mcp        # or: node mcp/server.js
```

Add it to your MCP client, for example Claude Desktop or Cursor:

```json
{ "mcpServers": { "mools": { "command": "node", "args": ["/absolute/path/to/tools/mcp/server.js"] } } }
```

The site has an **MCP Config Generator** tool that writes this snippet for Claude Desktop, Cursor, VS Code and Claude Code.

## What the server offers

- **Tools (79).** Encoding, converters, hashes, generators, calculators, formatters, bulk helpers and AI helpers. All are marked read-only. A few HTML and XML tools use `jsdom`, an optional dependency.
- **Prompts (24).** The prompt library as MCP prompts. Every `{{placeholder}}` becomes an optional argument.
- **Resources.** `mools://catalog` lists the web tools and `mools://prompts` contains the prompt library.

## Good to know

- Everything runs locally. The server makes no network calls.
- Tool results are plain text and usually ready to paste.
- Errors come back as MCP error results, not crashes.
- Tools such as the password generator return different output on every call, and their annotations say so.

## Adding a tool for agents

Add it to `src/lib/agentTools.js`. See [[Adding a Tool]].
