# Quickstart: your first run in 5 minutes

You need a Quoriverse account with at least one brand and some credits.

## 1. Create an API key

In the portal open **Settings → API**, give the key a name, select the scopes
`runs:read`, `runs:write`, `brands:read` and `wallet:read`, and create it. The key
(`qv_live_...`) is shown **once**. Store it as an environment variable:

```bash
export QUORIVERSE_API_KEY="qv_live_..."
```

All requests go to `https://app.quoriverse.com/api/v1` and carry the header
`Authorization: Bearer <key>`.

## 2. Find your brand

```bash
curl -s https://app.quoriverse.com/api/v1/brands \
  -H "Authorization: Bearer $QUORIVERSE_API_KEY"
```

Copy the `id` of your brand from `data[0].id`. (With exactly one brand you can skip `brandId`.)

## 3. Ask for the price

```bash
curl -s "https://app.quoriverse.com/api/v1/workflows/creator-post/estimate?quality=standard" \
  -H "Authorization: Bearer $QUORIVERSE_API_KEY"
```

`estimate.estimateRappen` is the amount (integer CHF rappen) that a start reserves.

## 4. Start a run

```bash
curl -s -X POST https://app.quoriverse.com/api/v1/runs \
  -H "Authorization: Bearer $QUORIVERSE_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: my-first-run-1" \
  -d '{"workflow":"creator-post","brandId":"<brand id>","input":{"topic":"Cold brew tips"}}'
```

The answer is `202` with `run.id` and `run.status`. The run works in the background.

## 5. Wait, read the result, approve

Poll `GET /runs/{id}` until `status` is `awaiting_approval` (every 2-5 seconds is fine), then:

```bash
curl -s https://app.quoriverse.com/api/v1/runs/<run id>/result \
  -H "Authorization: Bearer $QUORIVERSE_API_KEY"

curl -s -X POST https://app.quoriverse.com/api/v1/runs/<run id>/decision \
  -H "Authorization: Bearer $QUORIVERSE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"decision":"approve"}'

curl -s -o post.zip https://app.quoriverse.com/api/v1/runs/<run id>/export \
  -H "Authorization: Bearer $QUORIVERSE_API_KEY"
```

## The same in JavaScript (Node 18+)

```javascript
const base = 'https://app.quoriverse.com/api/v1';
const headers = { Authorization: `Bearer ${process.env.QUORIVERSE_API_KEY}`, 'Content-Type': 'application/json' };
const call = async (path, options) => {
  const res = await fetch(base + path, { headers, ...options });
  const body = await res.json();
  if (!res.ok) throw new Error(`${body.error.code}: ${body.error.message}`);
  return body;
};

const { data: brands } = await call('/brands');
const { run } = await call('/runs', {
  method: 'POST',
  headers: { ...headers, 'Idempotency-Key': 'my-first-run-1' },
  body: JSON.stringify({ workflow: 'creator-post', brandId: brands[0].id, input: { topic: 'Cold brew tips' } }),
});

let status = run.status;
while (!['awaiting_approval', 'completed', 'failed', 'rejected'].includes(status)) {
  await new Promise((r) => setTimeout(r, 3000));
  status = (await call(`/runs/${run.id}`)).run.status;
}
const { result } = await call(`/runs/${run.id}/result`);
console.log(result);
await call(`/runs/${run.id}/decision`, { method: 'POST', body: JSON.stringify({ decision: 'approve' }) });
```

## The same in Python (3.9+, `pip install requests`)

```python
import os, time, requests

BASE = "https://app.quoriverse.com/api/v1"
S = requests.Session()
S.headers["Authorization"] = "Bearer " + os.environ["QUORIVERSE_API_KEY"]

def call(method, path, **kw):
    r = S.request(method, BASE + path, **kw)
    body = r.json()
    if not r.ok:
        raise RuntimeError(f'{body["error"]["code"]}: {body["error"]["message"]}')
    return body

brand_id = call("GET", "/brands")["data"][0]["id"]
run = call("POST", "/runs", headers={"Idempotency-Key": "my-first-run-1"},
           json={"workflow": "creator-post", "brandId": brand_id, "input": {"topic": "Cold brew tips"}})["run"]

while run["status"] not in ("awaiting_approval", "completed", "failed", "rejected"):
    time.sleep(3)
    run = call("GET", f'/runs/{run["id"]}')["run"]

print(call("GET", f'/runs/{run["id"]}/result')["result"])
call("POST", f'/runs/{run["id"]}/decision', json={"decision": "approve"})
```

## Next

[Authentication](authentication.md) · [Flows and ids](workflows-and-ids.md) · [Approval](approval.md) ·
[Credits](credits.md) · [Errors](errors.md) · [Limits](limits.md)
