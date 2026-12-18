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
| 1 | `POST /v1/accounts` | 201 | 459 | `qa-b6d3f2ea-d421-4b0a-ad7e-0d388046ae02` |
| 2 | `POST /v1/auth/token` | 200 | 41 | `qa-5510987d-9d37-44a1-b306-859fcc3000d2` |
| 3 | `GET /v1/accounts/me` | 200 | 65 | `qa-4281f34e-f563-47e0-905c-e8b18b7cd5ab` |
| 4 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-bee502b3-14da-4f78-b709-8b1228b3ac53` |
| 5 | `POST /v1/auth/token` | 401 | 20 | `qa-f5f61429-70d9-45ea-a493-ccd44eafcf6b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b6d3f2ea-d421-4b0a-ad7e-0d388046ae02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6d3f2ea-d421-4b0a-ad7e-0d388046ae02
Content-Type: application/json

--- request body ---
{"handle":"qa-ccf9a7ef447d","displayName":"QA ccf9a7ef447d","password":"****","region":"eu"}

--- response: 201 in 459 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6d3f2ea-d421-4b0a-ad7e-0d388046ae02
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
Location: /v1/accounts/qa-ccf9a7ef447d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b8768290-70e5-4c72-9aac-3a086a5c98a8","handle":"qa-ccf9a7ef447d","displayName":"QA ccf9a7ef447d","region":"eu","role":"user","createdAt":"2026-12-12T17:00:11.856625855Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-5510987d-9d37-44a1-b306-859fcc3000d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5510987d-9d37-44a1-b306-859fcc3000d2
Content-Type: application/json

--- request body ---
{"handle":"qa-ccf9a7ef447d","password":"****"}

--- response: 200 in 41 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-5510987d-9d37-44a1-b306-859fcc3000d2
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b8768290-70e5-4c72-9aac-3a086a5c98a8"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-4281f34e-f563-47e0-905c-e8b18b7cd5ab

--- request headers ---
Accept: application/json
X-Edge-Region: us
X-Correlation-Id: qa-4281f34e-f563-47e0-905c-e8b18b7cd5ab
Content-Type: application/json

--- response: 200 in 65 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-4281f34e-f563-47e0-905c-e8b18b7cd5ab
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

{"id":"acc_b8768290-70e5-4c72-9aac-3a086a5c98a8","handle":"qa-ccf9a7ef447d","displayName":"QA ccf9a7ef447d","region":"eu","role":"user","createdAt":"2026-12-12T17:00:11.856625855Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bee502b3-14da-4f78-b709-8b1228b3ac53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bee502b3-14da-4f78-b709-8b1228b3ac53
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bee502b3-14da-4f78-b709-8b1228b3ac53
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
correlation: qa-f5f61429-70d9-45ea-a493-ccd44eafcf6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5f61429-70d9-45ea-a493-ccd44eafcf6b
Content-Type: application/json

--- request body ---
{"handle":"qa-ccf9a7ef447d","password":"****"}

--- response: 401 in 20 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f5f61429-70d9-45ea-a493-ccd44eafcf6b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f5f61429-70d9-45ea-a493-ccd44eafcf6b"}
```
