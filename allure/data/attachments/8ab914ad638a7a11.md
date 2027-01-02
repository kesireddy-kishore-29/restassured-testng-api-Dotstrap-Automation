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
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-b8ca213b-303e-425c-81b7-0aa9ab25e080` |
| 2 | `POST /v1/auth/token` | 200 | 21 | `qa-727c23d3-586a-46b8-ae2b-ffbfbf3c4296` |
| 3 | `POST /v1/credits/purchases` | 422 | 14 | `qa-7f0c8e45-0497-4ae1-9f9b-45e4ad86fd25` |
| 4 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-cac259cc-a58e-4840-86bd-736cc675aa87` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-07ca8f32-c983-4946-9ccc-7ec9a504c123` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b8ca213b-303e-425c-81b7-0aa9ab25e080

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8ca213b-303e-425c-81b7-0aa9ab25e080
Content-Type: application/json

--- request body ---
{"handle":"qa-6ffe032ce4f4","displayName":"QA 6ffe032ce4f4","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-b8ca213b-303e-425c-81b7-0aa9ab25e080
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
Location: /v1/accounts/qa-6ffe032ce4f4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a5fa206c-8458-4d79-9b9d-12ef2604bf35","handle":"qa-6ffe032ce4f4","displayName":"QA 6ffe032ce4f4","region":"eu","role":"user","createdAt":"2027-01-02T09:19:41.849834133Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-727c23d3-586a-46b8-ae2b-ffbfbf3c4296

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-727c23d3-586a-46b8-ae2b-ffbfbf3c4296
Content-Type: application/json

--- request body ---
{"handle":"qa-6ffe032ce4f4","password":"****"}

--- response: 200 in 21 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-727c23d3-586a-46b8-ae2b-ffbfbf3c4296
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a5fa206c-8458-4d79-9b9d-12ef2604bf35"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-7f0c8e45-0497-4ae1-9f9b-45e4ad86fd25

--- request headers ---
Accept: application/json
Idempotency-Key: qa-93637d78564a44c8bd8c8fc70379cfa5
X-Correlation-Id: qa-7f0c8e45-0497-4ae1-9f9b-45e4ad86fd25
Content-Type: application/json

--- request body ---
{"packId":"pack-9000"}

--- response: 422 in 14 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7f0c8e45-0497-4ae1-9f9b-45e4ad86fd25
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-7f0c8e45-0497-4ae1-9f9b-45e4ad86fd25","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cac259cc-a58e-4840-86bd-736cc675aa87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cac259cc-a58e-4840-86bd-736cc675aa87
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sat, 02 Jan 2027 09:19:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cac259cc-a58e-4840-86bd-736cc675aa87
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
correlation: qa-07ca8f32-c983-4946-9ccc-7ec9a504c123

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07ca8f32-c983-4946-9ccc-7ec9a504c123
Content-Type: application/json

--- request body ---
{"handle":"qa-6ffe032ce4f4","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 02 Jan 2027 09:19:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-07ca8f32-c983-4946-9ccc-7ec9a504c123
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-07ca8f32-c983-4946-9ccc-7ec9a504c123"}
```
