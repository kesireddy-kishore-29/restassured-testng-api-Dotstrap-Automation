# Transcript: An unknown credit pack is a 422 on packId

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.CreditsNegativeTest#unknownPackIsA422` |
| Features | FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-558c4c73-37c4-4dbc-b0f0-0b40655032ba` |
| 2 | `POST /v1/auth/token` | 200 | 20 | `qa-5d649fc4-c86e-4611-9d06-dea70721f331` |
| 3 | `POST /v1/credits/purchases` | 422 | 14 | `qa-1dc8698a-9bf3-494c-8600-da80d1bce2be` |
| 4 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-c09aa7b5-0844-4d48-abc2-a15a30873459` |
| 5 | `POST /v1/auth/token` | 401 | 13 | `qa-c599ed2e-939c-47fb-8105-f0a2651c31e2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-558c4c73-37c4-4dbc-b0f0-0b40655032ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-558c4c73-37c4-4dbc-b0f0-0b40655032ba
Content-Type: application/json

--- request body ---
{"handle":"qa-0f9b27b80cd4","displayName":"QA 0f9b27b80cd4","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-558c4c73-37c4-4dbc-b0f0-0b40655032ba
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
Location: /v1/accounts/qa-0f9b27b80cd4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_51baae52-d0b2-4e26-add1-482576f51ac1","handle":"qa-0f9b27b80cd4","displayName":"QA 0f9b27b80cd4","region":"eu","role":"user","createdAt":"2026-12-13T16:11:34.239974117Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-5d649fc4-c86e-4611-9d06-dea70721f331

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d649fc4-c86e-4611-9d06-dea70721f331
Content-Type: application/json

--- request body ---
{"handle":"qa-0f9b27b80cd4","password":"****"}

--- response: 200 in 20 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-5d649fc4-c86e-4611-9d06-dea70721f331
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_51baae52-d0b2-4e26-add1-482576f51ac1"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1dc8698a-9bf3-494c-8600-da80d1bce2be

--- request headers ---
Accept: application/json
Idempotency-Key: qa-63b42b401e444ee38a3097ff70cec1ab
X-Correlation-Id: qa-1dc8698a-9bf3-494c-8600-da80d1bce2be
Content-Type: application/json

--- request body ---
{"packId":"pack-9000"}

--- response: 422 in 14 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1dc8698a-9bf3-494c-8600-da80d1bce2be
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-1dc8698a-9bf3-494c-8600-da80d1bce2be","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c09aa7b5-0844-4d48-abc2-a15a30873459

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c09aa7b5-0844-4d48-abc2-a15a30873459
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c09aa7b5-0844-4d48-abc2-a15a30873459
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
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-c599ed2e-939c-47fb-8105-f0a2651c31e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c599ed2e-939c-47fb-8105-f0a2651c31e2
Content-Type: application/json

--- request body ---
{"handle":"qa-0f9b27b80cd4","password":"****"}

--- response: 401 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c599ed2e-939c-47fb-8105-f0a2651c31e2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c599ed2e-939c-47fb-8105-f0a2651c31e2"}
```
