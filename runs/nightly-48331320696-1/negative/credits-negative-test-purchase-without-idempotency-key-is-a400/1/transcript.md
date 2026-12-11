# Transcript: A purchase without an Idempotency-Key is refused with 400

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.CreditsNegativeTest#purchaseWithoutIdempotencyKeyIsA400` |
| Features | FEAT-IDEMP-03, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-1e86a694-ba40-4e0a-bffc-a57ce46b40c2` |
| 2 | `POST /v1/auth/token` | 200 | 17 | `qa-afda9d3e-f9eb-4452-a9dd-1a199c97208a` |
| 3 | `POST /v1/credits/purchases` | 400 | 36 | `qa-06b55c0f-673f-4f5d-b973-3769ced5f57c` |
| 4 | `GET /v1/credits/balance` | 200 | 16 | `qa-a6d6e4d1-bddf-456a-a299-a5f5f295350c` |
| 5 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-b87404ed-6a22-4bb9-8838-8b3058f5fc0c` |
| 6 | `POST /v1/auth/token` | 401 | 10 | `qa-db99cc89-c5a7-4387-8351-9181d02a5533` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1e86a694-ba40-4e0a-bffc-a57ce46b40c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e86a694-ba40-4e0a-bffc-a57ce46b40c2
Content-Type: application/json

--- request body ---
{"handle":"qa-ceae75c75171","displayName":"QA ceae75c75171","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e86a694-ba40-4e0a-bffc-a57ce46b40c2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Location: /v1/accounts/qa-ceae75c75171
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6574ef4d-24f7-40ca-81a4-8c346c2e0be5","handle":"qa-ceae75c75171","displayName":"QA ceae75c75171","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.735304730Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-afda9d3e-f9eb-4452-a9dd-1a199c97208a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afda9d3e-f9eb-4452-a9dd-1a199c97208a
Content-Type: application/json

--- request body ---
{"handle":"qa-ceae75c75171","password":"****"}

--- response: 200 in 17 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-afda9d3e-f9eb-4452-a9dd-1a199c97208a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6574ef4d-24f7-40ca-81a4-8c346c2e0be5"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-06b55c0f-673f-4f5d-b973-3769ced5f57c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06b55c0f-673f-4f5d-b973-3769ced5f57c
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 400 in 36 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-06b55c0f-673f-4f5d-b973-3769ced5f57c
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
Content-Length: 319

{"type":"https://reference-service.example/problems/idempotency-key-required","title":"Idempotency-Key header required","status":400,"detail":"A purchase must carry an Idempotency-Key header of 8-64 characters [A-Za-z0-9_-].","instance":"/v1/credits/purchases","correlationId":"qa-06b55c0f-673f-4f5d-b973-3769ced5f57c"}
```

## 4. GET /v1/credits/balance

```text
#4 GET http://localhost:7070/v1/credits/balance
correlation: qa-a6d6e4d1-bddf-456a-a299-a5f5f295350c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6d6e4d1-bddf-456a-a299-a5f5f295350c
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6d6e4d1-bddf-456a-a299-a5f5f295350c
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
Content-Length: 89

{"balance":5,"currency":"credits","accountId":"acc_6574ef4d-24f7-40ca-81a4-8c346c2e0be5"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b87404ed-6a22-4bb9-8838-8b3058f5fc0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b87404ed-6a22-4bb9-8838-8b3058f5fc0c
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b87404ed-6a22-4bb9-8838-8b3058f5fc0c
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
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-db99cc89-c5a7-4387-8351-9181d02a5533

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db99cc89-c5a7-4387-8351-9181d02a5533
Content-Type: application/json

--- request body ---
{"handle":"qa-ceae75c75171","password":"****"}

--- response: 401 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-db99cc89-c5a7-4387-8351-9181d02a5533
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-db99cc89-c5a7-4387-8351-9181d02a5533"}
```
