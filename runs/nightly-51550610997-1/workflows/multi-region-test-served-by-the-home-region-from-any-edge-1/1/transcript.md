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
| 1 | `POST /v1/accounts` | 201 | 539 | `qa-70931aac-38ed-45aa-8318-657038e8b1d7` |
| 2 | `POST /v1/auth/token` | 200 | 95 | `qa-1df0a8f9-9670-4f93-bd24-8408babc2411` |
| 3 | `GET /v1/accounts/me` | 200 | 60 | `qa-229aa974-db1a-4c23-a4ac-08d624ba3483` |
| 4 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-d1bf5c85-e023-467d-93fa-87868b0c6448` |
| 5 | `POST /v1/auth/token` | 401 | 46 | `qa-0567d12f-3ed8-432a-9c17-58e8e255ae63` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-70931aac-38ed-45aa-8318-657038e8b1d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70931aac-38ed-45aa-8318-657038e8b1d7
Content-Type: application/json

--- request body ---
{"handle":"qa-566ff31dad00","displayName":"QA 566ff31dad00","password":"****","region":"eu"}

--- response: 201 in 539 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-70931aac-38ed-45aa-8318-657038e8b1d7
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
Location: /v1/accounts/qa-566ff31dad00
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1b2413b2-8e00-4a06-8c11-60421babf64b","handle":"qa-566ff31dad00","displayName":"QA 566ff31dad00","region":"eu","role":"user","createdAt":"2026-12-24T08:59:13.476150472Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-1df0a8f9-9670-4f93-bd24-8408babc2411

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1df0a8f9-9670-4f93-bd24-8408babc2411
Content-Type: application/json

--- request body ---
{"handle":"qa-566ff31dad00","password":"****"}

--- response: 200 in 95 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-1df0a8f9-9670-4f93-bd24-8408babc2411
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1b2413b2-8e00-4a06-8c11-60421babf64b"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-229aa974-db1a-4c23-a4ac-08d624ba3483

--- request headers ---
Accept: application/json
X-Edge-Region: us
X-Correlation-Id: qa-229aa974-db1a-4c23-a4ac-08d624ba3483
Content-Type: application/json

--- response: 200 in 60 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-229aa974-db1a-4c23-a4ac-08d624ba3483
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

{"id":"acc_1b2413b2-8e00-4a06-8c11-60421babf64b","handle":"qa-566ff31dad00","displayName":"QA 566ff31dad00","region":"eu","role":"user","createdAt":"2026-12-24T08:59:13.476150472Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d1bf5c85-e023-467d-93fa-87868b0c6448

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1bf5c85-e023-467d-93fa-87868b0c6448
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d1bf5c85-e023-467d-93fa-87868b0c6448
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
correlation: qa-0567d12f-3ed8-432a-9c17-58e8e255ae63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0567d12f-3ed8-432a-9c17-58e8e255ae63
Content-Type: application/json

--- request body ---
{"handle":"qa-566ff31dad00","password":"****"}

--- response: 401 in 46 ms ---
Date: Thu, 24 Dec 2026 08:59:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0567d12f-3ed8-432a-9c17-58e8e255ae63
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0567d12f-3ed8-432a-9c17-58e8e255ae63"}
```
