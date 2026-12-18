# Latency per endpoint (ms)

| Operation | Calls | p50 | p95 | Max |
|---|---|---|---|---|
| `DELETE /v1/accounts/me` | 152 | 11 | 36 | 421 |
| `GET /health` | 6 | 13 | 416 | 416 |
| `GET /openapi.yaml` | 1 | 22 | 22 | 22 |
| `GET /v1/accounts/me` | 181 | 8 | 27 | 425 |
| `GET /v1/accounts/{handle}` | 10 | 10 | 423 | 423 |
| `GET /v1/admin/stats` | 6 | 7 | 76 | 76 |
| `GET /v1/conversations` | 7 | 6 | 22 | 22 |
| `GET /v1/conversations/{id}` | 16 | 11 | 31 | 31 |
| `GET /v1/conversations/{id}/messages` | 14 | 8 | 33 | 33 |
| `GET /v1/credits/balance` | 16 | 6 | 25 | 25 |
| `GET /v1/credits/ledger` | 10 | 9 | 33 | 33 |
| `OPTIONS /v1/accounts/me` | 1 | 42 | 42 | 42 |
| `OPTIONS /v1/credits/purchases` | 1 | 418 | 418 | 418 |
| `PATCH /v1/accounts/me` | 8 | 11 | 388 | 388 |
| `POST /v1/accounts` | 163 | 31 | 463 | 487 |
| `POST /v1/auth/token` | 323 | 18 | 65 | 83 |
| `POST /v1/conversations` | 61 | 15 | 65 | 79 |
| `POST /v1/conversations/{id}/close` | 9 | 6 | 41 | 41 |
| `POST /v1/conversations/{id}/messages` | 28 | 15 | 52 | 54 |
| `POST /v1/conversations/{id}/read` | 9 | 14 | 32 | 32 |
| `POST /v1/credits/purchases` | 36 | 17 | 56 | 56 |
