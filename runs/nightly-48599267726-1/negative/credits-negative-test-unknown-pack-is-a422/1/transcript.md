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
| 1 | `POST /v1/accounts` | 201 | 12 | `qa-9b39bf0d-0c0b-4fcd-9e71-8b505096050d` |
| 2 | `POST /v1/auth/token` | 200 | 16 | `qa-8175d773-cd0c-406c-bd7d-88c0f8d54e1f` |
| 3 | `POST /v1/credits/purchases` | 422 | 18 | `qa-c9f54373-c132-4ddb-9223-a4d57a48672a` |
| 4 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-59f0163d-31a2-4f36-aa7f-6b9e42a2770c` |
| 5 | `POST /v1/auth/token` | 401 | 17 | `qa-8ebd4db2-c83c-477b-a529-08d7ee9bedbe` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9b39bf0d-0c0b-4fcd-9e71-8b505096050d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b39bf0d-0c0b-4fcd-9e71-8b505096050d
Content-Type: application/json

--- request body ---
{"handle":"qa-32627480e5d7","displayName":"QA 32627480e5d7","password":"****","region":"eu"}

--- response: 201 in 12 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b39bf0d-0c0b-4fcd-9e71-8b505096050d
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
Location: /v1/accounts/qa-32627480e5d7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1df1c943-9f61-4b8c-b52e-66e819b7ea79","handle":"qa-32627480e5d7","displayName":"QA 32627480e5d7","region":"eu","role":"user","createdAt":"2026-12-10T16:58:14.680855633Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-8175d773-cd0c-406c-bd7d-88c0f8d54e1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8175d773-cd0c-406c-bd7d-88c0f8d54e1f
Content-Type: application/json

--- request body ---
{"handle":"qa-32627480e5d7","password":"****"}

--- response: 200 in 16 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-8175d773-cd0c-406c-bd7d-88c0f8d54e1f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1df1c943-9f61-4b8c-b52e-66e819b7ea79"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c9f54373-c132-4ddb-9223-a4d57a48672a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-01a2ee6db38b481aa1332390977bdf7e
X-Correlation-Id: qa-c9f54373-c132-4ddb-9223-a4d57a48672a
Content-Type: application/json

--- request body ---
{"packId":"pack-9000"}

--- response: 422 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c9f54373-c132-4ddb-9223-a4d57a48672a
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-c9f54373-c132-4ddb-9223-a4d57a48672a","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-59f0163d-31a2-4f36-aa7f-6b9e42a2770c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59f0163d-31a2-4f36-aa7f-6b9e42a2770c
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-59f0163d-31a2-4f36-aa7f-6b9e42a2770c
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
correlation: qa-8ebd4db2-c83c-477b-a529-08d7ee9bedbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ebd4db2-c83c-477b-a529-08d7ee9bedbe
Content-Type: application/json

--- request body ---
{"handle":"qa-32627480e5d7","password":"****"}

--- response: 401 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8ebd4db2-c83c-477b-a529-08d7ee9bedbe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8ebd4db2-c83c-477b-a529-08d7ee9bedbe"}
```
