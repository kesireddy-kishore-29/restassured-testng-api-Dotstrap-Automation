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
| 1 | `POST /v1/accounts` | 201 | 362 | `qa-3de0a41e-bde7-48f0-a85c-41fd6ceaa9cf` |
| 2 | `POST /v1/auth/token` | 200 | 50 | `qa-d05b9a34-ef5b-4b83-8f95-26de67fd2e95` |
| 3 | `PATCH /v1/accounts/me` | 200 | 33 | `qa-e85252fc-f6da-47e1-8d9c-068622281aae` |
| 4 | `GET /v1/accounts/me` | 200 | 17 | `qa-22550637-037a-4988-8f8e-abddfb1c3cdd` |
| 5 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-178fed65-9c96-4aa7-ac27-13332fc5ea34` |
| 6 | `POST /v1/auth/token` | 401 | 13 | `qa-882cc013-92ab-4ad2-9862-77c76488c7d0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3de0a41e-bde7-48f0-a85c-41fd6ceaa9cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3de0a41e-bde7-48f0-a85c-41fd6ceaa9cf
Content-Type: application/json

--- request body ---
{"handle":"qa-62e1638e28b9","displayName":"QA 62e1638e28b9","password":"****","region":"eu"}

--- response: 201 in 362 ms ---
Date: Sat, 05 Dec 2026 10:53:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-3de0a41e-bde7-48f0-a85c-41fd6ceaa9cf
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
Location: /v1/accounts/qa-62e1638e28b9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c52ad11d-9f84-4042-bbd2-e5c9ad07fe3d","handle":"qa-62e1638e28b9","displayName":"QA 62e1638e28b9","region":"eu","role":"user","createdAt":"2026-12-05T10:53:43.876683465Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-d05b9a34-ef5b-4b83-8f95-26de67fd2e95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d05b9a34-ef5b-4b83-8f95-26de67fd2e95
Content-Type: application/json

--- request body ---
{"handle":"qa-62e1638e28b9","password":"****"}

--- response: 200 in 50 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-d05b9a34-ef5b-4b83-8f95-26de67fd2e95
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c52ad11d-9f84-4042-bbd2-e5c9ad07fe3d"}
```

## 3. PATCH /v1/accounts/me

```text
#3 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-e85252fc-f6da-47e1-8d9c-068622281aae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e85252fc-f6da-47e1-8d9c-068622281aae
Content-Type: application/json

--- request body ---
{"displayName":"Ava Lindqvist"}

--- response: 200 in 33 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-e85252fc-f6da-47e1-8d9c-068622281aae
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

{"id":"acc_c52ad11d-9f84-4042-bbd2-e5c9ad07fe3d","handle":"qa-62e1638e28b9","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-05T10:53:43.876683465Z"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-22550637-037a-4988-8f8e-abddfb1c3cdd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22550637-037a-4988-8f8e-abddfb1c3cdd
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-22550637-037a-4988-8f8e-abddfb1c3cdd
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

{"id":"acc_c52ad11d-9f84-4042-bbd2-e5c9ad07fe3d","handle":"qa-62e1638e28b9","displayName":"Ava Lindqvist","region":"eu","role":"user","createdAt":"2026-12-05T10:53:43.876683465Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-178fed65-9c96-4aa7-ac27-13332fc5ea34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-178fed65-9c96-4aa7-ac27-13332fc5ea34
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-178fed65-9c96-4aa7-ac27-13332fc5ea34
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
correlation: qa-882cc013-92ab-4ad2-9862-77c76488c7d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-882cc013-92ab-4ad2-9862-77c76488c7d0
Content-Type: application/json

--- request body ---
{"handle":"qa-62e1638e28b9","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-882cc013-92ab-4ad2-9862-77c76488c7d0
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-882cc013-92ab-4ad2-9862-77c76488c7d0"}
```
