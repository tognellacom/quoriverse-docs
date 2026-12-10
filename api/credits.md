# Credits and costs

- Money is always an **integer in CHF rappen** (`estimateRappen`, `balanceRappen`). 100 rappen = 1 CHF = 100 credits.
- Get the price first: `GET /workflows/{id}/estimate` (optional `quality`, `count`, `brandId`, `channels`, `languages`).
- `POST /runs` **reserves** the estimate in the wallet. If the balance is too low it answers `402 insufficient_balance` and starts nothing.
- When the result is delivered, the actual cost is charged and the rest of the reservation is released. A failed run costs nothing.
  `run.billing` shows `estimateRappen`, `costRappen` and `settled`.
- `GET /wallet` shows the balance, `GET /wallet/transactions` the history. Top up in the portal.
- Retrying a start with the same `Idempotency-Key` never reserves twice, see [Limits](limits.md).
