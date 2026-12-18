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
| 1 | `POST /v1/accounts` | 201 | 427 | `qa-c860e444-b793-4e58-8350-b5fdf0b88e93` |
| 2 | `POST /v1/auth/token` | 200 | 64 | `qa-e07d9579-19b0-4fe3-a060-51df1a2fb2ed` |
| 3 | `GET /v1/accounts/me` | 200 | 60 | `qa-27341d50-a89f-4625-96c3-5b30f472007d` |
| 4 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-0d1fb01d-c5d3-40d5-96d6-7a7e84ece063` |
| 5 | `POST /v1/auth/token` | 401 | 16 | `qa-6715d062-d83d-4420-92bb-89ed25869261` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c860e444-b793-4e58-8350-b5fdf0b88e93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c860e444-b793-4e58-8350-b5fdf0b88e93
Content-Type: application/json

--- request body ---
{"handle":"qa-f493ada02005","displayName":"QA f493ada02005","password":"****","region":"eu"}

--- response: 201 in 427 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-c860e444-b793-4e58-8350-b5fdf0b88e93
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
Location: /v1/accounts/qa-f493ada02005
X-Served-Region: eu
Content-Length: 181

{"id":"acc_10f1b120-e34d-4840-995d-00c4913783c5","handle":"qa-f493ada02005","displayName":"QA f493ada02005","region":"eu","role":"user","createdAt":"2026-12-17T08:35:49.102040320Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e07d9579-19b0-4fe3-a060-51df1a2fb2ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e07d9579-19b0-4fe3-a060-51df1a2fb2ed
Content-Type: application/json

--- request body ---
{"handle":"qa-f493ada02005","password":"****"}

--- response: 200 in 64 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-e07d9579-19b0-4fe3-a060-51df1a2fb2ed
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_10f1b120-e34d-4840-995d-00c4913783c5"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-27341d50-a89f-4625-96c3-5b30f472007d

--- request headers ---
Accept: application/json
X-Edge-Region: us
X-Correlation-Id: qa-27341d50-a89f-4625-96c3-5b30f472007d
Content-Type: application/json

--- response: 200 in 60 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-27341d50-a89f-4625-96c3-5b30f472007d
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

{"id":"acc_10f1b120-e34d-4840-995d-00c4913783c5","handle":"qa-f493ada02005","displayName":"QA f493ada02005","region":"eu","role":"user","createdAt":"2026-12-17T08:35:49.102040320Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0d1fb01d-c5d3-40d5-96d6-7a7e84ece063

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d1fb01d-c5d3-40d5-96d6-7a7e84ece063
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0d1fb01d-c5d3-40d5-96d6-7a7e84ece063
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
correlation: qa-6715d062-d83d-4420-92bb-89ed25869261

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6715d062-d83d-4420-92bb-89ed25869261
Content-Type: application/json

--- request body ---
{"handle":"qa-f493ada02005","password":"****"}

--- response: 401 in 16 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6715d062-d83d-4420-92bb-89ed25869261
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6715d062-d83d-4420-92bb-89ed25869261"}
```
