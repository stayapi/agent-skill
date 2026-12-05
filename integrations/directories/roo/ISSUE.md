# Roo Code marketplace request (draft)

> **Can't be submitted now.** `RooCodeInc/Roo-Code` is archived on GitHub (read-only), so it doesn't accept new issues. The tracking issue [#5384](https://github.com/RooCodeInc/Roo-Code/issues/5384) has been closed since 2025-09-19. Keep this draft in case Roo opens a new channel.

Roo's form was **Marketplace Feedback** (`.github/ISSUE_TEMPLATE/marketplace.yml`): https://github.com/RooCodeInc/Roo-Code/issues/new?template=marketplace.yml. #5384 asked requests to mention it and to give the item name, description, repository URL, author, installation config and prerequisites. Everything below fits that form.

---

**Title**

```
Marketplace: add the StayAPI MCP server (live hotel and travel data)
```

**What kind of feedback?** Suggestion for new MCP server

**Item Type:** MCP Server

**Item Name:** StayAPI

**Description**

```
Please add StayAPI to the marketplace's MCP servers (tracking issue #5384).

StayAPI is a hosted (remote) MCP server for live hotel, vacation-rental and restaurant data: Booking.com, Airbnb, Expedia, Vrbo, Google Travel, Google Maps, TripAdvisor, Agoda, Trip.com, Ctrip, HolidayCheck, Kayak, hotel chains (Marriott Bonvoy, Hilton, IHG, Hyatt, Accor, Radisson, Wyndham) and OpenTable. Agents can search destinations, compare prices, check rooms and availability, and read photos and guest reviews.

- Repository: https://github.com/stayapi/agent-skill
- Author: StayAPI (https://stayapi.com)
- Docs: https://stayapi.com/docs/mcp
- Prerequisites: a StayAPI account and API key (https://stayapi.com). Each successful tool call uses one unit of the account's quota; listing tools is free.
```

**Additional Details**

````
Installation config (nothing to clone, build or run):

```yaml
id: stayapi
name: StayAPI
description: Live hotel, vacation-rental and restaurant data from Booking.com, Airbnb, Expedia, Vrbo, Google Travel, TripAdvisor, Agoda, Trip.com, hotel chains and OpenTable.
author: StayAPI
authorUrl: https://stayapi.com
url: https://github.com/stayapi/agent-skill
tags: [travel, hotels, reviews, remote]
prerequisites:
  - A StayAPI account and API key (stayapi.com)
content: |
  {
    "type": "streamable-http",
    "url": "https://api.stayapi.com/mcp",
    "headers": {
      "X-API-Key": "{{STAYAPI_API_KEY}}"
    }
  }
parameters:
  - name: StayAPI API Key
    key: STAYAPI_API_KEY
    placeholder: your_stayapi_api_key
```
````

**Checklist**

- [ ] I've searched existing issues for duplicates
