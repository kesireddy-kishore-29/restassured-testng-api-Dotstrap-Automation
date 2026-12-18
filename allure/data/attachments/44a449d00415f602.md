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
| 1 | `POST /v1/accounts` | 201 | 294 | `qa-1ab7fa3b-063c-4a4a-86b9-5fe5e1a38554` |
| 2 | `POST /v1/auth/token` | 200 | 71 | `qa-a2b2d36c-bcc3-4239-bd3e-64e5c61f257f` |
| 3 | `GET /v1/accounts/me` | 200 | 48 | `qa-fdca16ec-7476-4e39-9f28-bd75f725f60d` |
| 4 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-2d47338a-cbc1-4a72-acfb-b555f96475fa` |
| 5 | `POST /v1/auth/token` | 401 | 12 | `qa-07860384-a537-4d3b-a16f-839b6c59e6e8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1ab7fa3b-063c-4a4a-86b9-5fe5e1a38554

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ab7fa3b-063c-4a4a-86b9-5fe5e1a38554
Content-Type: application/json

--- request body ---
{"handle":"qa-c996a56895a2","displayName":"QA c996a56895a2","password":"****","region":"in"}

--- response: 201 in 294 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ab7fa3b-063c-4a4a-86b9-5fe5e1a38554
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-c996a56895a2
X-Served-Region: in
Content-Length: 181

{"id":"acc_8f0152d7-d19e-4b68-b94e-70ef6b6a0971","handle":"qa-c996a56895a2","displayName":"QA c996a56895a2","region":"in","role":"user","createdAt":"2026-12-18T08:28:07.658121196Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-a2b2d36c-bcc3-4239-bd3e-64e5c61f257f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2b2d36c-bcc3-4239-bd3e-64e5c61f257f
Content-Type: application/json

--- request body ---
{"handle":"qa-c996a56895a2","password":"****"}

--- response: 200 in 71 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2b2d36c-bcc3-4239-bd3e-64e5c61f257f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8f0152d7-d19e-4b68-b94e-70ef6b6a0971"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-fdca16ec-7476-4e39-9f28-bd75f725f60d

--- request headers ---
Accept: application/json
X-Edge-Region: eu
X-Correlation-Id: qa-fdca16ec-7476-4e39-9f28-bd75f725f60d
Content-Type: application/json

--- response: 200 in 48 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-fdca16ec-7476-4e39-9f28-bd75f725f60d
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

{"id":"acc_8f0152d7-d19e-4b68-b94e-70ef6b6a0971","handle":"qa-c996a56895a2","displayName":"QA c996a56895a2","region":"in","role":"user","createdAt":"2026-12-18T08:28:07.658121196Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2d47338a-cbc1-4a72-acfb-b555f96475fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d47338a-cbc1-4a72-acfb-b555f96475fa
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2d47338a-cbc1-4a72-acfb-b555f96475fa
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
correlation: qa-07860384-a537-4d3b-a16f-839b6c59e6e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07860384-a537-4d3b-a16f-839b6c59e6e8
Content-Type: application/json

--- request body ---
{"handle":"qa-c996a56895a2","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-07860384-a537-4d3b-a16f-839b6c59e6e8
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-07860384-a537-4d3b-a16f-839b6c59e6e8"}
```
