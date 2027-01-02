# Transcript: Six concurrent duplicates: one purchase, five replays, one charge

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.IdempotencyTest#concurrentDuplicatesProduceOnePurchase` |
| Features | FEAT-IDEMP-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 17 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 486 | `qa-c2d2357d-b43c-4fd2-bcf9-cb4360e09451` |
| 5 | `POST /v1/auth/token` | 200 | 71 | `qa-c546e837-ad55-4bc1-b8a3-f6107e2c14e0` |
| 2 | `POST /v1/auth/token` | 200 | 89 | `qa-68022cd7-7fd9-4f52-ad82-c41ac34aab84` |
| 3 | `POST /v1/auth/token` | 200 | 82 | `qa-962f5627-6f5d-4a1f-bde0-29c4342735cb` |
| 4 | `POST /v1/auth/token` | 200 | 85 | `qa-bc2be918-e21b-49c9-9421-e40f80699c19` |
| 7 | `POST /v1/auth/token` | 200 | 74 | `qa-9794bef9-009f-43d4-91cf-bad35301a73f` |
| 6 | `POST /v1/auth/token` | 200 | 98 | `qa-58d02687-58c6-4500-9391-416e07dba674` |
| 11 | `POST /v1/credits/purchases` | 200 | 63 | `qa-aa8b518a-256d-4642-90c5-7f9178cb03f9` |
| 12 | `POST /v1/credits/purchases` | 200 | 65 | `qa-1019b6bf-a106-4bef-9fde-db10e6126fe7` |
| 13 | `POST /v1/credits/purchases` | 200 | 62 | `qa-0921be1e-fafa-4075-a762-6f3cce9b2205` |
| 8 | `POST /v1/credits/purchases` | 200 | 74 | `qa-e57b10e1-3cdc-4a19-b8cb-44126b7de86f` |
| 10 | `POST /v1/credits/purchases` | 200 | 63 | `qa-48cabd7f-b3ed-4de9-8b83-ef677f1ab88d` |
| 9 | `POST /v1/credits/purchases` | 201 | 75 | `qa-9ac403b2-39cb-4ead-944b-78937292f5af` |
| 14 | `POST /v1/auth/token` | 200 | 13 | `qa-0e97bad7-038c-45db-bf46-151bac600eef` |
| 15 | `GET /v1/credits/balance` | 200 | 16 | `qa-bd34399f-9bbd-4c78-93c1-d9e324df62ee` |
| 16 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-b3a3f2da-6085-4f76-9798-5e03f7bfb8f0` |
| 17 | `POST /v1/auth/token` | 401 | 12 | `qa-abbddada-a496-4cf4-a2e6-2d4da5d6f23f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c2d2357d-b43c-4fd2-bcf9-cb4360e09451

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2d2357d-b43c-4fd2-bcf9-cb4360e09451
Content-Type: application/json

--- request body ---
{"handle":"qa-0d54d8b0881d","displayName":"QA 0d54d8b0881d","password":"****","region":"eu"}

--- response: 201 in 486 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2d2357d-b43c-4fd2-bcf9-cb4360e09451
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-0d54d8b0881d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_56407435-55e9-4431-8d53-719baf4fd01f","handle":"qa-0d54d8b0881d","displayName":"QA 0d54d8b0881d","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.275363809Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-c546e837-ad55-4bc1-b8a3-f6107e2c14e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c546e837-ad55-4bc1-b8a3-f6107e2c14e0
Content-Type: application/json

--- request body ---
{"handle":"qa-0d54d8b0881d","password":"****"}

--- response: 200 in 71 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-c546e837-ad55-4bc1-b8a3-f6107e2c14e0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_56407435-55e9-4431-8d53-719baf4fd01f"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-68022cd7-7fd9-4f52-ad82-c41ac34aab84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68022cd7-7fd9-4f52-ad82-c41ac34aab84
Content-Type: application/json

--- request body ---
{"handle":"qa-0d54d8b0881d","password":"****"}

--- response: 200 in 89 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-68022cd7-7fd9-4f52-ad82-c41ac34aab84
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_56407435-55e9-4431-8d53-719baf4fd01f"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-962f5627-6f5d-4a1f-bde0-29c4342735cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-962f5627-6f5d-4a1f-bde0-29c4342735cb
Content-Type: application/json

--- request body ---
{"handle":"qa-0d54d8b0881d","password":"****"}

--- response: 200 in 82 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-962f5627-6f5d-4a1f-bde0-29c4342735cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_56407435-55e9-4431-8d53-719baf4fd01f"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-bc2be918-e21b-49c9-9421-e40f80699c19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc2be918-e21b-49c9-9421-e40f80699c19
Content-Type: application/json

--- request body ---
{"handle":"qa-0d54d8b0881d","password":"****"}

--- response: 200 in 85 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc2be918-e21b-49c9-9421-e40f80699c19
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_56407435-55e9-4431-8d53-719baf4fd01f"}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-9794bef9-009f-43d4-91cf-bad35301a73f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9794bef9-009f-43d4-91cf-bad35301a73f
Content-Type: application/json

--- request body ---
{"handle":"qa-0d54d8b0881d","password":"****"}

--- response: 200 in 74 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-9794bef9-009f-43d4-91cf-bad35301a73f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_56407435-55e9-4431-8d53-719baf4fd01f"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-58d02687-58c6-4500-9391-416e07dba674

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58d02687-58c6-4500-9391-416e07dba674
Content-Type: application/json

--- request body ---
{"handle":"qa-0d54d8b0881d","password":"****"}

--- response: 200 in 98 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-58d02687-58c6-4500-9391-416e07dba674
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_56407435-55e9-4431-8d53-719baf4fd01f"}
```

## 11. POST /v1/credits/purchases

```text
#11 POST http://localhost:7070/v1/credits/purchases
correlation: qa-aa8b518a-256d-4642-90c5-7f9178cb03f9

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a1aceb289c584298a7d846e126860112
X-Correlation-Id: qa-aa8b518a-256d-4642-90c5-7f9178cb03f9
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 63 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa8b518a-256d-4642-90c5-7f9178cb03f9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: eu
Location: /v1/credits/purchases/pur_b594ed77-6dd8-4687-af81-86ed46f51401
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_b594ed77-6dd8-4687-af81-86ed46f51401","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-29T09:44:21.095854727Z"}
```

## 12. POST /v1/credits/purchases

```text
#12 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1019b6bf-a106-4bef-9fde-db10e6126fe7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a1aceb289c584298a7d846e126860112
X-Correlation-Id: qa-1019b6bf-a106-4bef-9fde-db10e6126fe7
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 65 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-1019b6bf-a106-4bef-9fde-db10e6126fe7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: eu
Location: /v1/credits/purchases/pur_b594ed77-6dd8-4687-af81-86ed46f51401
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_b594ed77-6dd8-4687-af81-86ed46f51401","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-29T09:44:21.095854727Z"}
```

## 13. POST /v1/credits/purchases

```text
#13 POST http://localhost:7070/v1/credits/purchases
correlation: qa-0921be1e-fafa-4075-a762-6f3cce9b2205

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a1aceb289c584298a7d846e126860112
X-Correlation-Id: qa-0921be1e-fafa-4075-a762-6f3cce9b2205
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 62 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-0921be1e-fafa-4075-a762-6f3cce9b2205
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: eu
Location: /v1/credits/purchases/pur_b594ed77-6dd8-4687-af81-86ed46f51401
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_b594ed77-6dd8-4687-af81-86ed46f51401","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-29T09:44:21.095854727Z"}
```

## 8. POST /v1/credits/purchases

```text
#8 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e57b10e1-3cdc-4a19-b8cb-44126b7de86f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a1aceb289c584298a7d846e126860112
X-Correlation-Id: qa-e57b10e1-3cdc-4a19-b8cb-44126b7de86f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 74 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-e57b10e1-3cdc-4a19-b8cb-44126b7de86f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: eu
Location: /v1/credits/purchases/pur_b594ed77-6dd8-4687-af81-86ed46f51401
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_b594ed77-6dd8-4687-af81-86ed46f51401","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-29T09:44:21.095854727Z"}
```

## 10. POST /v1/credits/purchases

```text
#10 POST http://localhost:7070/v1/credits/purchases
correlation: qa-48cabd7f-b3ed-4de9-8b83-ef677f1ab88d

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a1aceb289c584298a7d846e126860112
X-Correlation-Id: qa-48cabd7f-b3ed-4de9-8b83-ef677f1ab88d
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 63 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-48cabd7f-b3ed-4de9-8b83-ef677f1ab88d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: eu
Location: /v1/credits/purchases/pur_b594ed77-6dd8-4687-af81-86ed46f51401
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_b594ed77-6dd8-4687-af81-86ed46f51401","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-29T09:44:21.095854727Z"}
```

## 9. POST /v1/credits/purchases

```text
#9 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9ac403b2-39cb-4ead-944b-78937292f5af

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a1aceb289c584298a7d846e126860112
X-Correlation-Id: qa-9ac403b2-39cb-4ead-944b-78937292f5af
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 75 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ac403b2-39cb-4ead-944b-78937292f5af
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: eu
Location: /v1/credits/purchases/pur_b594ed77-6dd8-4687-af81-86ed46f51401
Content-Length: 144

{"id":"pur_b594ed77-6dd8-4687-af81-86ed46f51401","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-29T09:44:21.095854727Z"}
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-0e97bad7-038c-45db-bf46-151bac600eef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e97bad7-038c-45db-bf46-151bac600eef
Content-Type: application/json

--- request body ---
{"handle":"qa-0d54d8b0881d","password":"****"}

--- response: 200 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e97bad7-038c-45db-bf46-151bac600eef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_56407435-55e9-4431-8d53-719baf4fd01f"}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-bd34399f-9bbd-4c78-93c1-d9e324df62ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd34399f-9bbd-4c78-93c1-d9e324df62ee
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd34399f-9bbd-4c78-93c1-d9e324df62ee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 90

{"balance":15,"currency":"credits","accountId":"acc_56407435-55e9-4431-8d53-719baf4fd01f"}
```

## 16. DELETE /v1/accounts/me

```text
#16 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b3a3f2da-6085-4f76-9798-5e03f7bfb8f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3a3f2da-6085-4f76-9798-5e03f7bfb8f0
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b3a3f2da-6085-4f76-9798-5e03f7bfb8f0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 10
X-Served-Region: eu
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-abbddada-a496-4cf4-a2e6-2d4da5d6f23f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abbddada-a496-4cf4-a2e6-2d4da5d6f23f
Content-Type: application/json

--- request body ---
{"handle":"qa-0d54d8b0881d","password":"****"}

--- response: 401 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-abbddada-a496-4cf4-a2e6-2d4da5d6f23f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-abbddada-a496-4cf4-a2e6-2d4da5d6f23f"}
```
