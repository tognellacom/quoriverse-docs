---
title: Use Quoriverse through the API
summary: Start flows from Make, Zapier, n8n or your own scripts.
order: 11
group: faq
---
With the API you start a flow from another tool instead of clicking in the portal. Everything you can do in the portal works the same way: the cost is reserved, the result waits for your approval.

1. Open [Account](#/account) and then **API & integrations**. Create a key and copy it right away: it is shown only once.
2. Open a flow under **Flows**. Each flow shows its **API ID** with a copy button.
3. Press **Use in API**. You get a ready-made curl example for exactly this flow. It contains the placeholder `$QUORIVERSE_API_KEY`, never your real key. Store your key in that environment variable.
4. Every result shows its **run ID**. Copy it when you poll the status or contact support.

The full reference with all endpoints is at [the API docs](https://app.quoriverse.com/docs/api).
