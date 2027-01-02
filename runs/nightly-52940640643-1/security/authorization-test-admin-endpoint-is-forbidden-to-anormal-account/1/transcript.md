# Transcript: A normal account cannot use the admin endpoint

| | |
|---|---|
| Test | `com.qaautomation.tests.security.AuthorizationTest#adminEndpointIsForbiddenToANormalAccount` |
| Features | FEAT-SEC-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 341 | `qa-930d0d6d-da53-4505-839f-98d3bea1393f` |
| 2 | `POST /v1/auth/token` | 200 | 33 | `qa-9c33205b-25a4-40d5-880b-9cca3cc243a9` |
| 3 | `GET /v1/admin/stats` | 403 | 60 | `qa-693122f9-fd6a-40cd-ba7c-8c0b8c9b9d9f` |
| 4 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-c191d29d-a601-4832-b2ff-c77ce0e1f331` |
| 5 | `POST /v1/auth/token` | 401 | 12 | `qa-b15b360f-9364-4b31-9b4f-92ec1cf5a192` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-930d0d6d-da53-4505-839f-98d3bea1393f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-930d0d6d-da53-4505-839f-98d3bea1393f
Content-Type: application/json

--- request body ---
{"handle":"qa-f5892d13daf0","displayName":"QA f5892d13daf0","password":"****","region":"eu"}

--- response: 201 in 341 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-930d0d6d-da53-4505-839f-98d3bea1393f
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
Location: /v1/accounts/qa-f5892d13daf0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f5f9643e-3956-4370-9e40-3f34791641c4","handle":"qa-f5892d13daf0","displayName":"QA f5892d13daf0","region":"eu","role":"user","createdAt":"2026-12-31T09:35:24.131910821Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-9c33205b-25a4-40d5-880b-9cca3cc243a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c33205b-25a4-40d5-880b-9cca3cc243a9
Content-Type: application/json

--- request body ---
{"handle":"qa-f5892d13daf0","password":"****"}

--- response: 200 in 33 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c33205b-25a4-40d5-880b-9cca3cc243a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f5f9643e-3956-4370-9e40-3f34791641c4"}
```

## 3. GET /v1/admin/stats

```text
#3 GET http://localhost:7070/v1/admin/stats
correlation: qa-693122f9-fd6a-40cd-ba7c-8c0b8c9b9d9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-693122f9-fd6a-40cd-ba7c-8c0b8c9b9d9f
Content-Type: application/json

--- response: 403 in 60 ms ---
Date: Thu, 31 Dec 2026 09:35:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-693122f9-fd6a-40cd-ba7c-8c0b8c9b9d9f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 59
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 215

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-693122f9-fd6a-40cd-ba7c-8c0b8c9b9d9f"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c191d29d-a601-4832-b2ff-c77ce0e1f331

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c191d29d-a601-4832-b2ff-c77ce0e1f331
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c191d29d-a601-4832-b2ff-c77ce0e1f331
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
correlation: qa-b15b360f-9364-4b31-9b4f-92ec1cf5a192

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b15b360f-9364-4b31-9b4f-92ec1cf5a192
Content-Type: application/json

--- request body ---
{"handle":"qa-f5892d13daf0","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b15b360f-9364-4b31-9b4f-92ec1cf5a192
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b15b360f-9364-4b31-9b4f-92ec1cf5a192"}
```
