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
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-055fb97b-754a-43c9-8912-4cc6d9b3a58e` |
| 2 | `POST /v1/auth/token` | 200 | 10 | `qa-d5dc2c77-d8c2-4012-861c-2e6b4be306c6` |
| 3 | `POST /v1/credits/purchases` | 400 | 11 | `qa-ceb88e68-8d24-479f-b8d4-22fe2ec063b2` |
| 4 | `GET /v1/credits/balance` | 200 | 5 | `qa-e6fe92e5-2261-496c-aa07-9dd2108512ea` |
| 5 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-e49e4d3f-e888-4825-95ef-9cf4d22b32d2` |
| 6 | `POST /v1/auth/token` | 401 | 11 | `qa-1001f825-9804-4bbc-b4dd-7050d61672e9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-055fb97b-754a-43c9-8912-4cc6d9b3a58e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-055fb97b-754a-43c9-8912-4cc6d9b3a58e
Content-Type: application/json

--- request body ---
{"handle":"qa-db3870fb0179","displayName":"QA db3870fb0179","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-055fb97b-754a-43c9-8912-4cc6d9b3a58e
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
Location: /v1/accounts/qa-db3870fb0179
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5387ae90-ccc2-4075-a1a3-f1200275146e","handle":"qa-db3870fb0179","displayName":"QA db3870fb0179","region":"eu","role":"user","createdAt":"2026-12-14T17:40:20.758453021Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-d5dc2c77-d8c2-4012-861c-2e6b4be306c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5dc2c77-d8c2-4012-861c-2e6b4be306c6
Content-Type: application/json

--- request body ---
{"handle":"qa-db3870fb0179","password":"****"}

--- response: 200 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5dc2c77-d8c2-4012-861c-2e6b4be306c6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5387ae90-ccc2-4075-a1a3-f1200275146e"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ceb88e68-8d24-479f-b8d4-22fe2ec063b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ceb88e68-8d24-479f-b8d4-22fe2ec063b2
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 400 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ceb88e68-8d24-479f-b8d4-22fe2ec063b2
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

{"type":"https://reference-service.example/problems/idempotency-key-required","title":"Idempotency-Key header required","status":400,"detail":"A purchase must carry an Idempotency-Key header of 8-64 characters [A-Za-z0-9_-].","instance":"/v1/credits/purchases","correlationId":"qa-ceb88e68-8d24-479f-b8d4-22fe2ec063b2"}
```

## 4. GET /v1/credits/balance

```text
#4 GET http://localhost:7070/v1/credits/balance
correlation: qa-e6fe92e5-2261-496c-aa07-9dd2108512ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6fe92e5-2261-496c-aa07-9dd2108512ea
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6fe92e5-2261-496c-aa07-9dd2108512ea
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

{"balance":5,"currency":"credits","accountId":"acc_5387ae90-ccc2-4075-a1a3-f1200275146e"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e49e4d3f-e888-4825-95ef-9cf4d22b32d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e49e4d3f-e888-4825-95ef-9cf4d22b32d2
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e49e4d3f-e888-4825-95ef-9cf4d22b32d2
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
correlation: qa-1001f825-9804-4bbc-b4dd-7050d61672e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1001f825-9804-4bbc-b4dd-7050d61672e9
Content-Type: application/json

--- request body ---
{"handle":"qa-db3870fb0179","password":"****"}

--- response: 401 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1001f825-9804-4bbc-b4dd-7050d61672e9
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1001f825-9804-4bbc-b4dd-7050d61672e9"}
```
