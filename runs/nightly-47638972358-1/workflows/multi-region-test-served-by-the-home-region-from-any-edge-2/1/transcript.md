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
| 1 | `POST /v1/accounts` | 201 | 375 | `qa-58e76c9d-5421-40aa-9722-affa04c1be6c` |
| 2 | `POST /v1/auth/token` | 200 | 38 | `qa-b20db167-5185-4a64-be98-2cd53a8dad1b` |
| 3 | `GET /v1/accounts/me` | 200 | 51 | `qa-fdb2a2bb-a1f2-422d-a579-a136c8b1d0d5` |
| 4 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-0c37432b-d910-4a6b-b60d-3ba718456fd2` |
| 5 | `POST /v1/auth/token` | 401 | 14 | `qa-b2a057ac-5365-42cb-a285-9cdd9a9a3fcf` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-58e76c9d-5421-40aa-9722-affa04c1be6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58e76c9d-5421-40aa-9722-affa04c1be6c
Content-Type: application/json

--- request body ---
{"handle":"qa-2f05ce36cd1e","displayName":"QA 2f05ce36cd1e","password":"****","region":"us"}

--- response: 201 in 375 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-58e76c9d-5421-40aa-9722-affa04c1be6c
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
Location: /v1/accounts/qa-2f05ce36cd1e
X-Served-Region: us
Content-Length: 181

{"id":"acc_c1e64aa1-3e66-4113-ac4b-9bbfd1375802","handle":"qa-2f05ce36cd1e","displayName":"QA 2f05ce36cd1e","region":"us","role":"user","createdAt":"2026-12-06T10:32:55.613725372Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-b20db167-5185-4a64-be98-2cd53a8dad1b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b20db167-5185-4a64-be98-2cd53a8dad1b
Content-Type: application/json

--- request body ---
{"handle":"qa-2f05ce36cd1e","password":"****"}

--- response: 200 in 38 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-b20db167-5185-4a64-be98-2cd53a8dad1b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c1e64aa1-3e66-4113-ac4b-9bbfd1375802"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-fdb2a2bb-a1f2-422d-a579-a136c8b1d0d5

--- request headers ---
Accept: application/json
X-Edge-Region: in
X-Correlation-Id: qa-fdb2a2bb-a1f2-422d-a579-a136c8b1d0d5
Content-Type: application/json

--- response: 200 in 51 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-fdb2a2bb-a1f2-422d-a579-a136c8b1d0d5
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

{"id":"acc_c1e64aa1-3e66-4113-ac4b-9bbfd1375802","handle":"qa-2f05ce36cd1e","displayName":"QA 2f05ce36cd1e","region":"us","role":"user","createdAt":"2026-12-06T10:32:55.613725372Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0c37432b-d910-4a6b-b60d-3ba718456fd2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c37432b-d910-4a6b-b60d-3ba718456fd2
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0c37432b-d910-4a6b-b60d-3ba718456fd2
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
correlation: qa-b2a057ac-5365-42cb-a285-9cdd9a9a3fcf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2a057ac-5365-42cb-a285-9cdd9a9a3fcf
Content-Type: application/json

--- request body ---
{"handle":"qa-2f05ce36cd1e","password":"****"}

--- response: 401 in 14 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b2a057ac-5365-42cb-a285-9cdd9a9a3fcf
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b2a057ac-5365-42cb-a285-9cdd9a9a3fcf"}
```
