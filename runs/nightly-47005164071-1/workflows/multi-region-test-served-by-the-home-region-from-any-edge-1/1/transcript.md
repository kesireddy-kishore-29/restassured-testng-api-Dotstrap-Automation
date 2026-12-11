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
| 1 | `POST /v1/accounts` | 201 | 355 | `qa-b0a1ae64-4d19-4d43-8cf8-34b02526b5bf` |
| 2 | `POST /v1/auth/token` | 200 | 42 | `qa-c210f979-0226-41ee-bbdd-d3301c8b5756` |
| 3 | `GET /v1/accounts/me` | 200 | 41 | `qa-5417a60e-41e7-4b0a-8132-fe3c49b58a5e` |
| 4 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-f4545782-815f-4f9b-a6a6-708f0bc17460` |
| 5 | `POST /v1/auth/token` | 401 | 12 | `qa-8ac2c27d-4c17-4a29-9694-1ebf3a7c1910` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b0a1ae64-4d19-4d43-8cf8-34b02526b5bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0a1ae64-4d19-4d43-8cf8-34b02526b5bf
Content-Type: application/json

--- request body ---
{"handle":"qa-1436b55310ed","displayName":"QA 1436b55310ed","password":"****","region":"eu"}

--- response: 201 in 355 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-b0a1ae64-4d19-4d43-8cf8-34b02526b5bf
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
Location: /v1/accounts/qa-1436b55310ed
X-Served-Region: eu
Content-Length: 181

{"id":"acc_883b4819-cd01-44d0-a30a-8d445fefb857","handle":"qa-1436b55310ed","displayName":"QA 1436b55310ed","region":"eu","role":"user","createdAt":"2026-12-03T00:40:39.044209232Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-c210f979-0226-41ee-bbdd-d3301c8b5756

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c210f979-0226-41ee-bbdd-d3301c8b5756
Content-Type: application/json

--- request body ---
{"handle":"qa-1436b55310ed","password":"****"}

--- response: 200 in 42 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-c210f979-0226-41ee-bbdd-d3301c8b5756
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_883b4819-cd01-44d0-a30a-8d445fefb857"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-5417a60e-41e7-4b0a-8132-fe3c49b58a5e

--- request headers ---
Accept: application/json
X-Edge-Region: us
X-Correlation-Id: qa-5417a60e-41e7-4b0a-8132-fe3c49b58a5e
Content-Type: application/json

--- response: 200 in 41 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-5417a60e-41e7-4b0a-8132-fe3c49b58a5e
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

{"id":"acc_883b4819-cd01-44d0-a30a-8d445fefb857","handle":"qa-1436b55310ed","displayName":"QA 1436b55310ed","region":"eu","role":"user","createdAt":"2026-12-03T00:40:39.044209232Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f4545782-815f-4f9b-a6a6-708f0bc17460

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4545782-815f-4f9b-a6a6-708f0bc17460
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f4545782-815f-4f9b-a6a6-708f0bc17460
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
correlation: qa-8ac2c27d-4c17-4a29-9694-1ebf3a7c1910

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ac2c27d-4c17-4a29-9694-1ebf3a7c1910
Content-Type: application/json

--- request body ---
{"handle":"qa-1436b55310ed","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8ac2c27d-4c17-4a29-9694-1ebf3a7c1910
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8ac2c27d-4c17-4a29-9694-1ebf3a7c1910"}
```
