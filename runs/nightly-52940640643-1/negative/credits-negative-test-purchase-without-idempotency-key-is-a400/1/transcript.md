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
| 1 | `POST /v1/accounts` | 201 | 392 | `qa-9f33ca66-c140-4135-8942-8127506b20b6` |
| 2 | `POST /v1/auth/token` | 200 | 46 | `qa-69bd1bb1-0189-4367-bbfb-7acff8f0819e` |
| 3 | `POST /v1/credits/purchases` | 400 | 23 | `qa-237598a4-9472-4058-9991-8906d6084a31` |
| 4 | `GET /v1/credits/balance` | 200 | 12 | `qa-ea9a135e-cb8b-4ce0-861c-793a3c47e50b` |
| 5 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-9ec04d0c-85c1-4fdc-bb0b-9c850f30f0e3` |
| 6 | `POST /v1/auth/token` | 401 | 10 | `qa-13f9f0d0-1145-4f6c-b7f9-3f16c5cdb279` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9f33ca66-c140-4135-8942-8127506b20b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f33ca66-c140-4135-8942-8127506b20b6
Content-Type: application/json

--- request body ---
{"handle":"qa-029acd3f5441","displayName":"QA 029acd3f5441","password":"****","region":"eu"}

--- response: 201 in 392 ms ---
Date: Thu, 31 Dec 2026 09:35:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f33ca66-c140-4135-8942-8127506b20b6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-029acd3f5441
X-Served-Region: eu
Content-Length: 181

{"id":"acc_753f4b84-b634-429a-83f1-5d61aaee6a9f","handle":"qa-029acd3f5441","displayName":"QA 029acd3f5441","region":"eu","role":"user","createdAt":"2026-12-31T09:35:34.537025898Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-69bd1bb1-0189-4367-bbfb-7acff8f0819e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69bd1bb1-0189-4367-bbfb-7acff8f0819e
Content-Type: application/json

--- request body ---
{"handle":"qa-029acd3f5441","password":"****"}

--- response: 200 in 46 ms ---
Date: Thu, 31 Dec 2026 09:35:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-69bd1bb1-0189-4367-bbfb-7acff8f0819e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_753f4b84-b634-429a-83f1-5d61aaee6a9f"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-237598a4-9472-4058-9991-8906d6084a31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-237598a4-9472-4058-9991-8906d6084a31
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 400 in 23 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-237598a4-9472-4058-9991-8906d6084a31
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

{"type":"https://reference-service.example/problems/idempotency-key-required","title":"Idempotency-Key header required","status":400,"detail":"A purchase must carry an Idempotency-Key header of 8-64 characters [A-Za-z0-9_-].","instance":"/v1/credits/purchases","correlationId":"qa-237598a4-9472-4058-9991-8906d6084a31"}
```

## 4. GET /v1/credits/balance

```text
#4 GET http://localhost:7070/v1/credits/balance
correlation: qa-ea9a135e-cb8b-4ce0-861c-793a3c47e50b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea9a135e-cb8b-4ce0-861c-793a3c47e50b
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea9a135e-cb8b-4ce0-861c-793a3c47e50b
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

{"balance":5,"currency":"credits","accountId":"acc_753f4b84-b634-429a-83f1-5d61aaee6a9f"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9ec04d0c-85c1-4fdc-bb0b-9c850f30f0e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ec04d0c-85c1-4fdc-bb0b-9c850f30f0e3
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9ec04d0c-85c1-4fdc-bb0b-9c850f30f0e3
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
correlation: qa-13f9f0d0-1145-4f6c-b7f9-3f16c5cdb279

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13f9f0d0-1145-4f6c-b7f9-3f16c5cdb279
Content-Type: application/json

--- request body ---
{"handle":"qa-029acd3f5441","password":"****"}

--- response: 401 in 10 ms ---
Date: Thu, 31 Dec 2026 09:35:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-13f9f0d0-1145-4f6c-b7f9-3f16c5cdb279
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-13f9f0d0-1145-4f6c-b7f9-3f16c5cdb279"}
```
