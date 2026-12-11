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
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-5251553e-ed67-4fc9-b015-d805c8825b1f` |
| 2 | `POST /v1/auth/token` | 200 | 8 | `qa-e2591c57-55f9-4d84-8f28-f78174b9a479` |
| 3 | `POST /v1/credits/purchases` | 400 | 13 | `qa-b450ba5a-8f42-4824-8dac-9b4b00da7435` |
| 4 | `GET /v1/credits/balance` | 200 | 8 | `qa-827bd37b-e4a8-42d1-9f2c-d21d5f583e54` |
| 5 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-b0f0eef7-c000-450e-a089-4ca622c70048` |
| 6 | `POST /v1/auth/token` | 401 | 5 | `qa-8e9bbdcd-157b-4eb5-8bb6-c52bd6abbd17` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5251553e-ed67-4fc9-b015-d805c8825b1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5251553e-ed67-4fc9-b015-d805c8825b1f
Content-Type: application/json

--- request body ---
{"handle":"qa-320b4113a036","displayName":"QA 320b4113a036","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-5251553e-ed67-4fc9-b015-d805c8825b1f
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
Location: /v1/accounts/qa-320b4113a036
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d8a11eb3-4159-4a9e-a34b-ab099f46152b","handle":"qa-320b4113a036","displayName":"QA 320b4113a036","region":"eu","role":"user","createdAt":"2026-12-10T16:58:14.652904742Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e2591c57-55f9-4d84-8f28-f78174b9a479

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2591c57-55f9-4d84-8f28-f78174b9a479
Content-Type: application/json

--- request body ---
{"handle":"qa-320b4113a036","password":"****"}

--- response: 200 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-e2591c57-55f9-4d84-8f28-f78174b9a479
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d8a11eb3-4159-4a9e-a34b-ab099f46152b"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b450ba5a-8f42-4824-8dac-9b4b00da7435

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b450ba5a-8f42-4824-8dac-9b4b00da7435
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 400 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b450ba5a-8f42-4824-8dac-9b4b00da7435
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

{"type":"https://reference-service.example/problems/idempotency-key-required","title":"Idempotency-Key header required","status":400,"detail":"A purchase must carry an Idempotency-Key header of 8-64 characters [A-Za-z0-9_-].","instance":"/v1/credits/purchases","correlationId":"qa-b450ba5a-8f42-4824-8dac-9b4b00da7435"}
```

## 4. GET /v1/credits/balance

```text
#4 GET http://localhost:7070/v1/credits/balance
correlation: qa-827bd37b-e4a8-42d1-9f2c-d21d5f583e54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-827bd37b-e4a8-42d1-9f2c-d21d5f583e54
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-827bd37b-e4a8-42d1-9f2c-d21d5f583e54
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

{"balance":5,"currency":"credits","accountId":"acc_d8a11eb3-4159-4a9e-a34b-ab099f46152b"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b0f0eef7-c000-450e-a089-4ca622c70048

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0f0eef7-c000-450e-a089-4ca622c70048
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b0f0eef7-c000-450e-a089-4ca622c70048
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
correlation: qa-8e9bbdcd-157b-4eb5-8bb6-c52bd6abbd17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e9bbdcd-157b-4eb5-8bb6-c52bd6abbd17
Content-Type: application/json

--- request body ---
{"handle":"qa-320b4113a036","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8e9bbdcd-157b-4eb5-8bb6-c52bd6abbd17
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8e9bbdcd-157b-4eb5-8bb6-c52bd6abbd17"}
```
