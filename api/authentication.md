# Authentication

Every request needs an API key in the `Authorization` header:

```
Authorization: Bearer qv_live_...
```

## Keys

- Create and revoke keys in the portal under **Settings → API**. The secret is shown once; we only store a hash.
- A key belongs to one workspace and can only reach objects of that workspace. Objects of other workspaces answer `404`.
- Use one key per integration so you can revoke it without breaking the others.
- Treat keys like passwords: never put them into client-side code or public repositories. A leaked key is revoked
  in the portal and stops working immediately (`401 api_key_revoked`).

## Scopes

| Scope | Allows |
| --- | --- |
| `runs:read` | List flows, estimates, list and read runs, results, images and exports |
| `runs:write` | Start runs, approve or reject |
| `brands:read` | Read brands and their channels |
| `wallet:read` | Read the credit balance and history |

A missing scope answers `403 insufficient_scope`. A missing or invalid key answers `401 invalid_api_key`.

## Image links

Result images carry a signed `url` that works **without** a key for 10 minutes (`urlExpiresAt`). Fetch the result again for fresh links. The ZIP link (`download.url`) and preview links work without a key too; the ZIP link is valid for 24 hours.
