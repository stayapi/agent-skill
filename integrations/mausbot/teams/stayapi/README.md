# StayAPI Travel Data

Live hotel prices, availability, rooms, reviews and restaurant data from the major travel sites, through the StayAPI MCP server.

## Bot

- **StayAPI — Hotel and Travel Data Analyst**

## Skills

- **stayapi:** the StayAPI agent skill, copied from [stayapi/agent-skill](https://github.com/stayapi/agent-skill). Its reference files (tool catalog, workflows, identifiers, constraints) are linked from there.

## Setup

1. Create a StayAPI account at https://stayapi.com and copy your API key from the dashboard.
2. In MausBot, open **Plugins** and add an MCP server with the URL `https://api.stayapi.com/mcp`.
3. Authenticate with the header `X-API-Key: <your key>`. If the Plugins screen offers OAuth sign-in instead, sign in with your StayAPI account.
4. Add this bot with Import… and this folder's link.

Each successful call uses one unit of your StayAPI quota. The bot asks before runs of more than 10 calls. MCP setup for other clients: https://stayapi.com/docs/mcp.
