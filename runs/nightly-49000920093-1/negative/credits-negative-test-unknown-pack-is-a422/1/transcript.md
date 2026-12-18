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
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-0781e781-e0b6-4209-bd92-156e097c0466` |
| 2 | `POST /v1/auth/token` | 200 | 29 | `qa-3d3aa5a0-5ab1-45bf-8fb8-501f3421f9c5` |
| 3 | `POST /v1/credits/purchases` | 422 | 18 | `qa-adebe994-49e9-4544-be62-f5e324f37ec6` |
| 4 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-2ad790f2-80c3-43da-857d-43f2ed02886a` |
| 5 | `POST /v1/auth/token` | 401 | 8 | `qa-2a5e57a9-087d-4382-8599-f9e2bffc8cfe` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0781e781-e0b6-4209-bd92-156e097c0466

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0781e781-e0b6-4209-bd92-156e097c0466
Content-Type: application/json

--- request body ---
{"handle":"qa-9d9d842c4296","displayName":"QA 9d9d842c4296","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-0781e781-e0b6-4209-bd92-156e097c0466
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
Location: /v1/accounts/qa-9d9d842c4296
X-Served-Region: eu
Content-Length: 181

{"id":"acc_523db1d3-c1c0-485c-a2ae-a0715849570e","handle":"qa-9d9d842c4296","displayName":"QA 9d9d842c4296","region":"eu","role":"user","createdAt":"2026-12-12T17:00:13.342759192Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-3d3aa5a0-5ab1-45bf-8fb8-501f3421f9c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d3aa5a0-5ab1-45bf-8fb8-501f3421f9c5
Content-Type: application/json

--- request body ---
{"handle":"qa-9d9d842c4296","password":"****"}

--- response: 200 in 29 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d3aa5a0-5ab1-45bf-8fb8-501f3421f9c5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_523db1d3-c1c0-485c-a2ae-a0715849570e"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-adebe994-49e9-4544-be62-f5e324f37ec6

--- request headers ---
Accept: application/json
Idempotency-Key: qa-3bf33a4bd5cd455abc599b289cf67032
X-Correlation-Id: qa-adebe994-49e9-4544-be62-f5e324f37ec6
Content-Type: application/json

--- request body ---
{"packId":"pack-9000"}

--- response: 422 in 18 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-adebe994-49e9-4544-be62-f5e324f37ec6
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-adebe994-49e9-4544-be62-f5e324f37ec6","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2ad790f2-80c3-43da-857d-43f2ed02886a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ad790f2-80c3-43da-857d-43f2ed02886a
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2ad790f2-80c3-43da-857d-43f2ed02886a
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
correlation: qa-2a5e57a9-087d-4382-8599-f9e2bffc8cfe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a5e57a9-087d-4382-8599-f9e2bffc8cfe
Content-Type: application/json

--- request body ---
{"handle":"qa-9d9d842c4296","password":"****"}

--- response: 401 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2a5e57a9-087d-4382-8599-f9e2bffc8cfe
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2a5e57a9-087d-4382-8599-f9e2bffc8cfe"}
```
