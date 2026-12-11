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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-4928afb5-5906-4e2c-bb48-a93996b05b1f` |
| 2 | `POST /v1/auth/token` | 200 | 17 | `qa-6c353531-cfcc-494c-a602-7caaebff4d6d` |
| 3 | `POST /v1/credits/purchases` | 400 | 18 | `qa-be4c8f57-387d-4757-96c2-ca13f9df2b5f` |
| 4 | `GET /v1/credits/balance` | 200 | 15 | `qa-a1f16852-475b-4ab0-8598-504c2d15ef62` |
| 5 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-fe821999-8681-4ce1-89be-a3fe9396eb17` |
| 6 | `POST /v1/auth/token` | 401 | 6 | `qa-fbd645fe-e374-4380-a29b-7d964d01a7c1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4928afb5-5906-4e2c-bb48-a93996b05b1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4928afb5-5906-4e2c-bb48-a93996b05b1f
Content-Type: application/json

--- request body ---
{"handle":"qa-d4c5cf4bf9f3","displayName":"QA d4c5cf4bf9f3","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-4928afb5-5906-4e2c-bb48-a93996b05b1f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Location: /v1/accounts/qa-d4c5cf4bf9f3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ab96bd86-9dc2-45c3-9524-6dc709d857a2","handle":"qa-d4c5cf4bf9f3","displayName":"QA d4c5cf4bf9f3","region":"eu","role":"user","createdAt":"2026-12-05T10:53:53.579188405Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6c353531-cfcc-494c-a602-7caaebff4d6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c353531-cfcc-494c-a602-7caaebff4d6d
Content-Type: application/json

--- request body ---
{"handle":"qa-d4c5cf4bf9f3","password":"****"}

--- response: 200 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c353531-cfcc-494c-a602-7caaebff4d6d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ab96bd86-9dc2-45c3-9524-6dc709d857a2"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-be4c8f57-387d-4757-96c2-ca13f9df2b5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be4c8f57-387d-4757-96c2-ca13f9df2b5f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 400 in 18 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-be4c8f57-387d-4757-96c2-ca13f9df2b5f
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

{"type":"https://reference-service.example/problems/idempotency-key-required","title":"Idempotency-Key header required","status":400,"detail":"A purchase must carry an Idempotency-Key header of 8-64 characters [A-Za-z0-9_-].","instance":"/v1/credits/purchases","correlationId":"qa-be4c8f57-387d-4757-96c2-ca13f9df2b5f"}
```

## 4. GET /v1/credits/balance

```text
#4 GET http://localhost:7070/v1/credits/balance
correlation: qa-a1f16852-475b-4ab0-8598-504c2d15ef62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1f16852-475b-4ab0-8598-504c2d15ef62
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1f16852-475b-4ab0-8598-504c2d15ef62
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

{"balance":5,"currency":"credits","accountId":"acc_ab96bd86-9dc2-45c3-9524-6dc709d857a2"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fe821999-8681-4ce1-89be-a3fe9396eb17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe821999-8681-4ce1-89be-a3fe9396eb17
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fe821999-8681-4ce1-89be-a3fe9396eb17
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
correlation: qa-fbd645fe-e374-4380-a29b-7d964d01a7c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbd645fe-e374-4380-a29b-7d964d01a7c1
Content-Type: application/json

--- request body ---
{"handle":"qa-d4c5cf4bf9f3","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fbd645fe-e374-4380-a29b-7d964d01a7c1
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fbd645fe-e374-4380-a29b-7d964d01a7c1"}
```
