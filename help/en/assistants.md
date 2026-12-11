---
title: Use Quoriverse in ChatGPT or Claude
summary: Connect Quoriverse as a connector and start flows by chatting.
order: 12
group: faq
---
You can run Quoriverse from ChatGPT or Claude without copying an API key. You sign in with your Quoriverse account once and allow access.

1. In ChatGPT or Claude (web or app), add a connector (a custom MCP connector) and enter the address `https://app.quoriverse.com/mcp`. In ChatGPT you may need to switch on developer mode first.
2. The assistant sends you to Quoriverse. Sign in if needed, check the assistant, workspace and permissions, and press **Allow**. **Deny** connects nothing.
3. Ask the assistant, for example: "Start `creator-post` for brand Mia on Instagram about cold brew." In the portal, press **Use in API** on a flow and open **Use in AI assistant** to copy a ready-made sentence with your brand ID.
4. Costs are reserved from your credit as in the portal, and nothing is published without your approval.

The assistant shows the generated images directly in the chat as small previews (up to 8, in slide order) and offers a download link: a ZIP with the full-size images and texts, valid for 24 hours, plus a link to the run in the portal. So you can check, approve and download without opening the portal. Open the links in your own browser; the assistant cannot open them itself.

Connected assistants are listed under **Account › API & integrations**, with the last time they were used. Press **Disconnect** to stop an assistant at once; it has to sign in again to continue. Runs started this way show "via ChatGPT" or "via Claude" in your credit history.

More details for developers: [MCP server documentation](https://github.com/tognellacom/quoriverse-docs/blob/main/mcp.md).
