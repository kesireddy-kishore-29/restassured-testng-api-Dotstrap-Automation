# Transcript: Requests are served by the home region, whichever edge they arrive at [EU, us]

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#servedByTheHomeRegionFromAnyEdge[1]` |
| Features | FEAT-REGION-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 384 | `qa-22a9dfc5-438e-48c8-b813-25602a36b7cb` |
| 2 | `POST /v1/auth/token` | 200 | 38 | `qa-b890d66d-46c1-4f5d-a224-3273251ce7d7` |
| 3 | `GET /v1/accounts/me` | 200 | 46 | `qa-183370e1-1252-426b-ac1b-f63e12cdfe94` |
| 4 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-07eef82d-3bfc-4f12-8cf9-a8ff2114176f` |
| 5 | `POST /v1/auth/token` | 401 | 30 | `qa-647f9b2a-9b39-48fc-9315-28770987915a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-22a9dfc5-438e-48c8-b813-25602a36b7cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22a9dfc5-438e-48c8-b813-25602a36b7cb
Content-Type: application/json

--- request body ---
{"handle":"qa-40d0ca1b7bf3","displayName":"QA 40d0ca1b7bf3","password":"****","region":"eu"}

--- response: 201 in 384 ms ---
Date: Sat, 05 Dec 2026 10:53:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-22a9dfc5-438e-48c8-b813-25602a36b7cb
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
Location: /v1/accounts/qa-40d0ca1b7bf3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2654f351-4b20-4c37-92e2-b81b4811e0ed","handle":"qa-40d0ca1b7bf3","displayName":"QA 40d0ca1b7bf3","region":"eu","role":"user","createdAt":"2026-12-05T10:53:37.259528502Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-b890d66d-46c1-4f5d-a224-3273251ce7d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b890d66d-46c1-4f5d-a224-3273251ce7d7
Content-Type: application/json

--- request body ---
{"handle":"qa-40d0ca1b7bf3","password":"****"}

--- response: 200 in 38 ms ---
Date: Sat, 05 Dec 2026 10:53:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-b890d66d-46c1-4f5d-a224-3273251ce7d7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2654f351-4b20-4c37-92e2-b81b4811e0ed"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-183370e1-1252-426b-ac1b-f63e12cdfe94

--- request headers ---
Accept: application/json
X-Edge-Region: us
X-Correlation-Id: qa-183370e1-1252-426b-ac1b-f63e12cdfe94
Content-Type: application/json

--- response: 200 in 46 ms ---
Date: Sat, 05 Dec 2026 10:53:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-183370e1-1252-426b-ac1b-f63e12cdfe94
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
X-Edge-Region: us
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2654f351-4b20-4c37-92e2-b81b4811e0ed","handle":"qa-40d0ca1b7bf3","displayName":"QA 40d0ca1b7bf3","region":"eu","role":"user","createdAt":"2026-12-05T10:53:37.259528502Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-07eef82d-3bfc-4f12-8cf9-a8ff2114176f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07eef82d-3bfc-4f12-8cf9-a8ff2114176f
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Sat, 05 Dec 2026 10:53:37 GMT
Content-Type: text/plain
X-Correlation-Id: qa-07eef82d-3bfc-4f12-8cf9-a8ff2114176f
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
correlation: qa-647f9b2a-9b39-48fc-9315-28770987915a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-647f9b2a-9b39-48fc-9315-28770987915a
Content-Type: application/json

--- request body ---
{"handle":"qa-40d0ca1b7bf3","password":"****"}

--- response: 401 in 30 ms ---
Date: Sat, 05 Dec 2026 10:53:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-647f9b2a-9b39-48fc-9315-28770987915a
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-647f9b2a-9b39-48fc-9315-28770987915a"}
```
