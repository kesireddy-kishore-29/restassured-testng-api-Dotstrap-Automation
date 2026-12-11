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
| 1 | `POST /v1/accounts` | 201 | 348 | `qa-a9128bbd-55f5-4014-8bec-5490a74c577f` |
| 2 | `POST /v1/auth/token` | 200 | 48 | `qa-bcf7b4ee-b298-41ca-846c-1ab986831640` |
| 3 | `PATCH /v1/accounts/me` | 200 | 24 | `qa-28246f01-d2a5-4a17-9144-5df611f839e7` |
| 4 | `GET /v1/accounts/me` | 200 | 14 | `qa-dd3e0627-6322-49de-9511-18d33c539a31` |
| 5 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-49f122bb-bf33-4b27-b186-58dfaa53cde2` |
| 6 | `POST /v1/auth/token` | 401 | 18 | `qa-87a4abbe-dc27-4d49-88cb-1e71a086cc7f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a9128bbd-55f5-4014-8bec-5490a74c577f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9128bbd-55f5-4014-8bec-5490a74c577f
Content-Type: application/json

--- request body ---
{"handle":"qa-05126bf1c855","displayName":"QA 05126bf1c855","password":"****","region":"eu"}

--- response: 201 in 348 ms ---
Date: Fri, 04 Dec 2026 03:19:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9128bbd-55f5-4014-8bec-5490a74c577f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-05126bf1c855
X-Served-Region: eu
Content-Length: 181

{"id":"acc_668bece1-06b9-4db6-81e0-96e0877594ba","handle":"qa-05126bf1c855","displayName":"QA 05126bf1c855","region":"eu","role":"user","createdAt":"2026-12-04T03:19:49.318580502Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-bcf7b4ee-b298-41ca-846c-1ab986831640

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcf7b4ee-b298-41ca-846c-1ab986831640
Content-Type: application/json

--- request body ---
{"handle":"qa-05126bf1c855","password":"****"}

--- response: 200 in 48 ms ---
Date: Fri, 04 Dec 2026 03:19:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-bcf7b4ee-b298-41ca-846c-1ab986831640
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_668bece1-06b9-4db6-81e0-96e0877594ba"}
```

## 3. PATCH /v1/accounts/me

```text
#3 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-28246f01-d2a5-4a17-9144-5df611f839e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28246f01-d2a5-4a17-9144-5df611f839e7
Content-Type: application/json

--- request body ---
{"displayName":"Ava Lindqvist"}

--- response: 200 in 24 ms ---
Date: Fri, 04 Dec 2026 03:19:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-28246f01-d2a5-4a17-9144-5df611f839e7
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

{"id":"acc_668bece1-06b9-4db6-81e0-96e0877594ba","handle":"qa-05126bf1c855","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-04T03:19:49.318580502Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-dd3e0627-6322-49de-9511-18d33c539a31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd3e0627-6322-49de-9511-18d33c539a31
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 04 Dec 2026 03:19:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd3e0627-6322-49de-9511-18d33c539a31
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

{"id":"acc_668bece1-06b9-4db6-81e0-96e0877594ba","handle":"qa-05126bf1c855","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-04T03:19:49.318580502Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-49f122bb-bf33-4b27-b186-58dfaa53cde2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49f122bb-bf33-4b27-b186-58dfaa53cde2
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-49f122bb-bf33-4b27-b186-58dfaa53cde2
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
correlation: qa-87a4abbe-dc27-4d49-88cb-1e71a086cc7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87a4abbe-dc27-4d49-88cb-1e71a086cc7f
Content-Type: application/json

--- request body ---
{"handle":"qa-05126bf1c855","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-87a4abbe-dc27-4d49-88cb-1e71a086cc7f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-87a4abbe-dc27-4d49-88cb-1e71a086cc7f"}
```
