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
| 1 | `POST /v1/accounts` | 201 | 354 | `qa-0b0512bd-482b-459b-bafa-9436553a9497` |
| 2 | `POST /v1/auth/token` | 200 | 56 | `qa-b4828369-073c-49a8-a591-814761e85a8a` |
| 3 | `POST /v1/credits/purchases` | 422 | 39 | `qa-6e81623f-2d6e-4785-95e2-39490d14a597` |
| 4 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-9b8083fe-1840-4fc9-b21d-75bcfaf804c2` |
| 5 | `POST /v1/auth/token` | 401 | 19 | `qa-7517460b-5b42-40a1-bc1c-320ce89d80bc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0b0512bd-482b-459b-bafa-9436553a9497

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b0512bd-482b-459b-bafa-9436553a9497
Content-Type: application/json

--- request body ---
{"handle":"qa-6b52a7a8664d","displayName":"QA 6b52a7a8664d","password":"****","region":"eu"}

--- response: 201 in 354 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b0512bd-482b-459b-bafa-9436553a9497
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-6b52a7a8664d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_76383555-72fc-429b-b694-3e1f3cb5fb7a","handle":"qa-6b52a7a8664d","displayName":"QA 6b52a7a8664d","region":"eu","role":"user","createdAt":"2026-12-28T09:57:27.132200148Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-b4828369-073c-49a8-a591-814761e85a8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4828369-073c-49a8-a591-814761e85a8a
Content-Type: application/json

--- request body ---
{"handle":"qa-6b52a7a8664d","password":"****"}

--- response: 200 in 56 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4828369-073c-49a8-a591-814761e85a8a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_76383555-72fc-429b-b694-3e1f3cb5fb7a"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6e81623f-2d6e-4785-95e2-39490d14a597

--- request headers ---
Accept: application/json
Idempotency-Key: qa-cbba3d9850a846fa9135ebaaea49f938
X-Correlation-Id: qa-6e81623f-2d6e-4785-95e2-39490d14a597
Content-Type: application/json

--- request body ---
{"packId":"pack-9000"}

--- response: 422 in 39 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6e81623f-2d6e-4785-95e2-39490d14a597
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-6e81623f-2d6e-4785-95e2-39490d14a597","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9b8083fe-1840-4fc9-b21d-75bcfaf804c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b8083fe-1840-4fc9-b21d-75bcfaf804c2
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9b8083fe-1840-4fc9-b21d-75bcfaf804c2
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
correlation: qa-7517460b-5b42-40a1-bc1c-320ce89d80bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7517460b-5b42-40a1-bc1c-320ce89d80bc
Content-Type: application/json

--- request body ---
{"handle":"qa-6b52a7a8664d","password":"****"}

--- response: 401 in 19 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7517460b-5b42-40a1-bc1c-320ce89d80bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7517460b-5b42-40a1-bc1c-320ce89d80bc"}
```
