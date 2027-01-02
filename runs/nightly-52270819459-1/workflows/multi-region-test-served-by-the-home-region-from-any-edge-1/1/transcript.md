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
| 1 | `POST /v1/accounts` | 201 | 338 | `qa-8700ac30-e5de-45dd-ac91-9dca837ccd7c` |
| 2 | `POST /v1/auth/token` | 200 | 23 | `qa-2e73f409-3390-42c4-85c7-743fcd56ec13` |
| 3 | `GET /v1/accounts/me` | 200 | 35 | `qa-ff0b63bb-0c1a-4e54-8450-a4b9fe96d5f0` |
| 4 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-72ddde23-a37b-4421-bf4e-7ad2444c99cd` |
| 5 | `POST /v1/auth/token` | 401 | 23 | `qa-45ef2fed-e59e-4db9-ac2b-4501aa2050ef` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8700ac30-e5de-45dd-ac91-9dca837ccd7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8700ac30-e5de-45dd-ac91-9dca837ccd7c
Content-Type: application/json

--- request body ---
{"handle":"qa-1717a633bda7","displayName":"QA 1717a633bda7","password":"****","region":"eu"}

--- response: 201 in 338 ms ---
Date: Mon, 28 Dec 2026 09:57:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-8700ac30-e5de-45dd-ac91-9dca837ccd7c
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
Location: /v1/accounts/qa-1717a633bda7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e2568fd3-7145-46b4-bee5-410ef946f07a","handle":"qa-1717a633bda7","displayName":"QA 1717a633bda7","region":"eu","role":"user","createdAt":"2026-12-28T09:57:14.598789505Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-2e73f409-3390-42c4-85c7-743fcd56ec13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e73f409-3390-42c4-85c7-743fcd56ec13
Content-Type: application/json

--- request body ---
{"handle":"qa-1717a633bda7","password":"****"}

--- response: 200 in 23 ms ---
Date: Mon, 28 Dec 2026 09:57:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e73f409-3390-42c4-85c7-743fcd56ec13
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e2568fd3-7145-46b4-bee5-410ef946f07a"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-ff0b63bb-0c1a-4e54-8450-a4b9fe96d5f0

--- request headers ---
Accept: application/json
X-Edge-Region: us
X-Correlation-Id: qa-ff0b63bb-0c1a-4e54-8450-a4b9fe96d5f0
Content-Type: application/json

--- response: 200 in 35 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff0b63bb-0c1a-4e54-8450-a4b9fe96d5f0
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

{"id":"acc_e2568fd3-7145-46b4-bee5-410ef946f07a","handle":"qa-1717a633bda7","displayName":"QA 1717a633bda7","region":"eu","role":"user","createdAt":"2026-12-28T09:57:14.598789505Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-72ddde23-a37b-4421-bf4e-7ad2444c99cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72ddde23-a37b-4421-bf4e-7ad2444c99cd
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-72ddde23-a37b-4421-bf4e-7ad2444c99cd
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
correlation: qa-45ef2fed-e59e-4db9-ac2b-4501aa2050ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45ef2fed-e59e-4db9-ac2b-4501aa2050ef
Content-Type: application/json

--- request body ---
{"handle":"qa-1717a633bda7","password":"****"}

--- response: 401 in 23 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-45ef2fed-e59e-4db9-ac2b-4501aa2050ef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-45ef2fed-e59e-4db9-ac2b-4501aa2050ef"}
```
