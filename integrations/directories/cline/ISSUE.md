# Cline MCP Marketplace submission (draft)

Open with the **MCP Server Submission** form: https://github.com/cline/mcp-marketplace/issues/new?template=mcp-server-submission.yml

Paste each part into the form field with the same name.

---

**Title**

```
[Server Submission]: StayAPI
```

**GitHub Repository URL**

```
https://github.com/stayapi/agent-skill
```

**Logo Image**

Drag in [`logo.png`](logo.png) from this folder (400×400 PNG, the StayAPI mark).

**Installation Testing**

- [ ] I have tested that Cline can successfully set up this server using only the README.md and/or llms-install.md file
- [ ] The server is stable and ready for public use

Tick both only after Cline has set StayAPI up from [`llms-install.md`](../../../llms-install.md) and called a tool.

**Additional Information**

```
StayAPI is a hosted (remote) MCP server for live hotel, vacation-rental and restaurant data: Booking.com, Airbnb, Expedia, Vrbo, Google Travel, Google Maps, TripAdvisor, Agoda, Trip.com, Ctrip, HolidayCheck, Kayak, hotel chains (Marriott Bonvoy, Hilton, IHG, Hyatt, Accor, Radisson, Wyndham) and OpenTable. Agents can search destinations, compare prices, check rooms and availability, and read photos and guest reviews.

Setup: nothing to clone, build or run. Add https://api.stayapi.com/mcp as a Streamable HTTP server ("type": "streamableHttp") with the user's StayAPI API key in an X-API-Key header. llms-install.md in the repository root has the exact Cline config.

Requirements: a StayAPI account (sign up at https://stayapi.com) and its API key. Each successful tool call uses one unit of the account's quota; listing tools is free.

The repository is the public home of the StayAPI agent skill (skills/stayapi/SKILL.md), which teaches agents which tool to use and how to chain them. Docs: https://stayapi.com/docs/mcp
```
