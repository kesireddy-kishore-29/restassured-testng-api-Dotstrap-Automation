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
| 1 | `POST /v1/accounts` | 201 | 445 | `qa-7ab1109b-f856-4ecd-b1fa-2d7556027019` |
| 2 | `POST /v1/auth/token` | 200 | 47 | `qa-85901f13-9f20-44d6-9f3d-ce478b43c553` |
| 3 | `GET /v1/admin/stats` | 403 | 52 | `qa-6e9e9571-06cb-4551-a22d-ae43417026c0` |
| 4 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-46ccfd79-2e38-4a45-b0e2-cf9761862445` |
| 5 | `POST /v1/auth/token` | 401 | 5 | `qa-c8a98e7e-8371-41b5-9486-ee059804c571` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7ab1109b-f856-4ecd-b1fa-2d7556027019

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ab1109b-f856-4ecd-b1fa-2d7556027019
Content-Type: application/json

--- request body ---
{"handle":"qa-5fc808ac6512","displayName":"QA 5fc808ac6512","password":"****","region":"eu"}

--- response: 201 in 445 ms ---
Date: Fri, 25 Dec 2026 09:11:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ab1109b-f856-4ecd-b1fa-2d7556027019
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
Location: /v1/accounts/qa-5fc808ac6512
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1ff74c94-8a76-403e-a802-3eaf17ed979d","handle":"qa-5fc808ac6512","displayName":"QA 5fc808ac6512","region":"eu","role":"user","createdAt":"2026-12-25T09:11:18.471805595Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-85901f13-9f20-44d6-9f3d-ce478b43c553

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85901f13-9f20-44d6-9f3d-ce478b43c553
Content-Type: application/json

--- request body ---
{"handle":"qa-5fc808ac6512","password":"****"}

--- response: 200 in 47 ms ---
Date: Fri, 25 Dec 2026 09:11:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-85901f13-9f20-44d6-9f3d-ce478b43c553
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1ff74c94-8a76-403e-a802-3eaf17ed979d"}
```

## 3. GET /v1/admin/stats

```text
#3 GET http://localhost:7070/v1/admin/stats
correlation: qa-6e9e9571-06cb-4551-a22d-ae43417026c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e9e9571-06cb-4551-a22d-ae43417026c0
Content-Type: application/json

--- response: 403 in 52 ms ---
Date: Fri, 25 Dec 2026 09:11:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6e9e9571-06cb-4551-a22d-ae43417026c0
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-6e9e9571-06cb-4551-a22d-ae43417026c0"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-46ccfd79-2e38-4a45-b0e2-cf9761862445

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46ccfd79-2e38-4a45-b0e2-cf9761862445
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 25 Dec 2026 09:11:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-46ccfd79-2e38-4a45-b0e2-cf9761862445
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
correlation: qa-c8a98e7e-8371-41b5-9486-ee059804c571

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8a98e7e-8371-41b5-9486-ee059804c571
Content-Type: application/json

--- request body ---
{"handle":"qa-5fc808ac6512","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c8a98e7e-8371-41b5-9486-ee059804c571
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c8a98e7e-8371-41b5-9486-ee059804c571"}
```
