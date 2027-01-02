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
| 1 | `POST /v1/accounts` | 201 | 450 | `qa-4e0b6e37-3019-470a-8e03-26dc86cb70cf` |
| 2 | `POST /v1/auth/token` | 200 | 74 | `qa-3d093a7e-4e46-49df-a318-28c785b5cdda` |
| 3 | `POST /v1/credits/purchases` | 422 | 77 | `qa-57cbdeae-4438-4cd6-a60c-d5eec3b59681` |
| 4 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-9015863d-36a6-491e-bfa2-1e5d7c5ddc4e` |
| 5 | `POST /v1/auth/token` | 401 | 18 | `qa-a6c9a423-67d5-4921-89a7-722559c7ace8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4e0b6e37-3019-470a-8e03-26dc86cb70cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e0b6e37-3019-470a-8e03-26dc86cb70cf
Content-Type: application/json

--- request body ---
{"handle":"qa-efc509c5eb67","displayName":"QA efc509c5eb67","password":"****","region":"eu"}

--- response: 201 in 450 ms ---
Date: Wed, 30 Dec 2026 09:31:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e0b6e37-3019-470a-8e03-26dc86cb70cf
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
Location: /v1/accounts/qa-efc509c5eb67
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ff4cc7ec-ddf8-42e2-9b53-cd47d6592b48","handle":"qa-efc509c5eb67","displayName":"QA efc509c5eb67","region":"eu","role":"user","createdAt":"2026-12-30T09:31:22.973951486Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-3d093a7e-4e46-49df-a318-28c785b5cdda

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d093a7e-4e46-49df-a318-28c785b5cdda
Content-Type: application/json

--- request body ---
{"handle":"qa-efc509c5eb67","password":"****"}

--- response: 200 in 74 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d093a7e-4e46-49df-a318-28c785b5cdda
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ff4cc7ec-ddf8-42e2-9b53-cd47d6592b48"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-57cbdeae-4438-4cd6-a60c-d5eec3b59681

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4c948389350f4dca886450f658b9f699
X-Correlation-Id: qa-57cbdeae-4438-4cd6-a60c-d5eec3b59681
Content-Type: application/json

--- request body ---
{"packId":"pack-9000"}

--- response: 422 in 77 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-57cbdeae-4438-4cd6-a60c-d5eec3b59681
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-57cbdeae-4438-4cd6-a60c-d5eec3b59681","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9015863d-36a6-491e-bfa2-1e5d7c5ddc4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9015863d-36a6-491e-bfa2-1e5d7c5ddc4e
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9015863d-36a6-491e-bfa2-1e5d7c5ddc4e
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
correlation: qa-a6c9a423-67d5-4921-89a7-722559c7ace8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6c9a423-67d5-4921-89a7-722559c7ace8
Content-Type: application/json

--- request body ---
{"handle":"qa-efc509c5eb67","password":"****"}

--- response: 401 in 18 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a6c9a423-67d5-4921-89a7-722559c7ace8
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a6c9a423-67d5-4921-89a7-722559c7ace8"}
```
