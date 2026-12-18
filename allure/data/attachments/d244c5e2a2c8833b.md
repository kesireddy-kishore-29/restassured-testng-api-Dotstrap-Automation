# Transcript: Requests are served by the home region, whichever edge they arrive at [US, in]

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#servedByTheHomeRegionFromAnyEdge[2]` |
| Features | FEAT-REGION-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 306 | `qa-7e3efc28-201c-4ccc-8daf-bdda60fdba5e` |
| 2 | `POST /v1/auth/token` | 200 | 53 | `qa-589f573f-3137-493b-b2a1-dda7bdfb1bf4` |
| 3 | `GET /v1/accounts/me` | 200 | 88 | `qa-928f973d-6ceb-4ab8-80bd-8246ac0f66de` |
| 4 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-45979022-fa6d-4aab-b3b6-99eb3795e9d6` |
| 5 | `POST /v1/auth/token` | 401 | 16 | `qa-9cc6fab4-7a87-4584-9a24-106b399a31ae` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7e3efc28-201c-4ccc-8daf-bdda60fdba5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e3efc28-201c-4ccc-8daf-bdda60fdba5e
Content-Type: application/json

--- request body ---
{"handle":"qa-64210397e6a2","displayName":"QA 64210397e6a2","password":"****","region":"us"}

--- response: 201 in 306 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e3efc28-201c-4ccc-8daf-bdda60fdba5e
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
Location: /v1/accounts/qa-64210397e6a2
X-Served-Region: us
Content-Length: 181

{"id":"acc_10c35782-75f3-438f-980a-4d3d0dc54108","handle":"qa-64210397e6a2","displayName":"QA 64210397e6a2","region":"us","role":"user","createdAt":"2026-12-18T08:28:07.605972482Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-589f573f-3137-493b-b2a1-dda7bdfb1bf4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-589f573f-3137-493b-b2a1-dda7bdfb1bf4
Content-Type: application/json

--- request body ---
{"handle":"qa-64210397e6a2","password":"****"}

--- response: 200 in 53 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-589f573f-3137-493b-b2a1-dda7bdfb1bf4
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_10c35782-75f3-438f-980a-4d3d0dc54108"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-928f973d-6ceb-4ab8-80bd-8246ac0f66de

--- request headers ---
Accept: application/json
X-Edge-Region: in
X-Correlation-Id: qa-928f973d-6ceb-4ab8-80bd-8246ac0f66de
Content-Type: application/json

--- response: 200 in 88 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-928f973d-6ceb-4ab8-80bd-8246ac0f66de
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
X-Edge-Region: in
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 181

{"id":"acc_10c35782-75f3-438f-980a-4d3d0dc54108","handle":"qa-64210397e6a2","displayName":"QA 64210397e6a2","region":"us","role":"user","createdAt":"2026-12-18T08:28:07.605972482Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-45979022-fa6d-4aab-b3b6-99eb3795e9d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45979022-fa6d-4aab-b3b6-99eb3795e9d6
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-45979022-fa6d-4aab-b3b6-99eb3795e9d6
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
X-Served-Region: us
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-9cc6fab4-7a87-4584-9a24-106b399a31ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cc6fab4-7a87-4584-9a24-106b399a31ae
Content-Type: application/json

--- request body ---
{"handle":"qa-64210397e6a2","password":"****"}

--- response: 401 in 16 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9cc6fab4-7a87-4584-9a24-106b399a31ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9cc6fab4-7a87-4584-9a24-106b399a31ae"}
```
