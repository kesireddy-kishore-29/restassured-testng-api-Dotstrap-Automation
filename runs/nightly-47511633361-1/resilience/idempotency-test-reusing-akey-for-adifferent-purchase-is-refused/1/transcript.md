# Transcript: Same key + different body is a 409 and charges nothing

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.IdempotencyTest#reusingAKeyForADifferentPurchaseIsRefused` |
| Features | FEAT-IDEMP-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 7 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 346 | `qa-e0ea5964-5dc7-4675-947f-27248f394435` |
| 2 | `POST /v1/auth/token` | 200 | 47 | `qa-d48e1fac-d8a5-43e3-a4da-2d4f48434cc4` |
| 3 | `POST /v1/credits/purchases` | 201 | 41 | `qa-06cb7d26-1bd6-40b2-a588-d9e1e06f3d69` |
| 4 | `POST /v1/credits/purchases` | 409 | 33 | `qa-10bc1fe5-45f8-4cff-80c6-89c328d28490` |
| 5 | `GET /v1/credits/balance` | 200 | 8 | `qa-0e3fab93-3957-40c5-a890-dd7856820564` |
| 6 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-f6c4c194-0784-4a3e-8cc8-9ea13db3cf25` |
| 7 | `POST /v1/auth/token` | 401 | 7 | `qa-eec10976-88f3-4043-b8f1-0301bf595eab` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e0ea5964-5dc7-4675-947f-27248f394435

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0ea5964-5dc7-4675-947f-27248f394435
Content-Type: application/json

--- request body ---
{"handle":"qa-2ebe90d78bd9","displayName":"QA 2ebe90d78bd9","password":"****","region":"eu"}

--- response: 201 in 346 ms ---
Date: Sat, 05 Dec 2026 10:53:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0ea5964-5dc7-4675-947f-27248f394435
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-2ebe90d78bd9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_549e20ee-447a-4228-ad6b-d04913f4d3ba","handle":"qa-2ebe90d78bd9","displayName":"QA 2ebe90d78bd9","region":"eu","role":"user","createdAt":"2026-12-05T10:53:41.755754487Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-d48e1fac-d8a5-43e3-a4da-2d4f48434cc4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d48e1fac-d8a5-43e3-a4da-2d4f48434cc4
Content-Type: application/json

--- request body ---
{"handle":"qa-2ebe90d78bd9","password":"****"}

--- response: 200 in 47 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-d48e1fac-d8a5-43e3-a4da-2d4f48434cc4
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_549e20ee-447a-4228-ad6b-d04913f4d3ba"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-06cb7d26-1bd6-40b2-a588-d9e1e06f3d69

--- request headers ---
Accept: application/json
Idempotency-Key: qa-7dd6a1b987344b2aa3d2684be0a3c464
X-Correlation-Id: qa-06cb7d26-1bd6-40b2-a588-d9e1e06f3d69
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 41 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-06cb7d26-1bd6-40b2-a588-d9e1e06f3d69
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
Location: /v1/credits/purchases/pur_763fc37e-86ca-47f2-be93-043629906b7f
Content-Length: 144

{"id":"pur_763fc37e-86ca-47f2-be93-043629906b7f","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-05T10:53:42.192072672Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-10bc1fe5-45f8-4cff-80c6-89c328d28490

--- request headers ---
Accept: application/json
Idempotency-Key: qa-7dd6a1b987344b2aa3d2684be0a3c464
X-Correlation-Id: qa-10bc1fe5-45f8-4cff-80c6-89c328d28490
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 409 in 33 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-10bc1fe5-45f8-4cff-80c6-89c328d28490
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
Content-Length: 334

{"type":"https://reference-service.example/problems/idempotency-key-reused","title":"Idempotency-Key reused with a different request","status":409,"detail":"This key already completed a different purchase. Use a new key for a new purchase.","instance":"/v1/credits/purchases","correlationId":"qa-10bc1fe5-45f8-4cff-80c6-89c328d28490"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-0e3fab93-3957-40c5-a890-dd7856820564

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e3fab93-3957-40c5-a890-dd7856820564
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e3fab93-3957-40c5-a890-dd7856820564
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

{"balance":15,"currency":"credits","accountId":"acc_549e20ee-447a-4228-ad6b-d04913f4d3ba"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f6c4c194-0784-4a3e-8cc8-9ea13db3cf25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6c4c194-0784-4a3e-8cc8-9ea13db3cf25
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f6c4c194-0784-4a3e-8cc8-9ea13db3cf25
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
correlation: qa-eec10976-88f3-4043-b8f1-0301bf595eab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eec10976-88f3-4043-b8f1-0301bf595eab
Content-Type: application/json

--- request body ---
{"handle":"qa-2ebe90d78bd9","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eec10976-88f3-4043-b8f1-0301bf595eab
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-eec10976-88f3-4043-b8f1-0301bf595eab"}
```
