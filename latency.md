# Latency per endpoint (ms)

| Operation | Calls | p50 | p95 | Max |
|---|---|---|---|---|
| `DELETE /v1/accounts/me` | 152 | 11 | 35 | 412 |
| `GET /health` | 6 | 13 | 379 | 379 |
| `GET /openapi.yaml` | 1 | 22 | 22 | 22 |
| `GET /v1/accounts/me` | 181 | 8 | 36 | 418 |
| `GET /v1/accounts/{handle}` | 10 | 10 | 423 | 423 |
| `GET /v1/admin/stats` | 6 | 8 | 16 | 16 |
| `GET /v1/conversations` | 7 | 11 | 18 | 18 |
| `GET /v1/conversations/{id}` | 16 | 11 | 93 | 93 |
| `GET /v1/conversations/{id}/messages` | 14 | 15 | 25 | 25 |
| `GET /v1/credits/balance` | 16 | 8 | 28 | 28 |
| `GET /v1/credits/ledger` | 10 | 8 | 29 | 29 |
| `OPTIONS /v1/accounts/me` | 1 | 347 | 347 | 347 |
| `OPTIONS /v1/credits/purchases` | 1 | 339 | 339 | 339 |
| `PATCH /v1/accounts/me` | 8 | 21 | 409 | 409 |
| `POST /v1/accounts` | 163 | 30 | 468 | 531 |
| `POST /v1/auth/token` | 323 | 16 | 65 | 118 |
| `POST /v1/conversations` | 61 | 18 | 74 | 88 |
| `POST /v1/conversations/{id}/close` | 9 | 6 | 50 | 50 |
| `POST /v1/conversations/{id}/messages` | 28 | 15 | 57 | 61 |
| `POST /v1/conversations/{id}/read` | 9 | 13 | 19 | 19 |
| `POST /v1/credits/purchases` | 36 | 16 | 100 | 101 |
