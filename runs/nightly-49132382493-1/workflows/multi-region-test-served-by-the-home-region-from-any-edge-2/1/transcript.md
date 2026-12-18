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
| 1 | `POST /v1/accounts` | 201 | 413 | `qa-ad3add1d-9961-4952-963b-7459474b79b3` |
| 2 | `POST /v1/auth/token` | 200 | 54 | `qa-f8a1d5fe-86d6-4c09-a9f2-7f085a694992` |
| 3 | `GET /v1/accounts/me` | 200 | 41 | `qa-0d46889d-c763-4b69-a427-f6f39eb567ff` |
| 4 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-6e6d5390-8a71-458a-abdc-07dbcb0b5c71` |
| 5 | `POST /v1/auth/token` | 401 | 10 | `qa-54c28033-12c9-4e8b-a5f6-4a829c20b27a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ad3add1d-9961-4952-963b-7459474b79b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad3add1d-9961-4952-963b-7459474b79b3
Content-Type: application/json

--- request body ---
{"handle":"qa-586721269724","displayName":"QA 586721269724","password":"****","region":"us"}

--- response: 201 in 413 ms ---
Date: Sun, 13 Dec 2026 16:11:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad3add1d-9961-4952-963b-7459474b79b3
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
Location: /v1/accounts/qa-586721269724
X-Served-Region: us
Content-Length: 181

{"id":"acc_b51891d9-13a0-430e-814f-7725b925e74a","handle":"qa-586721269724","displayName":"QA 586721269724","region":"us","role":"user","createdAt":"2026-12-13T16:11:29.958450150Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-f8a1d5fe-86d6-4c09-a9f2-7f085a694992

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8a1d5fe-86d6-4c09-a9f2-7f085a694992
Content-Type: application/json

--- request body ---
{"handle":"qa-586721269724","password":"****"}

--- response: 200 in 54 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-f8a1d5fe-86d6-4c09-a9f2-7f085a694992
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b51891d9-13a0-430e-814f-7725b925e74a"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-0d46889d-c763-4b69-a427-f6f39eb567ff

--- request headers ---
Accept: application/json
X-Edge-Region: in
X-Correlation-Id: qa-0d46889d-c763-4b69-a427-f6f39eb567ff
Content-Type: application/json

--- response: 200 in 41 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d46889d-c763-4b69-a427-f6f39eb567ff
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

{"id":"acc_b51891d9-13a0-430e-814f-7725b925e74a","handle":"qa-586721269724","displayName":"QA 586721269724","region":"us","role":"user","createdAt":"2026-12-13T16:11:29.958450150Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6e6d5390-8a71-458a-abdc-07dbcb0b5c71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e6d5390-8a71-458a-abdc-07dbcb0b5c71
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6e6d5390-8a71-458a-abdc-07dbcb0b5c71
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
correlation: qa-54c28033-12c9-4e8b-a5f6-4a829c20b27a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54c28033-12c9-4e8b-a5f6-4a829c20b27a
Content-Type: application/json

--- request body ---
{"handle":"qa-586721269724","password":"****"}

--- response: 401 in 10 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-54c28033-12c9-4e8b-a5f6-4a829c20b27a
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-54c28033-12c9-4e8b-a5f6-4a829c20b27a"}
```
