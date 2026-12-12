# Changelog

## Unreleased

- `GET /contents` and the MCP tool `list_contents`: find earlier content (the portal's "My content" gallery) by brand, flow, channel, status (`waiting`, `approved`, `published`) or search text, newest first with paging. Each entry has a title, a text excerpt, a preview link and the portal link. Content that is not approved shows `deleteOn` (its files are removed on that date).
- Portal card "Connect with ChatGPT / Claude" (Account -> API & integrations): server address with copy button and 4-step guides for ChatGPT (set up once on a computer) and Claude; the landing page section "Works in ChatGPT and Claude" links to the guide. `mcp.md` follows the same steps.
- Carousel slides now come with the text on the image (PNG, rendered on the server): image links, `get_result` previews and the ZIP (`images/01.png` …) are ready to post. `GET /runs/{id}/images/{shot}?raw=1` returns the image without text (`rawUrl` in the result). Edits from the approval are used.
- Carousel slide layout: the text sits at the top or bottom of the slide (`textZone` per slide in the plan, the image AI keeps that half calm) on a soft warm scrim instead of a dark box in the middle; the title slide sets the title about 1.6× larger than the subline. Cached slide PNGs are re-rendered.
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
