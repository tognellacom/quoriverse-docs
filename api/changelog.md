# Changelog

## Unreleased

- MCP server at `/mcp` (API key, same scopes): see `mcp.md`.
- MCP OAuth 2.1 sign-in for ChatGPT and Claude (discovery, dynamic client registration, PKCE, refresh tokens); connected assistants can be disconnected in the portal. OAuth tokens work on `/mcp` only.
- `GET /workflows?include=input` adds the input fields of own chains.

## 1.0.0

First public version of the Quoriverse API.

- API keys with scopes (`runs:read`, `runs:write`, `brands:read`, `wallet:read`).
- Flows: list, details, estimate. Brands and channels. Runs: start, status, result, images, decision, export. Wallet: balance and history.
- Stable ids, cursor pagination, idempotent run start, rate limit headers.
- OpenAPI 3.1 description (`openapi.yaml`).

Not yet: starting own chains through the API, webhooks.
