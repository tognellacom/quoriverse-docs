# MCP server (AI assistants)

Use Quoriverse directly from an AI assistant ("Make me a weekly plan for my brand with Quoriverse"), without opening the app.
The MCP server uses the same scopes, wallet, moderation, approval and limits as the API.

- **URL:** `https://app.quoriverse.com/mcp` (MCP over Streamable HTTP, JSON responses)
- **Authentication:** OAuth 2.1 sign-in with your Quoriverse account (ChatGPT, Claude web/app/desktop), or `Authorization: Bearer <API key>`
  (Claude Code, scripts) - create a key in the portal (Account -> API & integrations), see `authentication.md`.

## Set up in ChatGPT

Set up once on a computer at chatgpt.com, then use it in the app too (custom connectors cannot be added in the phone app).

1. On chatgpt.com open **Settings -> Connectors**. If custom connectors are hidden, switch on **Developer mode** under *Advanced*.
2. Choose **Create**. Name: `Quoriverse`. Paste the server address `https://app.quoriverse.com/mcp`. Authentication: **OAuth**.
3. Sign in to Quoriverse, check the permissions and press **Allow**.
4. In a chat, add Quoriverse via the **+** menu and ask: "Make a creator post about cold brew."

## Set up in Claude (web, app and desktop)

Works on the computer and in the Claude app on your phone.

1. Open **Settings -> Connectors** and choose **Add custom connector**.
2. Name: `Quoriverse`. Paste the server address `https://app.quoriverse.com/mcp`. Leave the OAuth fields empty.
3. Press **Connect**, sign in to Quoriverse, check the permissions and press **Allow**.
4. In a chat, switch the connector on and ask: "Make a creator post about cold brew."

After updates, reconnect the connector so new features appear. The same steps, with a copy button for the address, are in the portal under **Account -> API & integrations** (card "Connect with ChatGPT / Claude").

Team plans: an owner adds the connector for the organisation first; every member then signs in with their own Quoriverse account.

## What the consent page grants

The page shows the assistant's name, your workspace and the permissions (the same scopes as API keys: read runs, start runs and approve, read brands, read the wallet).
Starting runs uses your credit. **Deny** connects nothing: the assistant receives `access_denied` and no data is shared.
Connected assistants are listed under **Account -> API & integrations** with their last use. **Disconnect** revokes all tokens at once; the assistant's next call
gets `401` and it asks you to sign in again. Runs started this way show **via ChatGPT** or **via Claude** (otherwise **via AI assistant**) in your wallet history.

## OAuth details (for client authors)

- Discovery: `/.well-known/oauth-protected-resource` and `/.well-known/oauth-authorization-server`; a `401` from `/mcp` carries `WWW-Authenticate: Bearer resource_metadata="..."`.
- Dynamic client registration (RFC 7591) at `/oauth/register`: public clients only, redirect URIs must be `https` (desktop apps may use `http` on a loopback address).
- Authorization code with **PKCE (S256 only)** at `/oauth/authorize`, tokens at `/oauth/token`, revocation at `/oauth/revoke`.
- Access tokens last 1 hour; refresh tokens last 30 days and rotate on every use (a replayed refresh token or authorization code revokes the connection).
- OAuth tokens work on `/mcp` only, not on `/api/v1`.

## Set up in Claude Code (API key)

```
claude mcp add --transport http quoriverse https://app.quoriverse.com/mcp --header "Authorization: Bearer YOUR_API_KEY"
```

## Set up in Claude Desktop with an API key

Without the connector flow above you can add the server to `claude_desktop_config.json` (Settings -> Developer -> Edit Config). Claude Desktop starts local servers, so it uses the `mcp-remote` bridge:

```json
{
  "mcpServers": {
    "quoriverse": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://app.quoriverse.com/mcp", "--header", "Authorization: Bearer ${QUORIVERSE_API_KEY}"],
      "env": {"QUORIVERSE_API_KEY": "YOUR_API_KEY"}
    }
  }
}
```

Restart Claude Desktop afterwards. Other agents: point any MCP client that supports Streamable HTTP and custom headers at the URL above.

## Tools

| Tool | Scope | What it does |
| --- | --- | --- |
| `list_brands` | `brands:read` | Your brands with their channels |
| `list_flows` | `runs:read` | Built-in flows and your own chains, each with its input fields |
| `estimate` | `runs:read` | Price in CHF rappen before you start |
| `start_run` | `runs:write` | Starts a flow; the estimate is reserved in the wallet |
| `run_status` | `runs:read` | Status; a run that waits for approval includes the link to the approval in the portal |
| `get_result` | `runs:read` | Summary, texts and up to 8 small preview images shown inline in the chat (max. 768 px, JPEG); image links (valid 10 minutes), ZIP download link (valid 24 hours), portal link; approval link if it waits |
| `get_download` | `runs:read` | Download link for the ZIP (full-size images and texts, valid 24 hours) and the link to the run in the portal |
| `approve_run` | `runs:write` | Approves, optionally with `edits`; answers with the download link and a short summary |
| `reject_run` | `runs:write` | Rejects and releases the reservation |
| `list_contents` | `runs:read` | Finds earlier content (the "My content" gallery): filter by brand, flow, channel, status (`waiting`, `approved`, `published`) or search text; newest first, with title, excerpt, preview link and paging (`nextCursor`) |
| `wallet_balance` | `wallet:read` | Balance and reserved amount |

`tools/list` only shows the tools your key's scopes allow. Tools accept the stable flow ids from `workflows-and-ids.md`
(including the alias `content-recycling`) and return them in their answers. Own chains are listed with their input fields but cannot be started
through the API yet. Errors come back with the same codes as the API (`errors.md`), e.g. `insufficient_balance`.

## Carousel slides

For carousels the previews, image links and the ZIP show the slides **with the text on the image** (same layout and font as the portal), ready to post. Text edits from the approval (`approve_run` with `edits`, or the portal) are used. The image without text is available per image as `rawUrl` in the result (or `?raw=1` on the image link).

## Images in the chat

`get_result` returns the images twice: as MCP image content (`type: "image"`, base64, long edge at most 768 px, JPEG, aimed at under 150 KB, up to 8 in slide order) so ChatGPT and Claude show them inline without opening any address, and as links in the JSON. The download link and the portal link are also sent as `resource_link` content: the user opens them in their own browser. In the same way `get_download` and `approve_run` return the ZIP link. The server instructions tell the assistant to show the previews and offer the download link. The REST equivalent is `GET /api/v1/runs/{id}/result?previews=1` (`previewUrl` per image and a `download` object).

## Example prompts

- "Use Quoriverse to make a weekly plan for my brand about cold brew, show me the price first."
- "Start a creator post about our new menu, then show me the result and the approval link."
- "Turn this article into 4 posts with Quoriverse: <link>"
- "What is left in my Quoriverse wallet?"
- "Start `creator-post` for brand Mia (BRAND_ID) on Instagram about our new menu." (the portal's **Use in AI assistant** tab gives you this sentence with your real IDs)

Nothing is published without approval. 

## Privacy

The assistant provider (for example Anthropic) sees what you and the tools exchange: your prompts, brand details, generated texts and image links.
Quoriverse only sees the tool calls made with your key or connection. Use a key with the smallest scopes you need (for example `runs:read` only to look at results),
keep it secret, and revoke it in the portal if it leaks. Image links work without a key for 10 minutes and the download link for 24 hours, so do not share them.

## Result card in the chat (MCP App)

`get_result` points to the UI resource `ui://quoriverse/result` (`_meta.ui.resourceUri`, plus `openai/outputTemplate` for ChatGPT). Hosts that support MCP Apps show a Quoriverse card in the chat:

- title, brand, costs (estimated / so far), slides or posts with image and text (swipe, arrow buttons or arrow keys), caption and hashtags;
- **Approve** (shows the amount: "Approve – 73 Credits (CHF 0.73) will be charged"; a double click approves once), **Reject** (optional comment), **Edit text** (changes are sent as `edits` to `approve_run`), **Open in portal**;
- after approval: **Download ZIP** (signed link, valid 24 hours) and **Next post** (asks the assistant for the next post).

When the card opens it calls `get_result` once more with `inline: false` (no inline images): a reloaded chat replays the old answer, so this brings the current status (no Approve button on an approved run) and fresh image links (they are valid 10 minutes). A broken image triggers the same refresh.

The buttons only call `approve_run`, `reject_run`, `get_download` and `get_result` through the host, with the rights of your OAuth connection. A connection without `runs:write` can only read; the card says so. The resource has no keys in it, and its CSP allows only the Quoriverse domain. The card follows the language of the conversation (host locale), then the brand's language, then English (EN/DE).

Hosts without UI support get the same text, preview images and links as before; the tool answer is unchanged (the card data is in `_meta`). Help for ChatGPT/Claude: ask the assistant to "show the result", then use the buttons.
