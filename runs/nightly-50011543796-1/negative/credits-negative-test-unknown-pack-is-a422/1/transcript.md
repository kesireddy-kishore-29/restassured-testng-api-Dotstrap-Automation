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
| 1 | `POST /v1/accounts` | 201 | 367 | `qa-82e3eca8-32a2-4cc6-bb0d-c27eefeb248b` |
| 2 | `POST /v1/auth/token` | 200 | 74 | `qa-12f2807f-d46a-4eba-bb73-0d4105918b9d` |
| 3 | `POST /v1/credits/purchases` | 422 | 48 | `qa-68d63e8e-97ae-4027-a089-fe0e919c44b7` |
| 4 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-c70035e4-162c-4333-b3e9-e39f281aeaf9` |
| 5 | `POST /v1/auth/token` | 401 | 13 | `qa-ad97abf9-0da5-4c7e-9f63-f355087fdaa3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-82e3eca8-32a2-4cc6-bb0d-c27eefeb248b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82e3eca8-32a2-4cc6-bb0d-c27eefeb248b
Content-Type: application/json

--- request body ---
{"handle":"qa-10f208851854","displayName":"QA 10f208851854","password":"****","region":"eu"}

--- response: 201 in 367 ms ---
Date: Thu, 17 Dec 2026 08:35:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-82e3eca8-32a2-4cc6-bb0d-c27eefeb248b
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
Location: /v1/accounts/qa-10f208851854
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3cbc5a8c-a8e3-4e5b-8bff-2cf6273829f4","handle":"qa-10f208851854","displayName":"QA 10f208851854","region":"eu","role":"user","createdAt":"2026-12-17T08:35:43.780465587Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-12f2807f-d46a-4eba-bb73-0d4105918b9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12f2807f-d46a-4eba-bb73-0d4105918b9d
Content-Type: application/json

--- request body ---
{"handle":"qa-10f208851854","password":"****"}

--- response: 200 in 74 ms ---
Date: Thu, 17 Dec 2026 08:35:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-12f2807f-d46a-4eba-bb73-0d4105918b9d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3cbc5a8c-a8e3-4e5b-8bff-2cf6273829f4"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-68d63e8e-97ae-4027-a089-fe0e919c44b7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-dd2f9e4058e44ab58032ec147f52c756
X-Correlation-Id: qa-68d63e8e-97ae-4027-a089-fe0e919c44b7
Content-Type: application/json

--- request body ---
{"packId":"pack-9000"}

--- response: 422 in 48 ms ---
Date: Thu, 17 Dec 2026 08:35:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-68d63e8e-97ae-4027-a089-fe0e919c44b7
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-68d63e8e-97ae-4027-a089-fe0e919c44b7","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c70035e4-162c-4333-b3e9-e39f281aeaf9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c70035e4-162c-4333-b3e9-e39f281aeaf9
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c70035e4-162c-4333-b3e9-e39f281aeaf9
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
correlation: qa-ad97abf9-0da5-4c7e-9f63-f355087fdaa3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad97abf9-0da5-4c7e-9f63-f355087fdaa3
Content-Type: application/json

--- request body ---
{"handle":"qa-10f208851854","password":"****"}

--- response: 401 in 13 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ad97abf9-0da5-4c7e-9f63-f355087fdaa3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ad97abf9-0da5-4c7e-9f63-f355087fdaa3"}
```
