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
| 1 | `POST /v1/accounts` | 201 | 449 | `qa-1d13062e-a93f-462e-a20b-e53a6872b2e5` |
| 2 | `POST /v1/auth/token` | 200 | 68 | `qa-63030e9b-71e7-4975-9076-18bcd362d881` |
| 3 | `GET /v1/accounts/me` | 200 | 46 | `qa-438b0903-5317-47d2-adfa-fbf6d3143f07` |
| 4 | `DELETE /v1/accounts/me` | 204 | 63 | `qa-6f247e4f-687f-46ca-9045-441b648a7b47` |
| 5 | `POST /v1/auth/token` | 401 | 16 | `qa-a70d52a4-4aea-47f2-9bfb-285bb61431f8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1d13062e-a93f-462e-a20b-e53a6872b2e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d13062e-a93f-462e-a20b-e53a6872b2e5
Content-Type: application/json

--- request body ---
{"handle":"qa-3479c8e75a28","displayName":"QA 3479c8e75a28","password":"****","region":"us"}

--- response: 201 in 449 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d13062e-a93f-462e-a20b-e53a6872b2e5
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
Location: /v1/accounts/qa-3479c8e75a28
X-Served-Region: us
Content-Length: 181

{"id":"acc_fa655ad9-e9f5-4808-bfc6-260da38bb8f2","handle":"qa-3479c8e75a28","displayName":"QA 3479c8e75a28","region":"us","role":"user","createdAt":"2026-12-07T11:44:49.871186586Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-63030e9b-71e7-4975-9076-18bcd362d881

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63030e9b-71e7-4975-9076-18bcd362d881
Content-Type: application/json

--- request body ---
{"handle":"qa-3479c8e75a28","password":"****"}

--- response: 200 in 68 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-63030e9b-71e7-4975-9076-18bcd362d881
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fa655ad9-e9f5-4808-bfc6-260da38bb8f2"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-438b0903-5317-47d2-adfa-fbf6d3143f07

--- request headers ---
Accept: application/json
X-Edge-Region: in
X-Correlation-Id: qa-438b0903-5317-47d2-adfa-fbf6d3143f07
Content-Type: application/json

--- response: 200 in 46 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-438b0903-5317-47d2-adfa-fbf6d3143f07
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

{"id":"acc_fa655ad9-e9f5-4808-bfc6-260da38bb8f2","handle":"qa-3479c8e75a28","displayName":"QA 3479c8e75a28","region":"us","role":"user","createdAt":"2026-12-07T11:44:49.871186586Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6f247e4f-687f-46ca-9045-441b648a7b47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f247e4f-687f-46ca-9045-441b648a7b47
Content-Type: application/json

--- response: 204 in 63 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6f247e4f-687f-46ca-9045-441b648a7b47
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
correlation: qa-a70d52a4-4aea-47f2-9bfb-285bb61431f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a70d52a4-4aea-47f2-9bfb-285bb61431f8
Content-Type: application/json

--- request body ---
{"handle":"qa-3479c8e75a28","password":"****"}

--- response: 401 in 16 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a70d52a4-4aea-47f2-9bfb-285bb61431f8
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a70d52a4-4aea-47f2-9bfb-285bb61431f8"}
```
