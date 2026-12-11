# Transcript: A slow server cannot hang the client

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.RetryAndTimeoutTest#clientTimeoutIsEnforcedWithinItsBudget` |
| Features | FEAT-RES-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-044b0074-c40d-4af7-9927-459ddd909265` |
| 2 | `POST /v1/auth/token` | 200 | 27 | `qa-54d40523-8c4e-45ec-8df9-dc8f4febf354` |
| 3 | `GET /v1/accounts/me` | error | 818 | `qa-804d77f3-086b-4248-b6f7-1fa07733bff6` |
| 4 | `GET /v1/accounts/me` | error | 807 | `qa-e9b2ba33-6eb0-4e6a-aa7a-2a981d5aa00a` |
| 5 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-a1c4a620-1b44-4819-8aba-314bc84739ad` |
| 6 | `POST /v1/auth/token` | 401 | 5 | `qa-d9df2d14-a888-48af-a816-41ea674af43d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-044b0074-c40d-4af7-9927-459ddd909265

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-044b0074-c40d-4af7-9927-459ddd909265
Content-Type: application/json

--- request body ---
{"handle":"qa-ca65f002ef2f","displayName":"QA ca65f002ef2f","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-044b0074-c40d-4af7-9927-459ddd909265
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
Location: /v1/accounts/qa-ca65f002ef2f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_07ff9c91-2d79-4abe-8cfa-def5519c6c9d","handle":"qa-ca65f002ef2f","displayName":"QA ca65f002ef2f","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.999242779Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-54d40523-8c4e-45ec-8df9-dc8f4febf354

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54d40523-8c4e-45ec-8df9-dc8f4febf354
Content-Type: application/json

--- request body ---
{"handle":"qa-ca65f002ef2f","password":"****"}

--- response: 200 in 27 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-54d40523-8c4e-45ec-8df9-dc8f4febf354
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_07ff9c91-2d79-4abe-8cfa-def5519c6c9d"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-804d77f3-086b-4248-b6f7-1fa07733bff6

--- request headers ---
Accept: application/json
X-Fault: latency=4000
X-Fault-Key: 64135a1d-2b0e-4a36-a241-bf06379e91a7
X-Correlation-Id: qa-804d77f3-086b-4248-b6f7-1fa07733bff6
Content-Type: application/json

--- response: none in 818 ms ---
error: SocketTimeoutException: Read timed out
```

## 4. GET /v1/accounts/me

```text
#4 GET http://localhost:7070/v1/accounts/me
correlation: qa-e9b2ba33-6eb0-4e6a-aa7a-2a981d5aa00a

--- request headers ---
Accept: application/json
X-Fault: latency=4000
X-Fault-Key: 64135a1d-2b0e-4a36-a241-bf06379e91a7
X-Correlation-Id: qa-e9b2ba33-6eb0-4e6a-aa7a-2a981d5aa00a
Content-Type: application/json

--- response: none in 807 ms ---
error: SocketTimeoutException: Read timed out
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a1c4a620-1b44-4819-8aba-314bc84739ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1c4a620-1b44-4819-8aba-314bc84739ad
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a1c4a620-1b44-4819-8aba-314bc84739ad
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

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d9df2d14-a888-48af-a816-41ea674af43d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9df2d14-a888-48af-a816-41ea674af43d
Content-Type: application/json

--- request body ---
{"handle":"qa-ca65f002ef2f","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d9df2d14-a888-48af-a816-41ea674af43d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d9df2d14-a888-48af-a816-41ea674af43d"}
```
