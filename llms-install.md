# Install Dashlink MCP in Cline

Dashlink MCP is a hosted remote server. There is nothing to clone or build.

1. Open Cline's MCP settings (`cline_mcp_settings.json`) and add:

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

2. In Cline's MCP panel, authorize **dashlink**. Sign in to Dashlink in the browser, choose the organization and select **Allow**.

3. If OAuth is not available in your Cline version, use a Dashlink REST API key instead. Create a `dlk_live_...` key in the [Dashlink dashboard](https://app.dashlink.ai) under **Settings → API Keys**, then add it as a header:

   ```json
   {
     "mcpServers": {
       "dashlink": {
         "type": "streamableHttp",
         "url": "https://mcp.dashlink.ai/mcp",
         "headers": { "X-API-Key": "dlk_live_..." }
       }
     }
   }
   ```

4. Verify by asking: **List my Dashlink shortlinks.**

Documentation: https://docs.dashlink.ai/dashlink-mcp
