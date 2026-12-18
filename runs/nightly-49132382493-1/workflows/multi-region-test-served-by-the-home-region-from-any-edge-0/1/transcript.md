# Transcript: Requests are served by the home region, whichever edge they arrive at [IN, eu]

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiRegionTest#servedByTheHomeRegionFromAnyEdge[0]` |
| Features | FEAT-REGION-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 411 | `qa-d5b9b656-feee-463e-8966-87c45f5b0966` |
| 2 | `POST /v1/auth/token` | 200 | 42 | `qa-e55ff3b1-1036-4f59-b4fa-5321a66715e4` |
| 3 | `GET /v1/accounts/me` | 200 | 43 | `qa-68d27593-76ed-4e72-8781-7953bfc464fd` |
| 4 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-a56cd045-b458-41eb-914b-e9f0469ee8b1` |
| 5 | `POST /v1/auth/token` | 401 | 13 | `qa-d1fa1765-bfb3-42fc-812d-e60fe82d3c82` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d5b9b656-feee-463e-8966-87c45f5b0966

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5b9b656-feee-463e-8966-87c45f5b0966
Content-Type: application/json

--- request body ---
{"handle":"qa-a1690a54d429","displayName":"QA a1690a54d429","password":"****","region":"in"}

--- response: 201 in 411 ms ---
Date: Sun, 13 Dec 2026 16:11:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5b9b656-feee-463e-8966-87c45f5b0966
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
Location: /v1/accounts/qa-a1690a54d429
X-Served-Region: in
Content-Length: 181

{"id":"acc_c268d9ca-3e75-4e1b-b43e-26591b1fa1eb","handle":"qa-a1690a54d429","displayName":"QA a1690a54d429","region":"in","role":"user","createdAt":"2026-12-13T16:11:29.953671437Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e55ff3b1-1036-4f59-b4fa-5321a66715e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e55ff3b1-1036-4f59-b4fa-5321a66715e4
Content-Type: application/json

--- request body ---
{"handle":"qa-a1690a54d429","password":"****"}

--- response: 200 in 42 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-e55ff3b1-1036-4f59-b4fa-5321a66715e4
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c268d9ca-3e75-4e1b-b43e-26591b1fa1eb"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-68d27593-76ed-4e72-8781-7953bfc464fd

--- request headers ---
Accept: application/json
X-Edge-Region: eu
X-Correlation-Id: qa-68d27593-76ed-4e72-8781-7953bfc464fd
Content-Type: application/json

--- response: 200 in 43 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-68d27593-76ed-4e72-8781-7953bfc464fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
X-Edge-Region: eu
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: in
Content-Length: 181

{"id":"acc_c268d9ca-3e75-4e1b-b43e-26591b1fa1eb","handle":"qa-a1690a54d429","displayName":"QA a1690a54d429","region":"in","role":"user","createdAt":"2026-12-13T16:11:29.953671437Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a56cd045-b458-41eb-914b-e9f0469ee8b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a56cd045-b458-41eb-914b-e9f0469ee8b1
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a56cd045-b458-41eb-914b-e9f0469ee8b1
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
X-Served-Region: in
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-d1fa1765-bfb3-42fc-812d-e60fe82d3c82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1fa1765-bfb3-42fc-812d-e60fe82d3c82
Content-Type: application/json

--- request body ---
{"handle":"qa-a1690a54d429","password":"****"}

--- response: 401 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d1fa1765-bfb3-42fc-812d-e60fe82d3c82
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d1fa1765-bfb3-42fc-812d-e60fe82d3c82"}
```
