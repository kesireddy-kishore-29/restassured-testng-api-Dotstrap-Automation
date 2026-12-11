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
| 1 | `POST /v1/accounts` | 201 | 343 | `qa-fb7aaded-8d69-4c4c-9ba1-e6e7cdbf51b1` |
| 2 | `POST /v1/auth/token` | 200 | 48 | `qa-676ea07b-6fbd-478b-a874-2f262712ffb2` |
| 3 | `PATCH /v1/accounts/me` | 200 | 37 | `qa-72e14099-27b6-4c66-be89-b23610d6e876` |
| 4 | `GET /v1/accounts/me` | 200 | 26 | `qa-ad91cca1-a3de-4783-9a57-3665d2e8e76e` |
| 5 | `DELETE /v1/accounts/me` | 204 | 43 | `qa-78ead31c-4d84-4509-82f0-c4a76c53e155` |
| 6 | `POST /v1/auth/token` | 401 | 21 | `qa-d95aefd4-82f1-4490-93ff-af676ddfc1fa` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fb7aaded-8d69-4c4c-9ba1-e6e7cdbf51b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb7aaded-8d69-4c4c-9ba1-e6e7cdbf51b1
Content-Type: application/json

--- request body ---
{"handle":"qa-fbd522b46dcf","displayName":"QA fbd522b46dcf","password":"****","region":"eu"}

--- response: 201 in 343 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb7aaded-8d69-4c4c-9ba1-e6e7cdbf51b1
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
Location: /v1/accounts/qa-fbd522b46dcf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b0aa0e62-34c2-4042-b799-a157ba9a7c88","handle":"qa-fbd522b46dcf","displayName":"QA fbd522b46dcf","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.032302604Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-676ea07b-6fbd-478b-a874-2f262712ffb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-676ea07b-6fbd-478b-a874-2f262712ffb2
Content-Type: application/json

--- request body ---
{"handle":"qa-fbd522b46dcf","password":"****"}

--- response: 200 in 48 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-676ea07b-6fbd-478b-a874-2f262712ffb2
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b0aa0e62-34c2-4042-b799-a157ba9a7c88"}
```

## 3. PATCH /v1/accounts/me

```text
#3 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-72e14099-27b6-4c66-be89-b23610d6e876

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72e14099-27b6-4c66-be89-b23610d6e876
Content-Type: application/json

--- request body ---
{"displayName":"Ava Lindqvist"}

--- response: 200 in 37 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-72e14099-27b6-4c66-be89-b23610d6e876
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

{"id":"acc_b0aa0e62-34c2-4042-b799-a157ba9a7c88","handle":"qa-fbd522b46dcf","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.032302604Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-ad91cca1-a3de-4783-9a57-3665d2e8e76e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad91cca1-a3de-4783-9a57-3665d2e8e76e
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad91cca1-a3de-4783-9a57-3665d2e8e76e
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

{"id":"acc_b0aa0e62-34c2-4042-b799-a157ba9a7c88","handle":"qa-fbd522b46dcf","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.032302604Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-78ead31c-4d84-4509-82f0-c4a76c53e155

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78ead31c-4d84-4509-82f0-c4a76c53e155
Content-Type: application/json

--- response: 204 in 43 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-78ead31c-4d84-4509-82f0-c4a76c53e155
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
correlation: qa-d95aefd4-82f1-4490-93ff-af676ddfc1fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d95aefd4-82f1-4490-93ff-af676ddfc1fa
Content-Type: application/json

--- request body ---
{"handle":"qa-fbd522b46dcf","password":"****"}

--- response: 401 in 21 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d95aefd4-82f1-4490-93ff-af676ddfc1fa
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d95aefd4-82f1-4490-93ff-af676ddfc1fa"}
```
