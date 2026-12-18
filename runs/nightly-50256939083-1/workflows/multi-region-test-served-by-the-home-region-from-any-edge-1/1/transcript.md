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
| 1 | `POST /v1/accounts` | 201 | 295 | `qa-cb6e15ba-8bba-4ddf-826a-258749840dbd` |
| 2 | `POST /v1/auth/token` | 200 | 67 | `qa-2438c868-d6c8-4fb5-83bc-eef6ee4f550e` |
| 3 | `GET /v1/accounts/me` | 200 | 32 | `qa-3effa7e0-2f22-481e-945b-7b5b1ad509c7` |
| 4 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-8463d1e8-9b0f-4b1f-a8e1-622a34b1915c` |
| 5 | `POST /v1/auth/token` | 401 | 15 | `qa-72e92a28-0f2f-4850-8c53-4fd119be3e40` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cb6e15ba-8bba-4ddf-826a-258749840dbd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb6e15ba-8bba-4ddf-826a-258749840dbd
Content-Type: application/json

--- request body ---
{"handle":"qa-03748659f01d","displayName":"QA 03748659f01d","password":"****","region":"eu"}

--- response: 201 in 295 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb6e15ba-8bba-4ddf-826a-258749840dbd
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
Location: /v1/accounts/qa-03748659f01d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3772be88-61c8-4a8f-98e2-3e7db2d364bd","handle":"qa-03748659f01d","displayName":"QA 03748659f01d","region":"eu","role":"user","createdAt":"2026-12-18T08:28:07.609663682Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-2438c868-d6c8-4fb5-83bc-eef6ee4f550e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2438c868-d6c8-4fb5-83bc-eef6ee4f550e
Content-Type: application/json

--- request body ---
{"handle":"qa-03748659f01d","password":"****"}

--- response: 200 in 67 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-2438c868-d6c8-4fb5-83bc-eef6ee4f550e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3772be88-61c8-4a8f-98e2-3e7db2d364bd"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-3effa7e0-2f22-481e-945b-7b5b1ad509c7

--- request headers ---
Accept: application/json
X-Edge-Region: us
X-Correlation-Id: qa-3effa7e0-2f22-481e-945b-7b5b1ad509c7
Content-Type: application/json

--- response: 200 in 32 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-3effa7e0-2f22-481e-945b-7b5b1ad509c7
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

{"id":"acc_3772be88-61c8-4a8f-98e2-3e7db2d364bd","handle":"qa-03748659f01d","displayName":"QA 03748659f01d","region":"eu","role":"user","createdAt":"2026-12-18T08:28:07.609663682Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8463d1e8-9b0f-4b1f-a8e1-622a34b1915c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8463d1e8-9b0f-4b1f-a8e1-622a34b1915c
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8463d1e8-9b0f-4b1f-a8e1-622a34b1915c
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
correlation: qa-72e92a28-0f2f-4850-8c53-4fd119be3e40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72e92a28-0f2f-4850-8c53-4fd119be3e40
Content-Type: application/json

--- request body ---
{"handle":"qa-03748659f01d","password":"****"}

--- response: 401 in 15 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-72e92a28-0f2f-4850-8c53-4fd119be3e40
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-72e92a28-0f2f-4850-8c53-4fd119be3e40"}
```
