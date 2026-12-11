# Transcript: A new display name is stored and returned

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.AccountsTest#displayNameChangeIsPersisted` |
| Features | FEAT-ACCT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 348 | `qa-aa90b4f9-012b-4fb4-b85a-ee2c36deea9f` |
| 2 | `POST /v1/auth/token` | 200 | 48 | `qa-ea8bbffa-1a07-47cb-9d90-33f38858a408` |
| 3 | `PATCH /v1/accounts/me` | 200 | 32 | `qa-3355b1b2-a2b3-4ad6-9ed9-2e5c7875445e` |
| 4 | `GET /v1/accounts/me` | 200 | 11 | `qa-56b08f96-2662-4584-82cb-410daee24117` |
| 5 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-3bd36ae8-686e-4d1b-85e2-5095cd25ddcc` |
| 6 | `POST /v1/auth/token` | 401 | 11 | `qa-28e4b279-5405-484f-8c3c-861dbc39252e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-aa90b4f9-012b-4fb4-b85a-ee2c36deea9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa90b4f9-012b-4fb4-b85a-ee2c36deea9f
Content-Type: application/json

--- request body ---
{"handle":"qa-9fdc109be3d4","displayName":"QA 9fdc109be3d4","password":"****","region":"eu"}

--- response: 201 in 348 ms ---
Date: Tue, 08 Dec 2026 13:25:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa90b4f9-012b-4fb4-b85a-ee2c36deea9f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-9fdc109be3d4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_49aaaf35-e0fd-49f7-b1ea-40a31cde0979","handle":"qa-9fdc109be3d4","displayName":"QA 9fdc109be3d4","region":"eu","role":"user","createdAt":"2026-12-08T13:25:12.419996150Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ea8bbffa-1a07-47cb-9d90-33f38858a408

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea8bbffa-1a07-47cb-9d90-33f38858a408
Content-Type: application/json

--- request body ---
{"handle":"qa-9fdc109be3d4","password":"****"}

--- response: 200 in 48 ms ---
Date: Tue, 08 Dec 2026 13:25:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea8bbffa-1a07-47cb-9d90-33f38858a408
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_49aaaf35-e0fd-49f7-b1ea-40a31cde0979"}
```

## 3. PATCH /v1/accounts/me

```text
#3 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-3355b1b2-a2b3-4ad6-9ed9-2e5c7875445e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3355b1b2-a2b3-4ad6-9ed9-2e5c7875445e
Content-Type: application/json

--- request body ---
{"displayName":"Ava Lindqvist"}

--- response: 200 in 32 ms ---
Date: Tue, 08 Dec 2026 13:25:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-3355b1b2-a2b3-4ad6-9ed9-2e5c7875445e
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
Content-Length: 179

{"id":"acc_49aaaf35-e0fd-49f7-b1ea-40a31cde0979","handle":"qa-9fdc109be3d4","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-08T13:25:12.419996150Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-56b08f96-2662-4584-82cb-410daee24117

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56b08f96-2662-4584-82cb-410daee24117
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-56b08f96-2662-4584-82cb-410daee24117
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
Content-Length: 179

{"id":"acc_49aaaf35-e0fd-49f7-b1ea-40a31cde0979","handle":"qa-9fdc109be3d4","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-08T13:25:12.419996150Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3bd36ae8-686e-4d1b-85e2-5095cd25ddcc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3bd36ae8-686e-4d1b-85e2-5095cd25ddcc
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3bd36ae8-686e-4d1b-85e2-5095cd25ddcc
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
correlation: qa-28e4b279-5405-484f-8c3c-861dbc39252e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28e4b279-5405-484f-8c3c-861dbc39252e
Content-Type: application/json

--- request body ---
{"handle":"qa-9fdc109be3d4","password":"****"}

--- response: 401 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-28e4b279-5405-484f-8c3c-861dbc39252e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-28e4b279-5405-484f-8c3c-861dbc39252e"}
```
