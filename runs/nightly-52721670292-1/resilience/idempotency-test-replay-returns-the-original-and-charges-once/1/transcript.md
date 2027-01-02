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
| 1 | `POST /v1/accounts` | 201 | 12 | `qa-9cb47f82-8aab-4891-b814-b8c1696e3327` |
| 2 | `POST /v1/auth/token` | 200 | 13 | `qa-26180c85-df96-4e55-bc90-c2151eb5a4bd` |
| 3 | `POST /v1/credits/purchases` | 201 | 8 | `qa-c2fa4f37-69f2-4dcb-a297-6a28309563df` |
| 4 | `POST /v1/credits/purchases` | 200 | 12 | `qa-b7e4ef85-6ce6-4a9a-a408-3edd5d1731e9` |
| 5 | `GET /v1/credits/balance` | 200 | 9 | `qa-91c063c1-61a1-45a9-971d-6126c8ff00de` |
| 6 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-ff3b23bd-c47d-4e8a-b5cf-a894aeed93da` |
| 7 | `POST /v1/auth/token` | 401 | 7 | `qa-141aaa53-ddaa-4111-a363-04a644e6ab06` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9cb47f82-8aab-4891-b814-b8c1696e3327

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cb47f82-8aab-4891-b814-b8c1696e3327
Content-Type: application/json

--- request body ---
{"handle":"qa-4a41e38c9724","displayName":"QA 4a41e38c9724","password":"****","region":"eu"}

--- response: 201 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-9cb47f82-8aab-4891-b814-b8c1696e3327
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Location: /v1/accounts/qa-4a41e38c9724
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ae91aa02-0f2d-4ee3-8ac4-9a45523ed489","handle":"qa-4a41e38c9724","displayName":"QA 4a41e38c9724","region":"eu","role":"user","createdAt":"2026-12-30T09:31:21.644506084Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-26180c85-df96-4e55-bc90-c2151eb5a4bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26180c85-df96-4e55-bc90-c2151eb5a4bd
Content-Type: application/json

--- request body ---
{"handle":"qa-4a41e38c9724","password":"****"}

--- response: 200 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-26180c85-df96-4e55-bc90-c2151eb5a4bd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ae91aa02-0f2d-4ee3-8ac4-9a45523ed489"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c2fa4f37-69f2-4dcb-a297-6a28309563df

--- request headers ---
Accept: application/json
Idempotency-Key: qa-9e1d7c31faad49b6a9221bfc3ec92a86
X-Correlation-Id: qa-c2fa4f37-69f2-4dcb-a297-6a28309563df
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 8 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2fa4f37-69f2-4dcb-a297-6a28309563df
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
Location: /v1/credits/purchases/pur_673a40b6-4fe5-4678-977e-1d389e2c3a5f
Content-Length: 144

{"id":"pur_673a40b6-4fe5-4678-977e-1d389e2c3a5f","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-30T09:31:21.678483889Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b7e4ef85-6ce6-4a9a-a408-3edd5d1731e9

--- request headers ---
Accept: application/json
Idempotency-Key: qa-9e1d7c31faad49b6a9221bfc3ec92a86
X-Correlation-Id: qa-b7e4ef85-6ce6-4a9a-a408-3edd5d1731e9
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-b7e4ef85-6ce6-4a9a-a408-3edd5d1731e9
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
Location: /v1/credits/purchases/pur_673a40b6-4fe5-4678-977e-1d389e2c3a5f
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_673a40b6-4fe5-4678-977e-1d389e2c3a5f","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-30T09:31:21.678483889Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-91c063c1-61a1-45a9-971d-6126c8ff00de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91c063c1-61a1-45a9-971d-6126c8ff00de
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-91c063c1-61a1-45a9-971d-6126c8ff00de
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

{"balance":15,"currency":"credits","accountId":"acc_ae91aa02-0f2d-4ee3-8ac4-9a45523ed489"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ff3b23bd-c47d-4e8a-b5cf-a894aeed93da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff3b23bd-c47d-4e8a-b5cf-a894aeed93da
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ff3b23bd-c47d-4e8a-b5cf-a894aeed93da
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
correlation: qa-141aaa53-ddaa-4111-a363-04a644e6ab06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-141aaa53-ddaa-4111-a363-04a644e6ab06
Content-Type: application/json

--- request body ---
{"handle":"qa-4a41e38c9724","password":"****"}

--- response: 401 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-141aaa53-ddaa-4111-a363-04a644e6ab06
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-141aaa53-ddaa-4111-a363-04a644e6ab06"}
```
