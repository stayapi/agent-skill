# StayAPI Agent Skill

[![mcptry status and score](https://mcptry.com/badge/com.stayapi/mcp.svg)](https://mcptry.com/servers/com.stayapi/mcp)

An [agent skill](https://docs.claude.com/en/docs/claude-code/skills) that teaches AI assistants to fetch **live hotel, vacation-rental, and restaurant data** through [StayAPI](https://stayapi.com): Booking.com, Airbnb, Expedia, Vrbo, Google Hotels, Google Travel, Google Flights (preview: one-way fares and date calendars), Google Reviews, TripAdvisor, Agoda, Trip.com, Ctrip, HolidayCheck (hotel-name search, details, reviews), Accor (ALL), Radisson, Marriott Bonvoy, Hilton, IHG, Wyndham, Hyatt (URL resolution, award rooms, points calendar), WeHotel (Jin Jiang), MakeMyTrip India, and OpenTable.

With the skill installed, prompts like these just work:

> *"Find the top hotels in Lisbon for Sep 11–13 with prices"*
> *"Get the 20 most recent guest reviews for this Booking.com hotel"*
> *"What do Google reviews say about the Bellagio?"*
> *"Find Alexa Hotel on HolidayCheck, then get its details and newest reviews"*
> *"Find Hilton hotels in London and get starting cash room rates for my dates"*
> *"Get Hyatt room rates for my stay dates"*
> *"Which OpenTable restaurants near the Eiffel Tower have a table for 4 tonight?"*

The skill guides the assistant to the right StayAPI capability — over the [MCP server](https://stayapi.com/docs/mcp) when connected, or the plain REST API otherwise — and encodes the gotchas that trip up agents (signed destination IDs, stay-total vs nightly prices, per-platform sort parameters, URL-vs-ID resolution costs). HolidayCheck includes hotel-name search, strict URL-to-UUID resolution, property details, and guest reviews.

## Requirements

A StayAPI account — sign up at [stayapi.com](https://stayapi.com). In Claude on the web, desktop, or mobile, add the StayAPI connector and sign in; no key needed. Elsewhere, copy your API key from the dashboard. The skill never asks you to paste the key into files or chats; it reads the `STAYAPI_API_KEY` environment variable or uses your already-configured MCP connector.

## Install

### Claude Code (plugin marketplace)

```
/plugin marketplace add stayapi/agent-skill
/plugin install stayapi@stayapi
```

### Claude Code / any skills-aware agent (manual)

Copy `skills/stayapi/` into your skills directory, e.g.:

```bash
git clone https://github.com/stayapi/agent-skill.git
cp -R agent-skill/skills/stayapi ~/.claude/skills/stayapi
```

### Claude.ai / Claude Desktop

Download `stayapi.skill` from the [latest release](https://github.com/stayapi/agent-skill/releases/latest) and upload it under **Settings → Capabilities → Skills**.

For live data, also add the StayAPI connector: **Settings → Connectors → Add custom connector**, URL `https://api.stayapi.com/mcp`, then **Connect** and sign in to StayAPI.

### Gemini CLI

```bash
gemini extensions install https://github.com/stayapi/agent-skill
```

Paste your API key when the CLI asks for it. The extension adds the StayAPI MCP server and loads this skill. Gemini CLI first tries the latest GitHub release, whose only file is the Claude `stayapi.skill` package. If it then offers to install with `git clone` instead, answer yes.

### Cline, Kilo Code and other MCP clients

Add the remote MCP server `https://api.stayapi.com/mcp` (Streamable HTTP) with your key in an `X-API-Key` header. [`llms-install.md`](llms-install.md) has the steps and a Cline config.

## What's inside

```
skills/stayapi/
├── SKILL.md                  # triggers, auth rules, transport selection, core workflow guide
└── references/
    ├── agent-discovery.md    # capability discovery and endpoint selection
    ├── constraints.md        # dates, occupancy, pagination, and platform limits
    ├── identifiers.md        # platform identifier formats and resolution rules
    ├── workflows.md          # worked MCP and REST workflows
    └── tools.md              # full MCP tool catalog and corresponding REST endpoints
```

The skill contains documentation only — all data comes from your StayAPI account, billed one quota unit per successful call, same as the REST API.

## Versioning

Releases are tagged (`v0.1.0`, …) with a packaged `.skill` file attached. The skill is developed and validated alongside the StayAPI codebase; this repository is its public distribution home.

## Publish to ClawHub

For maintainers. ClawHub releases every published skill under **MIT-0**, the same licence as this repository. From the repository root on `main`, dry-run first, then publish:

```bash
npm i -g clawhub && clawhub login
V="$(sed -n 's/^version: //p' skills/stayapi/SKILL.md)"   # ClawHub would otherwise start a new skill at 1.0.0
clawhub skill publish ./skills/stayapi --slug stayapi --name "StayAPI" --version "$V" --categories integrations,research,lifestyle --topics "hotels,travel,booking,reviews,mcp" --dry-run
clawhub skill publish ./skills/stayapi --slug stayapi --name "StayAPI" --version "$V" --categories integrations,research,lifestyle --topics "hotels,travel,booking,reviews,mcp"
```

## Links & support

- Documentation: https://stayapi.com/docs
- MCP setup guide: https://stayapi.com/docs/mcp
- Support: info@stayapi.com

Licensed under [MIT-0](LICENSE) (MIT No Attribution).
