# Transcript: Same key + same body replays the original purchase

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.IdempotencyTest#replayReturnsTheOriginalAndChargesOnce` |
| Features | FEAT-IDEMP-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 7 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 489 | `qa-fdb56754-6af8-4361-90d3-6b6341c53817` |
| 2 | `POST /v1/auth/token` | 200 | 62 | `qa-caed5fe2-5d42-4bd1-bdf7-bb0a44ec09b9` |
| 3 | `POST /v1/credits/purchases` | 201 | 42 | `qa-9e60a95a-daa1-4112-b83b-22c9c9bf1187` |
| 4 | `POST /v1/credits/purchases` | 200 | 28 | `qa-ac2d818e-8e2b-494e-93e2-a07d1bc611ce` |
| 5 | `GET /v1/credits/balance` | 200 | 41 | `qa-ca9ae2b8-920e-4d32-9999-ba7b3e59e453` |
| 6 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-94371a26-a401-4a4f-8aa4-34d8d2dc6b74` |
| 7 | `POST /v1/auth/token` | 401 | 16 | `qa-53c76578-2092-463e-8b51-df74a313e3aa` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fdb56754-6af8-4361-90d3-6b6341c53817

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdb56754-6af8-4361-90d3-6b6341c53817
Content-Type: application/json

--- request body ---
{"handle":"qa-303fb360473b","displayName":"QA 303fb360473b","password":"****","region":"eu"}

--- response: 201 in 489 ms ---
Date: Thu, 31 Dec 2026 09:35:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-fdb56754-6af8-4361-90d3-6b6341c53817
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
Location: /v1/accounts/qa-303fb360473b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f63e4f0e-5858-4317-bc86-e1b935e3388c","handle":"qa-303fb360473b","displayName":"QA 303fb360473b","region":"eu","role":"user","createdAt":"2026-12-31T09:35:27.683213570Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-caed5fe2-5d42-4bd1-bdf7-bb0a44ec09b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-caed5fe2-5d42-4bd1-bdf7-bb0a44ec09b9
Content-Type: application/json

--- request body ---
{"handle":"qa-303fb360473b","password":"****"}

--- response: 200 in 62 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-caed5fe2-5d42-4bd1-bdf7-bb0a44ec09b9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f63e4f0e-5858-4317-bc86-e1b935e3388c"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9e60a95a-daa1-4112-b83b-22c9c9bf1187

--- request headers ---
Accept: application/json
Idempotency-Key: qa-9faa89dc47834f6cb086f0efcdebdd15
X-Correlation-Id: qa-9e60a95a-daa1-4112-b83b-22c9c9bf1187
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 42 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e60a95a-daa1-4112-b83b-22c9c9bf1187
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
Location: /v1/credits/purchases/pur_7362dda7-0fb0-461f-9b3e-9bbabbea85ef
Content-Length: 144

{"id":"pur_7362dda7-0fb0-461f-9b3e-9bbabbea85ef","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-31T09:35:28.350781231Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ac2d818e-8e2b-494e-93e2-a07d1bc611ce

--- request headers ---
Accept: application/json
Idempotency-Key: qa-9faa89dc47834f6cb086f0efcdebdd15
X-Correlation-Id: qa-ac2d818e-8e2b-494e-93e2-a07d1bc611ce
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 28 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-ac2d818e-8e2b-494e-93e2-a07d1bc611ce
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
Location: /v1/credits/purchases/pur_7362dda7-0fb0-461f-9b3e-9bbabbea85ef
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_7362dda7-0fb0-461f-9b3e-9bbabbea85ef","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-31T09:35:28.350781231Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-ca9ae2b8-920e-4d32-9999-ba7b3e59e453

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca9ae2b8-920e-4d32-9999-ba7b3e59e453
Content-Type: application/json

--- response: 200 in 41 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca9ae2b8-920e-4d32-9999-ba7b3e59e453
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 90

{"balance":15,"currency":"credits","accountId":"acc_f63e4f0e-5858-4317-bc86-e1b935e3388c"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-94371a26-a401-4a4f-8aa4-34d8d2dc6b74

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94371a26-a401-4a4f-8aa4-34d8d2dc6b74
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-94371a26-a401-4a4f-8aa4-34d8d2dc6b74
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: eu
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-53c76578-2092-463e-8b51-df74a313e3aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53c76578-2092-463e-8b51-df74a313e3aa
Content-Type: application/json

--- request body ---
{"handle":"qa-303fb360473b","password":"****"}

--- response: 401 in 16 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-53c76578-2092-463e-8b51-df74a313e3aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-53c76578-2092-463e-8b51-df74a313e3aa"}
```
