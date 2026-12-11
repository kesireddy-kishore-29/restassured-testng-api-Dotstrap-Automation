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
| 1 | `POST /v1/accounts` | 201 | 350 | `qa-513e34c9-2450-43ec-a7a0-79b49807c63e` |
| 2 | `POST /v1/auth/token` | 200 | 39 | `qa-05c050f4-826f-4651-983a-6033561832ce` |
| 3 | `GET /v1/accounts/me` | 200 | 55 | `qa-23dcb21a-15e1-4099-9b96-b63973cfb1c1` |
| 4 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-ed4d29bb-32c3-4640-affe-fe51aa20d37f` |
| 5 | `POST /v1/auth/token` | 401 | 22 | `qa-8fed0868-b1c0-4599-8910-32121e0ed608` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-513e34c9-2450-43ec-a7a0-79b49807c63e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-513e34c9-2450-43ec-a7a0-79b49807c63e
Content-Type: application/json

--- request body ---
{"handle":"qa-b722ffefc793","displayName":"QA b722ffefc793","password":"****","region":"us"}

--- response: 201 in 350 ms ---
Date: Fri, 04 Dec 2026 03:19:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-513e34c9-2450-43ec-a7a0-79b49807c63e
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
Location: /v1/accounts/qa-b722ffefc793
X-Served-Region: us
Content-Length: 181

{"id":"acc_d4ed4d88-4446-4fca-8a27-ec57ef802c8d","handle":"qa-b722ffefc793","displayName":"QA b722ffefc793","region":"us","role":"user","createdAt":"2026-12-04T03:19:43.017579137Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-05c050f4-826f-4651-983a-6033561832ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05c050f4-826f-4651-983a-6033561832ce
Content-Type: application/json

--- request body ---
{"handle":"qa-b722ffefc793","password":"****"}

--- response: 200 in 39 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-05c050f4-826f-4651-983a-6033561832ce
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d4ed4d88-4446-4fca-8a27-ec57ef802c8d"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-23dcb21a-15e1-4099-9b96-b63973cfb1c1

--- request headers ---
Accept: application/json
X-Edge-Region: in
X-Correlation-Id: qa-23dcb21a-15e1-4099-9b96-b63973cfb1c1
Content-Type: application/json

--- response: 200 in 55 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-23dcb21a-15e1-4099-9b96-b63973cfb1c1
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

{"id":"acc_d4ed4d88-4446-4fca-8a27-ec57ef802c8d","handle":"qa-b722ffefc793","displayName":"QA b722ffefc793","region":"us","role":"user","createdAt":"2026-12-04T03:19:43.017579137Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ed4d29bb-32c3-4640-affe-fe51aa20d37f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed4d29bb-32c3-4640-affe-fe51aa20d37f
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ed4d29bb-32c3-4640-affe-fe51aa20d37f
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
correlation: qa-8fed0868-b1c0-4599-8910-32121e0ed608

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fed0868-b1c0-4599-8910-32121e0ed608
Content-Type: application/json

--- request body ---
{"handle":"qa-b722ffefc793","password":"****"}

--- response: 401 in 22 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8fed0868-b1c0-4599-8910-32121e0ed608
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8fed0868-b1c0-4599-8910-32121e0ed608"}
```
