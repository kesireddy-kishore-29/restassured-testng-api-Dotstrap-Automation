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
| 1 | `POST /v1/accounts` | 201 | 419 | `qa-39495d5d-282c-4e41-98ba-a9785e664e3e` |
| 2 | `POST /v1/auth/token` | 200 | 95 | `qa-c6f03780-d9c2-418f-a529-7d4aa18897cd` |
| 3 | `GET /v1/admin/stats` | 403 | 65 | `qa-416df837-ad04-4f77-83a6-2d0d0a6dad02` |
| 4 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-4c8fb6ed-089a-447c-a5e7-6f14de0b24d5` |
| 5 | `POST /v1/auth/token` | 401 | 5 | `qa-bf9b65a4-1a53-4228-ba6e-ce2a39019385` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-39495d5d-282c-4e41-98ba-a9785e664e3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39495d5d-282c-4e41-98ba-a9785e664e3e
Content-Type: application/json

--- request body ---
{"handle":"qa-1c6b34fb8cc2","displayName":"QA 1c6b34fb8cc2","password":"****","region":"eu"}

--- response: 201 in 419 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-39495d5d-282c-4e41-98ba-a9785e664e3e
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
Location: /v1/accounts/qa-1c6b34fb8cc2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_aa84603a-9397-43e4-8926-543cce629854","handle":"qa-1c6b34fb8cc2","displayName":"QA 1c6b34fb8cc2","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.478763353Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-c6f03780-d9c2-418f-a529-7d4aa18897cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6f03780-d9c2-418f-a529-7d4aa18897cd
Content-Type: application/json

--- request body ---
{"handle":"qa-1c6b34fb8cc2","password":"****"}

--- response: 200 in 95 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6f03780-d9c2-418f-a529-7d4aa18897cd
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_aa84603a-9397-43e4-8926-543cce629854"}
```

## 3. GET /v1/admin/stats

```text
#3 GET http://localhost:7070/v1/admin/stats
correlation: qa-416df837-ad04-4f77-83a6-2d0d0a6dad02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-416df837-ad04-4f77-83a6-2d0d0a6dad02
Content-Type: application/json

--- response: 403 in 65 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-416df837-ad04-4f77-83a6-2d0d0a6dad02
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-416df837-ad04-4f77-83a6-2d0d0a6dad02"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4c8fb6ed-089a-447c-a5e7-6f14de0b24d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c8fb6ed-089a-447c-a5e7-6f14de0b24d5
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4c8fb6ed-089a-447c-a5e7-6f14de0b24d5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-bf9b65a4-1a53-4228-ba6e-ce2a39019385

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf9b65a4-1a53-4228-ba6e-ce2a39019385
Content-Type: application/json

--- request body ---
{"handle":"qa-1c6b34fb8cc2","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bf9b65a4-1a53-4228-ba6e-ce2a39019385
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bf9b65a4-1a53-4228-ba6e-ce2a39019385"}
```
