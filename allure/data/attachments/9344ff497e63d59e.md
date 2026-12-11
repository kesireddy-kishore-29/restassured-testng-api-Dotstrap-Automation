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
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-d5fff4f8-30a0-481a-8a62-7c12766be5da` |
| 2 | `POST /v1/auth/token` | 200 | 19 | `qa-db8a12c2-f6d9-46bb-9d52-a0314b589255` |
| 3 | `POST /v1/credits/purchases` | 400 | 24 | `qa-88b8b372-619d-4ad3-b559-6b3c36632ec4` |
| 4 | `GET /v1/credits/balance` | 200 | 21 | `qa-67a82f30-0cd9-4bae-a46f-a75731e6f4be` |
| 5 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-52dc4130-a6ea-45fc-86d1-156eba2f114b` |
| 6 | `POST /v1/auth/token` | 401 | 6 | `qa-3c587b01-dda3-4030-9aac-5fda884a1a54` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d5fff4f8-30a0-481a-8a62-7c12766be5da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5fff4f8-30a0-481a-8a62-7c12766be5da
Content-Type: application/json

--- request body ---
{"handle":"qa-350282963aa8","displayName":"QA 350282963aa8","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5fff4f8-30a0-481a-8a62-7c12766be5da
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
Location: /v1/accounts/qa-350282963aa8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_893b7f81-d04a-4262-8aff-f2608997f38d","handle":"qa-350282963aa8","displayName":"QA 350282963aa8","region":"eu","role":"user","createdAt":"2026-12-11T18:22:08.266112069Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-db8a12c2-f6d9-46bb-9d52-a0314b589255

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db8a12c2-f6d9-46bb-9d52-a0314b589255
Content-Type: application/json

--- request body ---
{"handle":"qa-350282963aa8","password":"****"}

--- response: 200 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-db8a12c2-f6d9-46bb-9d52-a0314b589255
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_893b7f81-d04a-4262-8aff-f2608997f38d"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-88b8b372-619d-4ad3-b559-6b3c36632ec4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88b8b372-619d-4ad3-b559-6b3c36632ec4
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 400 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-88b8b372-619d-4ad3-b559-6b3c36632ec4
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

{"type":"https://reference-service.example/problems/idempotency-key-required","title":"Idempotency-Key header required","status":400,"detail":"A purchase must carry an Idempotency-Key header of 8-64 characters [A-Za-z0-9_-].","instance":"/v1/credits/purchases","correlationId":"qa-88b8b372-619d-4ad3-b559-6b3c36632ec4"}
```

## 4. GET /v1/credits/balance

```text
#4 GET http://localhost:7070/v1/credits/balance
correlation: qa-67a82f30-0cd9-4bae-a46f-a75731e6f4be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67a82f30-0cd9-4bae-a46f-a75731e6f4be
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-67a82f30-0cd9-4bae-a46f-a75731e6f4be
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

{"balance":5,"currency":"credits","accountId":"acc_893b7f81-d04a-4262-8aff-f2608997f38d"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-52dc4130-a6ea-45fc-86d1-156eba2f114b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52dc4130-a6ea-45fc-86d1-156eba2f114b
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-52dc4130-a6ea-45fc-86d1-156eba2f114b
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
correlation: qa-3c587b01-dda3-4030-9aac-5fda884a1a54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c587b01-dda3-4030-9aac-5fda884a1a54
Content-Type: application/json

--- request body ---
{"handle":"qa-350282963aa8","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3c587b01-dda3-4030-9aac-5fda884a1a54
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3c587b01-dda3-4030-9aac-5fda884a1a54"}
```
