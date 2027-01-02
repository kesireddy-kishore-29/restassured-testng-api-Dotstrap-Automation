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
| 1 | `POST /v1/accounts` | 201 | 337 | `qa-a103e893-c9d3-41ca-8cab-484d611333bb` |
| 2 | `POST /v1/auth/token` | 200 | 58 | `qa-74d05e0a-390e-41a4-b890-f906c6375a7a` |
| 3 | `GET /v1/accounts/me` | 200 | 36 | `qa-771d638a-e17d-4976-bdff-ba1ca5725aa8` |
| 4 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-edc1c02c-ebad-42b2-9696-2a4da57fa6d6` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-ccd1a7d9-3c5a-4e8c-a5f5-f87653cdb8c3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a103e893-c9d3-41ca-8cab-484d611333bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a103e893-c9d3-41ca-8cab-484d611333bb
Content-Type: application/json

--- request body ---
{"handle":"qa-6c5f0882dbf9","displayName":"QA 6c5f0882dbf9","password":"****","region":"us"}

--- response: 201 in 337 ms ---
Date: Mon, 28 Dec 2026 09:57:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-a103e893-c9d3-41ca-8cab-484d611333bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 11
Location: /v1/accounts/qa-6c5f0882dbf9
X-Served-Region: us
Content-Length: 181

{"id":"acc_98513173-4b26-437d-801a-c906af07bedb","handle":"qa-6c5f0882dbf9","displayName":"QA 6c5f0882dbf9","region":"us","role":"user","createdAt":"2026-12-28T09:57:14.599019837Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-74d05e0a-390e-41a4-b890-f906c6375a7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74d05e0a-390e-41a4-b890-f906c6375a7a
Content-Type: application/json

--- request body ---
{"handle":"qa-6c5f0882dbf9","password":"****"}

--- response: 200 in 58 ms ---
Date: Mon, 28 Dec 2026 09:57:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-74d05e0a-390e-41a4-b890-f906c6375a7a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_98513173-4b26-437d-801a-c906af07bedb"}
```

## 3. GET /v1/accounts/me

```text
#3 GET http://localhost:7070/v1/accounts/me
correlation: qa-771d638a-e17d-4976-bdff-ba1ca5725aa8

--- request headers ---
Accept: application/json
X-Edge-Region: in
X-Correlation-Id: qa-771d638a-e17d-4976-bdff-ba1ca5725aa8
Content-Type: application/json

--- response: 200 in 36 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-771d638a-e17d-4976-bdff-ba1ca5725aa8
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

{"id":"acc_98513173-4b26-437d-801a-c906af07bedb","handle":"qa-6c5f0882dbf9","displayName":"QA 6c5f0882dbf9","region":"us","role":"user","createdAt":"2026-12-28T09:57:14.599019837Z"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-edc1c02c-ebad-42b2-9696-2a4da57fa6d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edc1c02c-ebad-42b2-9696-2a4da57fa6d6
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-edc1c02c-ebad-42b2-9696-2a4da57fa6d6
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
correlation: qa-ccd1a7d9-3c5a-4e8c-a5f5-f87653cdb8c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccd1a7d9-3c5a-4e8c-a5f5-f87653cdb8c3
Content-Type: application/json

--- request body ---
{"handle":"qa-6c5f0882dbf9","password":"****"}

--- response: 401 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ccd1a7d9-3c5a-4e8c-a5f5-f87653cdb8c3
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ccd1a7d9-3c5a-4e8c-a5f5-f87653cdb8c3"}
```
