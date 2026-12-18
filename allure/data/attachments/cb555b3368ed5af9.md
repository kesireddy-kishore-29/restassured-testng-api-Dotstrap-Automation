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
| 1 | `POST /v1/accounts` | 201 | 343 | `qa-72195552-a597-44d4-8c3f-7fa8068ae7e3` |
| 2 | `POST /v1/auth/token` | 200 | 23 | `qa-0bf9cd51-7711-4e4e-8c16-e28787777539` |
| 3 | `POST /v1/credits/purchases` | 422 | 56 | `qa-6de7d8fd-d8e9-4391-8d9b-d78cb5bb3418` |
| 4 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-427ae3e7-ca96-45d8-baf2-0e2b1b3e3498` |
| 5 | `POST /v1/auth/token` | 401 | 13 | `qa-012cd956-8c80-45a4-b149-97f011b05979` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-72195552-a597-44d4-8c3f-7fa8068ae7e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72195552-a597-44d4-8c3f-7fa8068ae7e3
Content-Type: application/json

--- request body ---
{"handle":"qa-cfb2c2b8afeb","displayName":"QA cfb2c2b8afeb","password":"****","region":"eu"}

--- response: 201 in 343 ms ---
Date: Fri, 18 Dec 2026 08:27:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-72195552-a597-44d4-8c3f-7fa8068ae7e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-cfb2c2b8afeb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_682fff51-33f9-409e-9983-a54026539d71","handle":"qa-cfb2c2b8afeb","displayName":"QA cfb2c2b8afeb","region":"eu","role":"user","createdAt":"2026-12-18T08:27:59.312478161Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-0bf9cd51-7711-4e4e-8c16-e28787777539

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bf9cd51-7711-4e4e-8c16-e28787777539
Content-Type: application/json

--- request body ---
{"handle":"qa-cfb2c2b8afeb","password":"****"}

--- response: 200 in 23 ms ---
Date: Fri, 18 Dec 2026 08:27:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-0bf9cd51-7711-4e4e-8c16-e28787777539
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_682fff51-33f9-409e-9983-a54026539d71"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6de7d8fd-d8e9-4391-8d9b-d78cb5bb3418

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b94d8a91fc564ae69f91b28fdcca4472
X-Correlation-Id: qa-6de7d8fd-d8e9-4391-8d9b-d78cb5bb3418
Content-Type: application/json

--- request body ---
{"packId":"pack-9000"}

--- response: 422 in 56 ms ---
Date: Fri, 18 Dec 2026 08:27:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6de7d8fd-d8e9-4391-8d9b-d78cb5bb3418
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-6de7d8fd-d8e9-4391-8d9b-d78cb5bb3418","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-427ae3e7-ca96-45d8-baf2-0e2b1b3e3498

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-427ae3e7-ca96-45d8-baf2-0e2b1b3e3498
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-427ae3e7-ca96-45d8-baf2-0e2b1b3e3498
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
correlation: qa-012cd956-8c80-45a4-b149-97f011b05979

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-012cd956-8c80-45a4-b149-97f011b05979
Content-Type: application/json

--- request body ---
{"handle":"qa-cfb2c2b8afeb","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-012cd956-8c80-45a4-b149-97f011b05979
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-012cd956-8c80-45a4-b149-97f011b05979"}
```
