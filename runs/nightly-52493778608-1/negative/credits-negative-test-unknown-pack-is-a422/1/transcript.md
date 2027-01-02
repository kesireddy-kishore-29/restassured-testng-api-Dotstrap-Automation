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
| 1 | `POST /v1/accounts` | 201 | 488 | `qa-4a91babe-0e9e-4639-878b-502824e6e24a` |
| 2 | `POST /v1/auth/token` | 200 | 108 | `qa-a46fbfaa-9c10-4d56-8b8b-f1e173b039e1` |
| 3 | `POST /v1/credits/purchases` | 422 | 79 | `qa-1d4cd7e2-7d51-45b0-abeb-48c59c392c66` |
| 4 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-6da71e02-0e77-4cc5-9907-d4901cb13f53` |
| 5 | `POST /v1/auth/token` | 401 | 13 | `qa-0a970858-8ae1-43da-b78a-e5964044f33f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4a91babe-0e9e-4639-878b-502824e6e24a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a91babe-0e9e-4639-878b-502824e6e24a
Content-Type: application/json

--- request body ---
{"handle":"qa-0bea896bb691","displayName":"QA 0bea896bb691","password":"****","region":"eu"}

--- response: 201 in 488 ms ---
Date: Tue, 29 Dec 2026 09:44:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a91babe-0e9e-4639-878b-502824e6e24a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 11
Location: /v1/accounts/qa-0bea896bb691
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8a22eaa6-8741-4393-974c-74e3bceaab2e","handle":"qa-0bea896bb691","displayName":"QA 0bea896bb691","region":"eu","role":"user","createdAt":"2026-12-29T09:44:18.264070443Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-a46fbfaa-9c10-4d56-8b8b-f1e173b039e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a46fbfaa-9c10-4d56-8b8b-f1e173b039e1
Content-Type: application/json

--- request body ---
{"handle":"qa-0bea896bb691","password":"****"}

--- response: 200 in 108 ms ---
Date: Tue, 29 Dec 2026 09:44:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-a46fbfaa-9c10-4d56-8b8b-f1e173b039e1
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8a22eaa6-8741-4393-974c-74e3bceaab2e"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1d4cd7e2-7d51-45b0-abeb-48c59c392c66

--- request headers ---
Accept: application/json
Idempotency-Key: qa-9fa8ea545cbd4e1c89ad78cd7351a69b
X-Correlation-Id: qa-1d4cd7e2-7d51-45b0-abeb-48c59c392c66
Content-Type: application/json

--- request body ---
{"packId":"pack-9000"}

--- response: 422 in 79 ms ---
Date: Tue, 29 Dec 2026 09:44:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1d4cd7e2-7d51-45b0-abeb-48c59c392c66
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-1d4cd7e2-7d51-45b0-abeb-48c59c392c66","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6da71e02-0e77-4cc5-9907-d4901cb13f53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6da71e02-0e77-4cc5-9907-d4901cb13f53
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6da71e02-0e77-4cc5-9907-d4901cb13f53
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
correlation: qa-0a970858-8ae1-43da-b78a-e5964044f33f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a970858-8ae1-43da-b78a-e5964044f33f
Content-Type: application/json

--- request body ---
{"handle":"qa-0bea896bb691","password":"****"}

--- response: 401 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0a970858-8ae1-43da-b78a-e5964044f33f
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0a970858-8ae1-43da-b78a-e5964044f33f"}
```
