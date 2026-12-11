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
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-8a3573a8-a024-411d-a993-6dfe8f44e9a6` |
| 2 | `POST /v1/auth/token` | 200 | 19 | `qa-e6fc387d-2c21-424d-ac40-dca4aa96fc7d` |
| 3 | `POST /v1/credits/purchases` | 400 | 25 | `qa-29c496f1-a045-43ed-a4c8-b378ffb8ecdb` |
| 4 | `GET /v1/credits/balance` | 200 | 26 | `qa-146a4317-5849-4ff7-a099-d276b1ca2cb6` |
| 5 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-c95e798f-378e-4c93-a7e8-f3a28b83fa18` |
| 6 | `POST /v1/auth/token` | 401 | 11 | `qa-5677dcbd-6e81-4067-82ad-9c69d1731135` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8a3573a8-a024-411d-a993-6dfe8f44e9a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a3573a8-a024-411d-a993-6dfe8f44e9a6
Content-Type: application/json

--- request body ---
{"handle":"qa-344078daaef1","displayName":"QA 344078daaef1","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a3573a8-a024-411d-a993-6dfe8f44e9a6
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
Location: /v1/accounts/qa-344078daaef1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dd2adb5d-f9d0-4821-ab14-4ccda4c0d5b0","handle":"qa-344078daaef1","displayName":"QA 344078daaef1","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.899122364Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e6fc387d-2c21-424d-ac40-dca4aa96fc7d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6fc387d-2c21-424d-ac40-dca4aa96fc7d
Content-Type: application/json

--- request body ---
{"handle":"qa-344078daaef1","password":"****"}

--- response: 200 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6fc387d-2c21-424d-ac40-dca4aa96fc7d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dd2adb5d-f9d0-4821-ab14-4ccda4c0d5b0"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-29c496f1-a045-43ed-a4c8-b378ffb8ecdb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29c496f1-a045-43ed-a4c8-b378ffb8ecdb
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 400 in 25 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-29c496f1-a045-43ed-a4c8-b378ffb8ecdb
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

{"type":"https://reference-service.example/problems/idempotency-key-required","title":"Idempotency-Key header required","status":400,"detail":"A purchase must carry an Idempotency-Key header of 8-64 characters [A-Za-z0-9_-].","instance":"/v1/credits/purchases","correlationId":"qa-29c496f1-a045-43ed-a4c8-b378ffb8ecdb"}
```

## 4. GET /v1/credits/balance

```text
#4 GET http://localhost:7070/v1/credits/balance
correlation: qa-146a4317-5849-4ff7-a099-d276b1ca2cb6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-146a4317-5849-4ff7-a099-d276b1ca2cb6
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-146a4317-5849-4ff7-a099-d276b1ca2cb6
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

{"balance":5,"currency":"credits","accountId":"acc_dd2adb5d-f9d0-4821-ab14-4ccda4c0d5b0"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c95e798f-378e-4c93-a7e8-f3a28b83fa18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c95e798f-378e-4c93-a7e8-f3a28b83fa18
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c95e798f-378e-4c93-a7e8-f3a28b83fa18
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
correlation: qa-5677dcbd-6e81-4067-82ad-9c69d1731135

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5677dcbd-6e81-4067-82ad-9c69d1731135
Content-Type: application/json

--- request body ---
{"handle":"qa-344078daaef1","password":"****"}

--- response: 401 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5677dcbd-6e81-4067-82ad-9c69d1731135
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5677dcbd-6e81-4067-82ad-9c69d1731135"}
```
