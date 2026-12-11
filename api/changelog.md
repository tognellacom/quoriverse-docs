# Changelog

## Unreleased

- MCP server at `/mcp` (API key, same scopes): see `mcp.md`.
- MCP OAuth 2.1 sign-in for ChatGPT and Claude (discovery, dynamic client registration, PKCE, refresh tokens); connected assistants can be disconnected in the portal. OAuth tokens work on `/mcp` only.
- `GET /runs/{id}/result?previews=1` adds a small `previewUrl` per image (max 768 px, JPEG); the result always has a `download` object (signed ZIP link valid 24 hours, `GET /runs/{id}/download`, and the portal link). MCP `get_result` shows the previews inline, new tool `get_download`, `approve_run` returns the download link.
- `GET /workflows?include=input` adds the input fields of own chains.

## 1.0.0

First public version of the Quoriverse API.

- API keys with scopes (`runs:read`, `runs:write`, `brands:read`, `wallet:read`).
- Flows: list, details, estimate. Brands and channels. Runs: start, status, result, images, decision, export. Wallet: balance and history.
- Stable ids, cursor pagination, idempotent run start, rate limit headers.
- OpenAPI 3.1 description (`openapi.yaml`).

Not yet: starting own chains through the API, webhooks.
