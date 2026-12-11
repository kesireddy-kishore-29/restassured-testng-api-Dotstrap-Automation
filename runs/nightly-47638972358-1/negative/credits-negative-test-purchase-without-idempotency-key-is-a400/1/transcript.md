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
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-baf8935b-b688-4dcc-b594-6c611ac777f9` |
| 2 | `POST /v1/auth/token` | 200 | 16 | `qa-3fe513af-4583-4f72-9acb-5ac91b2a36d8` |
| 3 | `POST /v1/credits/purchases` | 400 | 21 | `qa-9db63d31-688d-451b-b144-9a09992d04e6` |
| 4 | `GET /v1/credits/balance` | 200 | 11 | `qa-b37cecbf-cb66-4343-a5a4-b459bdb7d22f` |
| 5 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-f7a3de3a-cf9e-44a0-a79e-91ac7547c0a8` |
| 6 | `POST /v1/auth/token` | 401 | 7 | `qa-6081fa2e-ea7c-4e2a-b76c-71ee907626bb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-baf8935b-b688-4dcc-b594-6c611ac777f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-baf8935b-b688-4dcc-b594-6c611ac777f9
Content-Type: application/json

--- request body ---
{"handle":"qa-43c6ede27140","displayName":"QA 43c6ede27140","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-baf8935b-b688-4dcc-b594-6c611ac777f9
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
Location: /v1/accounts/qa-43c6ede27140
X-Served-Region: eu
Content-Length: 181

{"id":"acc_26cf2509-16fb-44c4-b0c2-53941f93ee84","handle":"qa-43c6ede27140","displayName":"QA 43c6ede27140","region":"eu","role":"user","createdAt":"2026-12-06T10:32:51.908308473Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-3fe513af-4583-4f72-9acb-5ac91b2a36d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3fe513af-4583-4f72-9acb-5ac91b2a36d8
Content-Type: application/json

--- request body ---
{"handle":"qa-43c6ede27140","password":"****"}

--- response: 200 in 16 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-3fe513af-4583-4f72-9acb-5ac91b2a36d8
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_26cf2509-16fb-44c4-b0c2-53941f93ee84"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9db63d31-688d-451b-b144-9a09992d04e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9db63d31-688d-451b-b144-9a09992d04e6
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 400 in 21 ms ---
Date: Sun, 06 Dec 2026 10:32:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9db63d31-688d-451b-b144-9a09992d04e6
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

{"type":"https://reference-service.example/problems/idempotency-key-required","title":"Idempotency-Key header required","status":400,"detail":"A purchase must carry an Idempotency-Key header of 8-64 characters [A-Za-z0-9_-].","instance":"/v1/credits/purchases","correlationId":"qa-9db63d31-688d-451b-b144-9a09992d04e6"}
```

## 4. GET /v1/credits/balance

```text
#4 GET http://localhost:7070/v1/credits/balance
correlation: qa-b37cecbf-cb66-4343-a5a4-b459bdb7d22f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b37cecbf-cb66-4343-a5a4-b459bdb7d22f
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-b37cecbf-cb66-4343-a5a4-b459bdb7d22f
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

{"balance":5,"currency":"credits","accountId":"acc_26cf2509-16fb-44c4-b0c2-53941f93ee84"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f7a3de3a-cf9e-44a0-a79e-91ac7547c0a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7a3de3a-cf9e-44a0-a79e-91ac7547c0a8
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f7a3de3a-cf9e-44a0-a79e-91ac7547c0a8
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
correlation: qa-6081fa2e-ea7c-4e2a-b76c-71ee907626bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6081fa2e-ea7c-4e2a-b76c-71ee907626bb
Content-Type: application/json

--- request body ---
{"handle":"qa-43c6ede27140","password":"****"}

--- response: 401 in 7 ms ---
Date: Sun, 06 Dec 2026 10:32:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6081fa2e-ea7c-4e2a-b76c-71ee907626bb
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6081fa2e-ea7c-4e2a-b76c-71ee907626bb"}
```
