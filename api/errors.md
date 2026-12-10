# Errors

Errors always look like this, with the matching HTTP status:

```json
{"error":{"code":"insufficient_scope","message":"This API key does not have the required scope."}}
```

Codes are stable; messages are for humans and may change. Branch on `code`.

| Status | Codes | Meaning |
| --- | --- | --- |
| 400 | `invalid_input`, `invalid_json`, `json_required`, `invalid_query`, `invalid_cursor`, `idempotency_key_invalid`, `brand_required`, `profile_required` | The request is not valid |
| 401 | `invalid_api_key`, `api_key_revoked`, `invalid_link` | Key missing, wrong or revoked, or an image link is invalid or expired |
| 402 | `insufficient_balance` | Wallet does not cover the estimate |
| 403 | `insufficient_scope`, `content_blocked`, `workspace_review`, `wallet_debt` | Not allowed |
| 404 | `not_found`, `run_not_found`, `brand_not_found`, `workflow_not_found`, `image_not_found`, `channel_not_found`, `product_not_found`, `chain_not_found` | Not found (also objects of other workspaces) |
| 400 | `workflow_not_startable` | The flow cannot be started on its own (e.g. `product-copy`) |
| 405 | `method_not_allowed` | Wrong HTTP method for the path |
| 409 | `result_not_ready`, `not_approved`, `request_in_progress` | Conflict with the current state |
| 413 | `request_too_large` | Body too large |
| 422 | `idempotency_key_reused` | Same key, different body |
| 429 | `rate_limited` | Too many requests, see `Retry-After` |
| 501 | `not_implemented` | Starting own chains through the API is not available yet |
| 5xx | `internal_error`, `moderation_unavailable` | Our side; retry later, nothing was charged |
