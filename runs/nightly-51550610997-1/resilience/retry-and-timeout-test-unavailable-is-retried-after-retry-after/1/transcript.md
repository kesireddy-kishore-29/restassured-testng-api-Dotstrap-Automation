# Transcript: A 503 with Retry-After is retried after the wait

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.RetryAndTimeoutTest#unavailableIsRetriedAfterRetryAfter` |
| Features | FEAT-RES-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 372 | `qa-0c014370-a9c1-4e0f-9714-80ecde241637` |
| 2 | `POST /v1/auth/token` | 200 | 59 | `qa-1c042e01-c1cf-4fd4-9aca-e087b9b632d8` |
| 3 | `GET /v1/accounts/me` | 503 | 70 | `qa-add82111-5768-4c6c-b2c9-69584e5fbf8d` |
| 4 | `GET /v1/accounts/me` | 200 | 13 | `qa-b7bf74de-fe04-48a3-a496-db6a726c9df9` |
| 5 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-390bd868-3261-464f-a04c-059280ad7d91` |
| 6 | `POST /v1/auth/token` | 401 | 5 | `qa-0c085495-8f58-4aac-956f-d4709db7e9e8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0c014370-a9c1-4e0f-9714-80ecde241637

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c014370-a9c1-4e0f-9714-80ecde241637
Content-Type: application/json

--- request body ---
{"handle":"qa-5adad0f14b72","displayName":"QA 5adad0f14b72","password":"****","region":"eu"}

--- response: 201 in 372 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c014370-a9c1-4e0f-9714-80ecde241637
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
Location: /v1/accounts/qa-5adad0f14b72
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a5f1f43a-67e0-48c6-8bb6-643d0e6bedf9","handle":"qa-5adad0f14b72","displayName":"QA 5adad0f14b72","region":"eu","role":"user","createdAt":"2026-12-24T08:59:09.950144801Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-1c042e01-c1cf-4fd4-9aca-e087b9b632d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c042e01-c1cf-4fd4-9aca-e087b9b632d8
Content-Type: application/json

--- request body ---
{"handle":"qa-5adad0f14b72","password":"****"}

--- response: 200 in 59 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c042e01-c1cf-4fd4-9aca-e087b9b632d8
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a5f1f43a-67e0-48c6-8bb6-643d0e6bedf9"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-add82111-5768-4c6c-b2c9-69584e5fbf8d

--- request headers ---
Accept: application/json
X-Fault-Key: 987bff20-67a6-498e-9bab-43c7ec8686a9
X-Fault: unavailable-once
X-Correlation-Id: qa-add82111-5768-4c6c-b2c9-69584e5fbf8d
Content-Type: application/json

--- response: 503 in 70 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-add82111-5768-4c6c-b2c9-69584e5fbf8d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-add82111-5768-4c6c-b2c9-69584e5fbf8d"}
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-b7bf74de-fe04-48a3-a496-db6a726c9df9

--- request headers ---
Accept: application/json
X-Fault-Key: 987bff20-67a6-498e-9bab-43c7ec8686a9
X-Fault: unavailable-once
X-Correlation-Id: qa-b7bf74de-fe04-48a3-a496-db6a726c9df9
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 24 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-b7bf74de-fe04-48a3-a496-db6a726c9df9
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
Content-Length: 181

{"id":"acc_a5f1f43a-67e0-48c6-8bb6-643d0e6bedf9","handle":"qa-5adad0f14b72","displayName":"QA 5adad0f14b72","region":"eu","role":"user","createdAt":"2026-12-24T08:59:09.950144801Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-390bd868-3261-464f-a04c-059280ad7d91

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-390bd868-3261-464f-a04c-059280ad7d91
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-390bd868-3261-464f-a04c-059280ad7d91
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

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0c085495-8f58-4aac-956f-d4709db7e9e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c085495-8f58-4aac-956f-d4709db7e9e8
Content-Type: application/json

--- request body ---
{"handle":"qa-5adad0f14b72","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0c085495-8f58-4aac-956f-d4709db7e9e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0c085495-8f58-4aac-956f-d4709db7e9e8"}
```
