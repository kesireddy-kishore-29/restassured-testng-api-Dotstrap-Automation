# Transcript: A handle that is already taken is a 409

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#takenHandleIsA409` |
| Features | FEAT-ACCT-01, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 9 | `qa-27d3b379-cab9-48e6-9c45-d6908f2c6935` |
| 2 | `POST /v1/accounts` | 409 | 9 | `qa-585187fc-0696-4354-b77d-bf2b0fcbffd0` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-9096047e-bb18-4375-950b-0a1246f4de4c` |
| 4 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-d4283eb5-6ad8-4a7a-b352-b49abf7a308e` |
| 5 | `POST /v1/auth/token` | 401 | 7 | `qa-e92ddf13-7fbd-49c3-a037-ba8aeafbf1af` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-27d3b379-cab9-48e6-9c45-d6908f2c6935

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27d3b379-cab9-48e6-9c45-d6908f2c6935
Content-Type: application/json

--- request body ---
{"handle":"qa-d2a3c37429f8","displayName":"QA d2a3c37429f8","password":"****","region":"eu"}

--- response: 201 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-27d3b379-cab9-48e6-9c45-d6908f2c6935
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 9
Location: /v1/accounts/qa-d2a3c37429f8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_843a9a1c-148b-419f-b99e-07c753ea3946","handle":"qa-d2a3c37429f8","displayName":"QA d2a3c37429f8","region":"eu","role":"user","createdAt":"2026-12-28T09:57:28.429601690Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-585187fc-0696-4354-b77d-bf2b0fcbffd0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-585187fc-0696-4354-b77d-bf2b0fcbffd0
Content-Type: application/json

--- request body ---
{"handle":"qa-d2a3c37429f8","displayName":"Copy","password":"****","region":"eu"}

--- response: 409 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-585187fc-0696-4354-b77d-bf2b0fcbffd0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Content-Length: 245

{"type":"https://reference-service.example/problems/handle-taken","title":"Handle already taken","status":409,"detail":"The handle 'qa-d2a3c37429f8' is in use.","instance":"/v1/accounts","correlationId":"qa-585187fc-0696-4354-b77d-bf2b0fcbffd0"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9096047e-bb18-4375-950b-0a1246f4de4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9096047e-bb18-4375-950b-0a1246f4de4c
Content-Type: application/json

--- request body ---
{"handle":"qa-d2a3c37429f8","password":"****"}

--- response: 200 in 21 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-9096047e-bb18-4375-950b-0a1246f4de4c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_843a9a1c-148b-419f-b99e-07c753ea3946"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d4283eb5-6ad8-4a7a-b352-b49abf7a308e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4283eb5-6ad8-4a7a-b352-b49abf7a308e
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d4283eb5-6ad8-4a7a-b352-b49abf7a308e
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
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-e92ddf13-7fbd-49c3-a037-ba8aeafbf1af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e92ddf13-7fbd-49c3-a037-ba8aeafbf1af
Content-Type: application/json

--- request body ---
{"handle":"qa-d2a3c37429f8","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e92ddf13-7fbd-49c3-a037-ba8aeafbf1af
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e92ddf13-7fbd-49c3-a037-ba8aeafbf1af"}
```
