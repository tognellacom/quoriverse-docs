# MCP server (AI assistants)

Use Quoriverse directly from an AI assistant ("Make me a weekly plan for my brand with Quoriverse"), without opening the app.
The MCP server uses the same API keys, scopes, wallet, moderation, approval and limits as the API.

- **URL:** `https://app.quoriverse.com/mcp` (MCP over Streamable HTTP, JSON responses)
- **Authentication:** `Authorization: Bearer <API key>` - create a key in the portal (Settings -> API), see `authentication.md`.
- OAuth sign-in for ChatGPT and Claude on the web is not available yet; use an API key.

## Set up in Claude Code

```
claude mcp add --transport http quoriverse https://app.quoriverse.com/mcp --header "Authorization: Bearer YOUR_API_KEY"
```

## Set up in Claude Desktop

Add the server to `claude_desktop_config.json` (Settings -> Developer -> Edit Config). Claude Desktop starts local servers, so it uses the `mcp-remote` bridge:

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
| `get_result` | `runs:read` | Summary, texts and images as links (valid 10 minutes); approval link if it waits |
| `approve_run` | `runs:write` | Approves, optionally with `edits` |
| `reject_run` | `runs:write` | Rejects and releases the reservation |
| `wallet_balance` | `wallet:read` | Balance and reserved amount |

`tools/list` only shows the tools your key's scopes allow. Tools accept the stable flow ids from `workflows-and-ids.md`
(including the alias `content-recycling`) and return them in their answers. Own chains are listed with their input fields but cannot be started
through the API yet. Errors come back with the same codes as the API (`errors.md`), e.g. `insufficient_balance`.

## Example prompts

- "Use Quoriverse to make a weekly plan for my brand about cold brew, show me the price first."
- "Start a creator post about our new menu, then show me the result and the approval link."
- "Turn this article into 4 posts with Quoriverse: <link>"
- "What is left in my Quoriverse wallet?"

Nothing is published without approval. Runs started by an assistant show **via AI assistant** in your wallet history.

## Privacy

The assistant provider (for example Anthropic) sees what you and the tools exchange: your prompts, brand details, generated texts and image links.
Quoriverse only sees the tool calls made with your key. Use a key with the smallest scopes you need (for example `runs:read` only to look at results),
keep it secret, and revoke it in the portal if it leaks. Image links work without a key for 10 minutes, so do not share them.
