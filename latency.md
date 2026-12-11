# Latency per endpoint (ms)

| Operation | Calls | p50 | p95 | Max |
|---|---|---|---|---|
| `DELETE /v1/accounts/me` | 152 | 16 | 38 | 54 |
| `GET /health` | 6 | 69 | 368 | 368 |
| `GET /openapi.yaml` | 1 | 14 | 14 | 14 |
| `GET /v1/accounts/me` | 179 | 9 | 53 | 388 |
| `GET /v1/accounts/{handle}` | 10 | 13 | 32 | 32 |
| `GET /v1/admin/stats` | 6 | 12 | 22 | 22 |
| `GET /v1/conversations` | 7 | 21 | 34 | 34 |
| `GET /v1/conversations/{id}` | 16 | 13 | 43 | 43 |
| `GET /v1/conversations/{id}/messages` | 14 | 11 | 43 | 43 |
| `GET /v1/credits/balance` | 16 | 15 | 52 | 52 |
| `GET /v1/credits/ledger` | 10 | 19 | 49 | 49 |
| `OPTIONS /v1/accounts/me` | 1 | 365 | 365 | 365 |
| `OPTIONS /v1/credits/purchases` | 1 | 360 | 360 | 360 |
| `PATCH /v1/accounts/me` | 8 | 15 | 45 | 45 |
| `POST /v1/accounts` | 163 | 35 | 484 | 501 |
| `POST /v1/auth/token` | 323 | 23 | 71 | 112 |
| `POST /v1/conversations` | 61 | 22 | 52 | 109 |
| `POST /v1/conversations/{id}/close` | 9 | 10 | 56 | 56 |
| `POST /v1/conversations/{id}/messages` | 28 | 17 | 40 | 53 |
| `POST /v1/conversations/{id}/read` | 9 | 12 | 29 | 29 |
| `POST /v1/credits/purchases` | 36 | 30 | 68 | 71 |
