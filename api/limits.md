# Limits

## Rate limit

60 requests per minute per key. Every response has `X-RateLimit-Limit`, `X-RateLimit-Remaining` and
`X-RateLimit-Reset` (unix seconds). Above the limit the answer is `429 rate_limited` with `Retry-After` (seconds): wait that long, then retry.

## Pagination

List endpoints take `limit` (1-100, default 20; wallet transactions 1-50) and `cursor` and return
`{"data":[...],"nextCursor":"..."|null}`. Pass `nextCursor` as `cursor` until it is `null`.

## Idempotency

`POST /runs` accepts an `Idempotency-Key` header (1-128 characters: letters, digits, `-_.:`).
The same key with the same body returns the first response (header `Idempotent-Replayed: true`) and never starts a second run.
The same key with a different body answers `422 idempotency_key_reused`. Use a new key per intended run.

## Size

Request bodies are limited to 128 KB.
