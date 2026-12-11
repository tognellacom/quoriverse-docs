---
title: Use Quoriverse in ChatGPT or Claude
summary: Connect Quoriverse as a connector and start flows by chatting.
order: 12
group: faq
---
You can run Quoriverse from ChatGPT or Claude without copying an API key. You sign in with your Quoriverse account once and allow access.

**ChatGPT:** set up once on a computer at chatgpt.com, then use it in the app too.

1. On chatgpt.com open Settings › Connectors (switch on Developer mode under Advanced if custom connectors are hidden) and choose **Create**.
2. Name: Quoriverse. Paste the server address `https://app.quoriverse.com/mcp`. Authentication: OAuth.
3. Sign in to Quoriverse, check the permissions and press **Allow**. **Deny** connects nothing.
4. In a chat, add Quoriverse via the + menu and ask: "Make a creator post about cold brew."

**Claude** (computer and phone app): open Settings › Connectors, choose **Add custom connector**, name it Quoriverse, paste the address and leave the OAuth fields empty. Press **Connect**, sign in and press **Allow**, then switch the connector on in a chat.

The portal shows the same steps with a copy button under **Account › API & integrations**. In the portal, press **Use in API** on a flow and open **Use in AI assistant** to copy a ready-made sentence with your brand ID. After updates, reconnect the connector so new features appear.

Costs are reserved from your credit as in the portal, and nothing is published without your approval.

The assistant shows the generated images directly in the chat as small previews (up to 8, in slide order) and offers a download link: a ZIP with the full-size images and texts, valid for 24 hours, plus a link to the run in the portal. So you can check, approve and download without opening the portal. Open the links in your own browser; the assistant cannot open them itself.

Connected assistants are listed under **Account › API & integrations**, with the last time they were used. Press **Disconnect** to stop an assistant at once; it has to sign in again to continue. Runs started this way show "via ChatGPT" or "via Claude" in your credit history.

More details for developers: [MCP server documentation](https://github.com/tognellacom/quoriverse-docs/blob/main/mcp.md).

## Buttons in the chat

When your assistant shows the result, you see a Quoriverse card with the slides, caption and hashtags. Use **Approve** (the card shows the amount that will be charged), **Edit text**, **Reject** or **Open in portal**. After approval, **Download ZIP** gives you the files and **Next post** asks the assistant for the next one. If your app does not show cards, you get the previews and links as text, and you can say "approve" in the chat.
