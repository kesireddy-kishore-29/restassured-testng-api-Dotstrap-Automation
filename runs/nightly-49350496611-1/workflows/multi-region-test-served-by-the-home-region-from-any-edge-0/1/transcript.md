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
| 1 | `POST /v1/accounts` | 201 | 415 | `qa-6e05fcd8-ac27-4ff8-a83d-8af9d9c28e31` |
| 2 | `POST /v1/auth/token` | 200 | 39 | `qa-260dfbf2-d692-4d2f-affe-4a40330923c6` |
| 3 | `GET /v1/accounts/me` | 200 | 45 | `qa-de99eb8e-9cf2-45c0-ab20-814e506c5f93` |
| 4 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-fa67c4ba-ca91-4aa2-b60a-746da0a84c98` |
| 5 | `POST /v1/auth/token` | 401 | 8 | `qa-db061602-b74f-49dd-b80a-a1296c3c7e86` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-6e05fcd8-ac27-4ff8-a83d-8af9d9c28e31

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e05fcd8-ac27-4ff8-a83d-8af9d9c28e31
Content-Type: application/json

--- request body ---
{"handle":"qa-59c314138417","displayName":"QA 59c314138417","password":"****","region":"in"}

--- response: 201 in 415 ms ---
Date: Mon, 14 Dec 2026 17:40:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e05fcd8-ac27-4ff8-a83d-8af9d9c28e31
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
Location: /v1/accounts/qa-59c314138417
X-Served-Region: in
Content-Length: 181

{"id":"acc_68033690-0ebd-4621-87c3-a1850672d54c","handle":"qa-59c314138417","displayName":"QA 59c314138417","region":"in","role":"user","createdAt":"2026-12-14T17:40:26.951304161Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-260dfbf2-d692-4d2f-affe-4a40330923c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-260dfbf2-d692-4d2f-affe-4a40330923c6
Content-Type: application/json

--- request body ---
{"handle":"qa-59c314138417","password":"****"}

--- response: 200 in 39 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-260dfbf2-d692-4d2f-affe-4a40330923c6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_68033690-0ebd-4621-87c3-a1850672d54c"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-de99eb8e-9cf2-45c0-ab20-814e506c5f93

--- request headers ---
Accept: application/json
X-Edge-Region: eu
X-Correlation-Id: qa-de99eb8e-9cf2-45c0-ab20-814e506c5f93
Content-Type: application/json

--- response: 200 in 45 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-de99eb8e-9cf2-45c0-ab20-814e506c5f93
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

{"id":"acc_68033690-0ebd-4621-87c3-a1850672d54c","handle":"qa-59c314138417","displayName":"QA 59c314138417","region":"in","role":"user","createdAt":"2026-12-14T17:40:26.951304161Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fa67c4ba-ca91-4aa2-b60a-746da0a84c98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa67c4ba-ca91-4aa2-b60a-746da0a84c98
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fa67c4ba-ca91-4aa2-b60a-746da0a84c98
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
correlation: qa-db061602-b74f-49dd-b80a-a1296c3c7e86

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db061602-b74f-49dd-b80a-a1296c3c7e86
Content-Type: application/json

--- request body ---
{"handle":"qa-59c314138417","password":"****"}

--- response: 401 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-db061602-b74f-49dd-b80a-a1296c3c7e86
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-db061602-b74f-49dd-b80a-a1296c3c7e86"}
```
