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
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-836e65cf-fa0e-4f43-8703-48b8fb8e467c` |
| 2 | `POST /v1/auth/token` | 200 | 33 | `qa-45864246-4ecd-4577-9300-270e143620b5` |
| 3 | `POST /v1/credits/purchases` | 422 | 31 | `qa-2466aa47-9c6e-4f60-9f7e-c9df038814fd` |
| 4 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-80bd7ea9-95b2-43c7-af47-8eed0db1ce8d` |
| 5 | `POST /v1/auth/token` | 401 | 29 | `qa-dff696f8-27fa-4216-a03c-8363be6c37c7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-836e65cf-fa0e-4f43-8703-48b8fb8e467c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-836e65cf-fa0e-4f43-8703-48b8fb8e467c
Content-Type: application/json

--- request body ---
{"handle":"qa-33e83847cc1a","displayName":"QA 33e83847cc1a","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-836e65cf-fa0e-4f43-8703-48b8fb8e467c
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
Location: /v1/accounts/qa-33e83847cc1a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5be225b0-33c4-446a-bf77-69d4b5bc776d","handle":"qa-33e83847cc1a","displayName":"QA 33e83847cc1a","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.937819046Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-45864246-4ecd-4577-9300-270e143620b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45864246-4ecd-4577-9300-270e143620b5
Content-Type: application/json

--- request body ---
{"handle":"qa-33e83847cc1a","password":"****"}

--- response: 200 in 33 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-45864246-4ecd-4577-9300-270e143620b5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5be225b0-33c4-446a-bf77-69d4b5bc776d"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-2466aa47-9c6e-4f60-9f7e-c9df038814fd

--- request headers ---
Accept: application/json
Idempotency-Key: qa-153b028f1f55408da8ac6de1f4b067f6
X-Correlation-Id: qa-2466aa47-9c6e-4f60-9f7e-c9df038814fd
Content-Type: application/json

--- request body ---
{"packId":"pack-9000"}

--- response: 422 in 31 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2466aa47-9c6e-4f60-9f7e-c9df038814fd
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-2466aa47-9c6e-4f60-9f7e-c9df038814fd","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-80bd7ea9-95b2-43c7-af47-8eed0db1ce8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80bd7ea9-95b2-43c7-af47-8eed0db1ce8d
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-80bd7ea9-95b2-43c7-af47-8eed0db1ce8d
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
correlation: qa-dff696f8-27fa-4216-a03c-8363be6c37c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dff696f8-27fa-4216-a03c-8363be6c37c7
Content-Type: application/json

--- request body ---
{"handle":"qa-33e83847cc1a","password":"****"}

--- response: 401 in 29 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dff696f8-27fa-4216-a03c-8363be6c37c7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dff696f8-27fa-4216-a03c-8363be6c37c7"}
```
