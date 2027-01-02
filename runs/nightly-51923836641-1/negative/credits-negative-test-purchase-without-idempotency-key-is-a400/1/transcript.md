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
| 1 | `POST /v1/accounts` | 201 | 359 | `qa-7e522683-62ba-4c24-8055-4eaf8261cf48` |
| 2 | `POST /v1/auth/token` | 200 | 42 | `qa-b0032724-b76a-456b-9854-bbfbe60574d7` |
| 3 | `POST /v1/credits/purchases` | 400 | 62 | `qa-ef7fcd39-8282-4e00-8b78-3fb72eda1f2e` |
| 4 | `GET /v1/credits/balance` | 200 | 23 | `qa-05533071-0a02-4bd4-9b65-c6ae903fbd5c` |
| 5 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-8e2a5925-1040-473c-9cbd-8b0d324469d2` |
| 6 | `POST /v1/auth/token` | 401 | 22 | `qa-0ce86afe-9173-4295-9d57-5beec57bedc6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7e522683-62ba-4c24-8055-4eaf8261cf48

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e522683-62ba-4c24-8055-4eaf8261cf48
Content-Type: application/json

--- request body ---
{"handle":"qa-892f5b9a40e2","displayName":"QA 892f5b9a40e2","password":"****","region":"eu"}

--- response: 201 in 359 ms ---
Date: Sat, 26 Dec 2026 08:47:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e522683-62ba-4c24-8055-4eaf8261cf48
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
Location: /v1/accounts/qa-892f5b9a40e2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_98941646-8583-4732-bfb1-ba83ef2ccfc2","handle":"qa-892f5b9a40e2","displayName":"QA 892f5b9a40e2","region":"eu","role":"user","createdAt":"2026-12-26T08:47:58.587623905Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-b0032724-b76a-456b-9854-bbfbe60574d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0032724-b76a-456b-9854-bbfbe60574d7
Content-Type: application/json

--- request body ---
{"handle":"qa-892f5b9a40e2","password":"****"}

--- response: 200 in 42 ms ---
Date: Sat, 26 Dec 2026 08:47:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-b0032724-b76a-456b-9854-bbfbe60574d7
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_98941646-8583-4732-bfb1-ba83ef2ccfc2"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ef7fcd39-8282-4e00-8b78-3fb72eda1f2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef7fcd39-8282-4e00-8b78-3fb72eda1f2e
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 400 in 62 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ef7fcd39-8282-4e00-8b78-3fb72eda1f2e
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

{"type":"https://reference-service.example/problems/idempotency-key-required","title":"Idempotency-Key header required","status":400,"detail":"A purchase must carry an Idempotency-Key header of 8-64 characters [A-Za-z0-9_-].","instance":"/v1/credits/purchases","correlationId":"qa-ef7fcd39-8282-4e00-8b78-3fb72eda1f2e"}
```

## 4. GET /v1/credits/balance

```text
#4 GET http://localhost:7070/v1/credits/balance
correlation: qa-05533071-0a02-4bd4-9b65-c6ae903fbd5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05533071-0a02-4bd4-9b65-c6ae903fbd5c
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-05533071-0a02-4bd4-9b65-c6ae903fbd5c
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

{"balance":5,"currency":"credits","accountId":"acc_98941646-8583-4732-bfb1-ba83ef2ccfc2"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8e2a5925-1040-473c-9cbd-8b0d324469d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e2a5925-1040-473c-9cbd-8b0d324469d2
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8e2a5925-1040-473c-9cbd-8b0d324469d2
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
correlation: qa-0ce86afe-9173-4295-9d57-5beec57bedc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ce86afe-9173-4295-9d57-5beec57bedc6
Content-Type: application/json

--- request body ---
{"handle":"qa-892f5b9a40e2","password":"****"}

--- response: 401 in 22 ms ---
Date: Sat, 26 Dec 2026 08:47:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0ce86afe-9173-4295-9d57-5beec57bedc6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0ce86afe-9173-4295-9d57-5beec57bedc6"}
```
