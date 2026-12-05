# Directory listings

Drafts for listing StayAPI in AI-tool directories. Nothing here has been submitted. Every outside submission goes out publicly under a maintainer's GitHub account, so a maintainer reviews and submits each one by hand.

All listings point at the hosted MCP server `https://api.stayapi.com/mcp` (Streamable HTTP) with the user's API key in an `X-API-Key` header. Tools are discovered at runtime, so a new StayAPI tool needs no change here.

| Directory | Draft | Where it goes | How |
|---|---|---|---|
| Gemini CLI extension gallery | [`gemini-extension.json`](../../gemini-extension.json) (repo root) | this repository | No submission. See [Gemini CLI](#gemini-cli). |
| Docker MCP Catalog | [`docker/`](docker/) | PR to [docker/mcp-registry](https://github.com/docker/mcp-registry): `servers/stayapi/server.yaml`, `servers/stayapi/tools.json`, `servers/stayapi/readme.md` | See [Docker](#docker-mcp-catalog). |
| Kilo Marketplace | [`kilo/MCP.yaml`](kilo/MCP.yaml) | PR to [Kilo-Org/kilo-marketplace](https://github.com/Kilo-Org/kilo-marketplace): `mcps/stayapi/MCP.yaml` | See [Kilo](#kilo-marketplace). |
| Cline MCP Marketplace | [`cline/ISSUE.md`](cline/ISSUE.md), [`cline/logo.png`](cline/logo.png) | Issue on [cline/mcp-marketplace](https://github.com/cline/mcp-marketplace/issues/new?template=mcp-server-submission.yml) | Paste the draft into the form and drag in the logo. |
| Roo Code | [`roo/ISSUE.md`](roo/ISSUE.md) | Nowhere for now | `RooCodeInc/Roo-Code` is archived and accepts no issues. |

## Gemini CLI

The [gallery](https://geminicli.com/extensions/browse/) crawls public GitHub repositories daily. A repository is listed when it has a `gemini-extension.json` at its root and the `gemini-cli-extension` topic ([docs](https://geminicli.com/docs/extensions/releasing/)). After this file is on `main`, add the topic:

```bash
gh repo edit stayapi/agent-skill --add-topic gemini-cli-extension
```

If the listing hasn't appeared after 24–48 hours, check that GitHub code search has indexed the manifest: `gh api 'search/code?q=repo:stayapi/agent-skill+filename:gemini-extension.json' --jq .total_count` must print 1.

The extension adds the MCP server and asks for the API key at install (stored in the system keychain, `sensitive: true`). Gemini CLI loads `skills/stayapi/SKILL.md` on its own as an agent skill, so the manifest needs no `contextFileName`. That would put the whole skill into every session.

Keep `version` equal to the `version` in `.claude-plugin/plugin.json` and the release tag. Gemini shows it as the installed version.

Gemini CLI installs from the latest GitHub release when there is one. Our releases have exactly one file, `stayapi.skill`, and Gemini treats a single file as the extension archive. It can't unpack a `.skill` file, so it asks to install with `git clone` instead. Answering yes works. To skip that prompt, every release would need a second file: Gemini then falls back to the source archive, which has `gemini-extension.json` at its root.

## Docker MCP Catalog

Format: [CONTRIBUTING.md, "Adding a Remote MCP Server"](https://github.com/docker/mcp-registry/blob/main/CONTRIBUTING.md#-adding-a-remote-mcp-server). This is a remote server with an API key header (the same pattern as the `apify` and `short-io` entries), so it has no `oauth` block and no `dynamic` block.

1. Fork `docker/mcp-registry` and copy this folder's three files into `servers/stayapi/`.
2. Check it: `task validate -- --name stayapi` (needs Go, Task, and `npx prettier` for the YAML check).
3. Test it in Docker Desktop: `task catalog -- stayapi`, `docker mcp catalog import $PWD/catalogs/stayapi/catalog.yaml`, `docker mcp server enable stayapi`, set the `stayapi.api_key` secret, then `docker mcp gateway run` and call a tool. Finish with `docker mcp catalog reset`.
4. Open the PR, then send test credentials through Docker's form: https://forms.gle/6Lw3nsvu2d6nFg8e6

What goes in the test-credentials form (never in a repository or PR):

- Server: `stayapi`, plus the PR link.
- Credential: a StayAPI API key from a separate reviewer account created for Docker, not a personal or internal key. It goes in the `stayapi.api_key` secret, which Docker sends as the `X-API-Key` header. Revoke it after the review.
- How to test: call `booking_lookup_destination` with `query: "Lisbon"`, then `booking_search_hotels` with a returned `dest_id` and dates. Each successful call uses one unit of that account's quota, so give the account enough quota for a review.

## Kilo Marketplace

Format: [CONTRIBUTING.md, "Contributing MCP Servers"](https://github.com/Kilo-Org/kilo-marketplace/blob/main/CONTRIBUTING.md#contributing-mcp-servers). Category `search` ("information retrieval"), because none of the seven allowed categories is travel.

1. Fork `Kilo-Org/kilo-marketplace` and copy `kilo/MCP.yaml` to `mcps/stayapi/MCP.yaml`.
2. Check it from `bin/`: `pnpm install`, `pnpm exec tsx generate-mcps-marketplace.ts`, `pnpm test`, `pnpm run typecheck:mcps`.
3. Open the PR.

Kilo can also install a companion skill with an MCP server (`skills: [stayapi]`), but the skill would first have to be imported into their marketplace with their `add-remote-skill` tooling. That would be a separate PR, so this draft leaves it out.
