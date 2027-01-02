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
| 1 | `POST /v1/accounts` | 201 | 392 | `qa-721392ce-c351-4168-8f5d-14f02ff03fff` |
| 2 | `POST /v1/auth/token` | 200 | 93 | `qa-5953e9d9-9b96-4f5b-8a91-ee72b2b5333c` |
| 3 | `GET /v1/accounts/me` | 200 | 36 | `qa-732d8dbf-c185-4495-b3bd-924b98000ef2` |
| 4 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-763f2210-5229-4348-9907-e5fab717059d` |
| 5 | `POST /v1/auth/token` | 401 | 12 | `qa-42a495c8-1453-4efc-a19b-6bb32f0f0c93` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-721392ce-c351-4168-8f5d-14f02ff03fff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-721392ce-c351-4168-8f5d-14f02ff03fff
Content-Type: application/json

--- request body ---
{"handle":"qa-682d3040cc81","displayName":"QA 682d3040cc81","password":"****","region":"in"}

--- response: 201 in 392 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-721392ce-c351-4168-8f5d-14f02ff03fff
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
Location: /v1/accounts/qa-682d3040cc81
X-Served-Region: in
Content-Length: 181

{"id":"acc_9fd85026-3446-42d5-8486-f66710eaa324","handle":"qa-682d3040cc81","displayName":"QA 682d3040cc81","region":"in","role":"user","createdAt":"2026-12-25T09:11:24.373600707Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-5953e9d9-9b96-4f5b-8a91-ee72b2b5333c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5953e9d9-9b96-4f5b-8a91-ee72b2b5333c
Content-Type: application/json

--- request body ---
{"handle":"qa-682d3040cc81","password":"****"}

--- response: 200 in 93 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-5953e9d9-9b96-4f5b-8a91-ee72b2b5333c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9fd85026-3446-42d5-8486-f66710eaa324"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-732d8dbf-c185-4495-b3bd-924b98000ef2

--- request headers ---
Accept: application/json
X-Edge-Region: eu
X-Correlation-Id: qa-732d8dbf-c185-4495-b3bd-924b98000ef2
Content-Type: application/json

--- response: 200 in 36 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-732d8dbf-c185-4495-b3bd-924b98000ef2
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

{"id":"acc_9fd85026-3446-42d5-8486-f66710eaa324","handle":"qa-682d3040cc81","displayName":"QA 682d3040cc81","region":"in","role":"user","createdAt":"2026-12-25T09:11:24.373600707Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-763f2210-5229-4348-9907-e5fab717059d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-763f2210-5229-4348-9907-e5fab717059d
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-763f2210-5229-4348-9907-e5fab717059d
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
correlation: qa-42a495c8-1453-4efc-a19b-6bb32f0f0c93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42a495c8-1453-4efc-a19b-6bb32f0f0c93
Content-Type: application/json

--- request body ---
{"handle":"qa-682d3040cc81","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 25 Dec 2026 09:11:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-42a495c8-1453-4efc-a19b-6bb32f0f0c93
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-42a495c8-1453-4efc-a19b-6bb32f0f0c93"}
```
