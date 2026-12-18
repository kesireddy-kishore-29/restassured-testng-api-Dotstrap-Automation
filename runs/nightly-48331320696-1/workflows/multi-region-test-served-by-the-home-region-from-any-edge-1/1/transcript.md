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
| 1 | `POST /v1/accounts` | 201 | 408 | `qa-a49f9638-03f1-49df-aa59-79e3d9868052` |
| 2 | `POST /v1/auth/token` | 200 | 62 | `qa-d406fc99-2001-4556-94ff-983fd01e77d2` |
| 3 | `GET /v1/accounts/me` | 200 | 48 | `qa-bbcaf75d-3058-465d-92d7-028c0e9c8733` |
| 4 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-2592e4b9-c30e-4caa-9e02-44a8c5e48165` |
| 5 | `POST /v1/auth/token` | 401 | 31 | `qa-174fbb1f-a0a6-4f49-8631-039dd7cdcbae` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a49f9638-03f1-49df-aa59-79e3d9868052

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a49f9638-03f1-49df-aa59-79e3d9868052
Content-Type: application/json

--- request body ---
{"handle":"qa-0a3aac052410","displayName":"QA 0a3aac052410","password":"****","region":"eu"}

--- response: 201 in 408 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-a49f9638-03f1-49df-aa59-79e3d9868052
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
Location: /v1/accounts/qa-0a3aac052410
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0d9468e1-8c56-4d01-8382-9f842c2cd8f6","handle":"qa-0a3aac052410","displayName":"QA 0a3aac052410","region":"eu","role":"user","createdAt":"2026-12-09T15:03:24.306114674Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-d406fc99-2001-4556-94ff-983fd01e77d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d406fc99-2001-4556-94ff-983fd01e77d2
Content-Type: application/json

--- request body ---
{"handle":"qa-0a3aac052410","password":"****"}

--- response: 200 in 62 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-d406fc99-2001-4556-94ff-983fd01e77d2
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0d9468e1-8c56-4d01-8382-9f842c2cd8f6"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-bbcaf75d-3058-465d-92d7-028c0e9c8733

--- request headers ---
Accept: application/json
X-Edge-Region: us
X-Correlation-Id: qa-bbcaf75d-3058-465d-92d7-028c0e9c8733
Content-Type: application/json

--- response: 200 in 48 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-bbcaf75d-3058-465d-92d7-028c0e9c8733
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

{"id":"acc_0d9468e1-8c56-4d01-8382-9f842c2cd8f6","handle":"qa-0a3aac052410","displayName":"QA 0a3aac052410","region":"eu","role":"user","createdAt":"2026-12-09T15:03:24.306114674Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2592e4b9-c30e-4caa-9e02-44a8c5e48165

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2592e4b9-c30e-4caa-9e02-44a8c5e48165
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2592e4b9-c30e-4caa-9e02-44a8c5e48165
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
correlation: qa-174fbb1f-a0a6-4f49-8631-039dd7cdcbae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-174fbb1f-a0a6-4f49-8631-039dd7cdcbae
Content-Type: application/json

--- request body ---
{"handle":"qa-0a3aac052410","password":"****"}

--- response: 401 in 31 ms ---
Date: Wed, 09 Dec 2026 15:03:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-174fbb1f-a0a6-4f49-8631-039dd7cdcbae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-174fbb1f-a0a6-4f49-8631-039dd7cdcbae"}
```
