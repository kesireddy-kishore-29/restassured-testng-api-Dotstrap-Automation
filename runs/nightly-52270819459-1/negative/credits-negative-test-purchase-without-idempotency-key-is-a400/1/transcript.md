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
| 1 | `POST /v1/accounts` | 201 | 350 | `qa-0ccf352f-0939-4e4d-afdd-0bdd4c4d98f3` |
| 2 | `POST /v1/auth/token` | 200 | 57 | `qa-e5eb0892-251c-499f-a8bd-cdd8b4578864` |
| 3 | `POST /v1/credits/purchases` | 400 | 43 | `qa-b3cd3fcb-3986-4105-85ad-c39146c173e6` |
| 4 | `GET /v1/credits/balance` | 200 | 19 | `qa-2c6f3fea-6bfd-4c4d-8212-678638b1c1f2` |
| 5 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-a4ee8f83-52fe-42bf-b41e-be09580a9552` |
| 6 | `POST /v1/auth/token` | 401 | 11 | `qa-2a5f4bcd-1f17-46a0-a6fc-e9e058768c01` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0ccf352f-0939-4e4d-afdd-0bdd4c4d98f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ccf352f-0939-4e4d-afdd-0bdd4c4d98f3
Content-Type: application/json

--- request body ---
{"handle":"qa-62a643b8bf44","displayName":"QA 62a643b8bf44","password":"****","region":"eu"}

--- response: 201 in 350 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-0ccf352f-0939-4e4d-afdd-0bdd4c4d98f3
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
Location: /v1/accounts/qa-62a643b8bf44
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6db28f5b-ead1-4e6a-802b-36ffb6344df0","handle":"qa-62a643b8bf44","displayName":"QA 62a643b8bf44","region":"eu","role":"user","createdAt":"2026-12-28T09:57:27.133653879Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e5eb0892-251c-499f-a8bd-cdd8b4578864

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5eb0892-251c-499f-a8bd-cdd8b4578864
Content-Type: application/json

--- request body ---
{"handle":"qa-62a643b8bf44","password":"****"}

--- response: 200 in 57 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5eb0892-251c-499f-a8bd-cdd8b4578864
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6db28f5b-ead1-4e6a-802b-36ffb6344df0"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b3cd3fcb-3986-4105-85ad-c39146c173e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3cd3fcb-3986-4105-85ad-c39146c173e6
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 400 in 43 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b3cd3fcb-3986-4105-85ad-c39146c173e6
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

{"type":"https://reference-service.example/problems/idempotency-key-required","title":"Idempotency-Key header required","status":400,"detail":"A purchase must carry an Idempotency-Key header of 8-64 characters [A-Za-z0-9_-].","instance":"/v1/credits/purchases","correlationId":"qa-b3cd3fcb-3986-4105-85ad-c39146c173e6"}
```

## 4. GET /v1/credits/balance

```text
#4 GET http://localhost:7070/v1/credits/balance
correlation: qa-2c6f3fea-6bfd-4c4d-8212-678638b1c1f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c6f3fea-6bfd-4c4d-8212-678638b1c1f2
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c6f3fea-6bfd-4c4d-8212-678638b1c1f2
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

{"balance":5,"currency":"credits","accountId":"acc_6db28f5b-ead1-4e6a-802b-36ffb6344df0"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a4ee8f83-52fe-42bf-b41e-be09580a9552

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4ee8f83-52fe-42bf-b41e-be09580a9552
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a4ee8f83-52fe-42bf-b41e-be09580a9552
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
correlation: qa-2a5f4bcd-1f17-46a0-a6fc-e9e058768c01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a5f4bcd-1f17-46a0-a6fc-e9e058768c01
Content-Type: application/json

--- request body ---
{"handle":"qa-62a643b8bf44","password":"****"}

--- response: 401 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2a5f4bcd-1f17-46a0-a6fc-e9e058768c01
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2a5f4bcd-1f17-46a0-a6fc-e9e058768c01"}
```
