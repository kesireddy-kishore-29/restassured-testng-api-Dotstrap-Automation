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
| 1 | `POST /v1/accounts` | 201 | 480 | `qa-1fce79de-0efc-4a45-861d-8d35c6f28f8b` |
| 2 | `POST /v1/auth/token` | 200 | 99 | `qa-cdba9523-9cc0-41fb-ba58-3bf294c2b521` |
| 3 | `POST /v1/credits/purchases` | 400 | 61 | `qa-b60451a4-690a-405a-8567-7a3d91aa7359` |
| 4 | `GET /v1/credits/balance` | 200 | 21 | `qa-96846030-b810-4e37-a1d6-4e14d9b67b38` |
| 5 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-ad4408e5-e1b0-4ded-9af7-671cd57245d1` |
| 6 | `POST /v1/auth/token` | 401 | 12 | `qa-78a50c38-cddd-4880-98db-95a593a117ad` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1fce79de-0efc-4a45-861d-8d35c6f28f8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1fce79de-0efc-4a45-861d-8d35c6f28f8b
Content-Type: application/json

--- request body ---
{"handle":"qa-531025405581","displayName":"QA 531025405581","password":"****","region":"eu"}

--- response: 201 in 480 ms ---
Date: Tue, 29 Dec 2026 09:44:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-1fce79de-0efc-4a45-861d-8d35c6f28f8b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-531025405581
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b7544418-8fcf-4d37-9c9e-12370eb3edfc","handle":"qa-531025405581","displayName":"QA 531025405581","region":"eu","role":"user","createdAt":"2026-12-29T09:44:18.274288083Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-cdba9523-9cc0-41fb-ba58-3bf294c2b521

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cdba9523-9cc0-41fb-ba58-3bf294c2b521
Content-Type: application/json

--- request body ---
{"handle":"qa-531025405581","password":"****"}

--- response: 200 in 99 ms ---
Date: Tue, 29 Dec 2026 09:44:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-cdba9523-9cc0-41fb-ba58-3bf294c2b521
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b7544418-8fcf-4d37-9c9e-12370eb3edfc"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b60451a4-690a-405a-8567-7a3d91aa7359

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b60451a4-690a-405a-8567-7a3d91aa7359
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 400 in 61 ms ---
Date: Tue, 29 Dec 2026 09:44:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b60451a4-690a-405a-8567-7a3d91aa7359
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

{"type":"https://reference-service.example/problems/idempotency-key-required","title":"Idempotency-Key header required","status":400,"detail":"A purchase must carry an Idempotency-Key header of 8-64 characters [A-Za-z0-9_-].","instance":"/v1/credits/purchases","correlationId":"qa-b60451a4-690a-405a-8567-7a3d91aa7359"}
```

## 4. GET /v1/credits/balance

```text
#4 GET http://localhost:7070/v1/credits/balance
correlation: qa-96846030-b810-4e37-a1d6-4e14d9b67b38

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96846030-b810-4e37-a1d6-4e14d9b67b38
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-96846030-b810-4e37-a1d6-4e14d9b67b38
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

{"balance":5,"currency":"credits","accountId":"acc_b7544418-8fcf-4d37-9c9e-12370eb3edfc"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ad4408e5-e1b0-4ded-9af7-671cd57245d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad4408e5-e1b0-4ded-9af7-671cd57245d1
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ad4408e5-e1b0-4ded-9af7-671cd57245d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 9
X-Served-Region: eu
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-78a50c38-cddd-4880-98db-95a593a117ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78a50c38-cddd-4880-98db-95a593a117ad
Content-Type: application/json

--- request body ---
{"handle":"qa-531025405581","password":"****"}

--- response: 401 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-78a50c38-cddd-4880-98db-95a593a117ad
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-78a50c38-cddd-4880-98db-95a593a117ad"}
```
