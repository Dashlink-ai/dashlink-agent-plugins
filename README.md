# Dashlink MCP

Official [Model Context Protocol](https://modelcontextprotocol.io/) server for [Dashlink](https://dashlink.ai). Connect Claude Code, Cursor, Gemini CLI, Cline, GitHub Copilot, ChatGPT and other MCP clients to Dashlink to create and manage short links, QR codes, campaigns and App Dynamic Links, and to query analytics.

This repository holds the install manifests for the hosted Dashlink MCP server. It contains no server code.

- **Remote (recommended):** `https://mcp.dashlink.ai/mcp` (Streamable HTTP). Sign in with Dashlink OAuth: you sign in to Dashlink, choose an organization and approve access. No API key is needed. Clients that cannot use OAuth can send a Dashlink REST API key in the `X-API-Key` header instead.
- **Local (stdio):** `npx -y @dashlink-ai/mcp` with a Dashlink REST API key in the `DASHLINK_API_KEY` environment variable. This needs Node.js 20 or later.

<p align="center"><img src="assets/logo.png" alt="Dashlink logo" width="128" height="128"></p>

## Before you start

- **OAuth:** a Dashlink account. On first connect, sign in to Dashlink in the browser, choose the organization and select **Allow**.
- **API key:** create a `dlk_live_...` key in the [Dashlink dashboard](https://app.dashlink.ai) under **Settings → API Keys**.
- Check that the server is up: `curl -sS https://mcp.dashlink.ai/health`

Setup guides for each client: [Dashlink MCP documentation](https://docs.dashlink.ai/dashlink-mcp).

## Claude Code

Add the Dashlink plugin marketplace and install the plugin:

```bash
claude plugin marketplace add Dashlink-ai/dashlink-agent-plugins
claude plugin install dashlink@dashlink
```

Or add the remote server directly:

```bash
claude mcp add --transport http dashlink https://mcp.dashlink.ai/mcp
```

Then run `/mcp` in Claude Code, choose **dashlink** and sign in to Dashlink.

To use an API key instead:

```bash
claude mcp add dashlink --transport http https://mcp.dashlink.ai/mcp \
  --header "X-API-Key: dlk_live_..."
```

Guide: [Claude Code](https://docs.dashlink.ai/dashlink-mcp/connect/claude-code)

## Cursor

Add the server to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "dashlink": {
      "url": "https://mcp.dashlink.ai/mcp"
    }
  }
}
```

Open **Cursor Settings → MCP**, find **dashlink** and sign in to Dashlink.

To use an API key instead, add a header:

```json
{
  "mcpServers": {
    "dashlink": {
      "url": "https://mcp.dashlink.ai/mcp",
      "headers": { "X-API-Key": "dlk_live_..." }
    }
  }
}
```

Local stdio instead of the remote server:

```json
{
  "mcpServers": {
    "dashlink": {
      "command": "npx",
      "args": ["-y", "@dashlink-ai/mcp"],
      "env": { "DASHLINK_API_KEY": "dlk_live_..." }
    }
  }
}
```

Guide: [Cursor](https://docs.dashlink.ai/dashlink-mcp/connect/cursor)

## Gemini CLI

Install the extension:

```bash
gemini extensions install https://github.com/Dashlink-ai/dashlink-agent-plugins
```

Or add the server to `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "dashlink": {
      "httpUrl": "https://mcp.dashlink.ai/mcp"
    }
  }
}
```

Restart Gemini CLI, run `/mcp auth dashlink` and sign in to Dashlink.

## Cline

Add the server to Cline's MCP settings (`cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "dashlink": {
      "type": "streamableHttp",
      "url": "https://mcp.dashlink.ai/mcp"
    }
  }
}
```

Then authorize **dashlink** in Cline's MCP panel and sign in to Dashlink. See [llms-install.md](llms-install.md) for agent-guided setup.

## Local stdio (any MCP client)

```json
{
  "mcpServers": {
    "dashlink": {
      "command": "npx",
      "args": ["-y", "@dashlink-ai/mcp"],
      "env": { "DASHLINK_API_KEY": "dlk_live_..." }
    }
  }
}
```

## Official MCP Registry

Registry metadata for Dashlink MCP is in [server.json](server.json). The [Official MCP Registry](https://registry.modelcontextprotocol.io) and the GitHub MCP Registry are used by clients such as VS Code and GitHub Copilot to discover MCP servers.

## Verify

Ask your agent: **List my Dashlink shortlinks.** If the connection fails, see [Troubleshooting](https://docs.dashlink.ai/dashlink-mcp/troubleshooting).

## Links

- Website: https://dashlink.ai
- Documentation: https://docs.dashlink.ai/dashlink-mcp
- Sign in with OAuth: https://docs.dashlink.ai/dashlink-mcp/oauth
- Privacy: https://dashlink.ai/privacy
- Terms: https://dashlink.ai/terms
- Contact: https://dashlink.ai/contact

## License

Apache-2.0. See [LICENSE](LICENSE).
