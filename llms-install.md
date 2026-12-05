# Installing the StayAPI MCP server (for AI agents)

StayAPI is a hosted (remote) MCP server at `https://api.stayapi.com/mcp`, using the Streamable HTTP transport. There is nothing to clone, build or run locally.

1. Ask the user for their StayAPI API key. They copy it from the dashboard at https://stayapi.com after signing up. Never guess a key, and never commit it to a repository.
2. Add the server to the MCP client's settings, with the key in the `X-API-Key` header.

   Cline (`cline_mcp_settings.json`). Keep `"type": "streamableHttp"`: without it Cline assumes the older SSE transport.

   ```json
   {
     "mcpServers": {
       "stayapi": {
         "type": "streamableHttp",
         "url": "https://api.stayapi.com/mcp",
         "headers": {
           "X-API-Key": "YOUR_STAYAPI_API_KEY"
         },
         "disabled": false
       }
     }
   }
   ```

   Other clients take the same three values: the URL, the Streamable HTTP transport, and the `X-API-Key` header.
3. Check the connection: the server's tools (for example `booking_lookup_destination`, `booking_search_hotels`, `airbnb_search_listings`) should appear. Call `booking_lookup_destination` with `query: "Lisbon"` and expect a list of destinations.

Each successful tool call uses one unit of the account's StayAPI quota. Listing tools is free.

For the full tool catalog and how to chain the tools, read [`skills/stayapi/SKILL.md`](skills/stayapi/SKILL.md) and [`skills/stayapi/references/tools.md`](skills/stayapi/references/tools.md). MCP setup guide: https://stayapi.com/docs/mcp
