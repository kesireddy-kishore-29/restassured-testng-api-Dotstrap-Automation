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
| 1 | `POST /v1/accounts` | 201 | 395 | `qa-33413cf0-85be-42c5-9229-a4a3254824a5` |
| 2 | `POST /v1/auth/token` | 200 | 31 | `qa-08ecf66b-8220-429e-b509-650f569947c3` |
| 3 | `GET /v1/accounts/me` | 200 | 54 | `qa-10ae04c1-5b4d-4007-a2da-c0c3c3608087` |
| 4 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-6b107b37-e27c-4640-9237-3bd7d8bc7fc8` |
| 5 | `POST /v1/auth/token` | 401 | 15 | `qa-335681c7-d9e4-46fb-89db-c2ce47b5e892` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-33413cf0-85be-42c5-9229-a4a3254824a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33413cf0-85be-42c5-9229-a4a3254824a5
Content-Type: application/json

--- request body ---
{"handle":"qa-fac139783c06","displayName":"QA fac139783c06","password":"****","region":"eu"}

--- response: 201 in 395 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-33413cf0-85be-42c5-9229-a4a3254824a5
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
Location: /v1/accounts/qa-fac139783c06
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2333f3bb-89d2-43c9-a122-131e4117520c","handle":"qa-fac139783c06","displayName":"QA fac139783c06","region":"eu","role":"user","createdAt":"2026-12-15T21:50:30.508742591Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-08ecf66b-8220-429e-b509-650f569947c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08ecf66b-8220-429e-b509-650f569947c3
Content-Type: application/json

--- request body ---
{"handle":"qa-fac139783c06","password":"****"}

--- response: 200 in 31 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-08ecf66b-8220-429e-b509-650f569947c3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2333f3bb-89d2-43c9-a122-131e4117520c"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-10ae04c1-5b4d-4007-a2da-c0c3c3608087

--- request headers ---
Accept: application/json
X-Edge-Region: us
X-Correlation-Id: qa-10ae04c1-5b4d-4007-a2da-c0c3c3608087
Content-Type: application/json

--- response: 200 in 54 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-10ae04c1-5b4d-4007-a2da-c0c3c3608087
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

{"id":"acc_2333f3bb-89d2-43c9-a122-131e4117520c","handle":"qa-fac139783c06","displayName":"QA fac139783c06","region":"eu","role":"user","createdAt":"2026-12-15T21:50:30.508742591Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6b107b37-e27c-4640-9237-3bd7d8bc7fc8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b107b37-e27c-4640-9237-3bd7d8bc7fc8
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Tue, 15 Dec 2026 21:50:30 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6b107b37-e27c-4640-9237-3bd7d8bc7fc8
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
correlation: qa-335681c7-d9e4-46fb-89db-c2ce47b5e892

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-335681c7-d9e4-46fb-89db-c2ce47b5e892
Content-Type: application/json

--- request body ---
{"handle":"qa-fac139783c06","password":"****"}

--- response: 401 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-335681c7-d9e4-46fb-89db-c2ce47b5e892
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-335681c7-d9e4-46fb-89db-c2ce47b5e892"}
```
