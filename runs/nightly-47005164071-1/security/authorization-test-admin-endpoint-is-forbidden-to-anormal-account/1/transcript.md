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
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-9c9b550d-9525-430e-883b-27fd4cc845d0` |
| 2 | `POST /v1/auth/token` | 200 | 33 | `qa-c9eb9318-3a9c-4095-9c56-2e9631bcb7c2` |
| 3 | `GET /v1/admin/stats` | 403 | 17 | `qa-a7fbf742-0171-4e8b-8877-ad74db1aeefe` |
| 4 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-5cc6b4e2-6321-4d79-9238-805153a97603` |
| 5 | `POST /v1/auth/token` | 401 | 13 | `qa-e0233a3a-8a53-48e2-a027-4216f89cde0c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9c9b550d-9525-430e-883b-27fd4cc845d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c9b550d-9525-430e-883b-27fd4cc845d0
Content-Type: application/json

--- request body ---
{"handle":"qa-e589fb0d348c","displayName":"QA e589fb0d348c","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Thu, 03 Dec 2026 00:40:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c9b550d-9525-430e-883b-27fd4cc845d0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-e589fb0d348c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f13cc7ce-5e56-4c01-be11-404fdaa57157","handle":"qa-e589fb0d348c","displayName":"QA e589fb0d348c","region":"eu","role":"user","createdAt":"2026-12-03T00:40:48.673296987Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-c9eb9318-3a9c-4095-9c56-2e9631bcb7c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9eb9318-3a9c-4095-9c56-2e9631bcb7c2
Content-Type: application/json

--- request body ---
{"handle":"qa-e589fb0d348c","password":"****"}

--- response: 200 in 33 ms ---
Date: Thu, 03 Dec 2026 00:40:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9eb9318-3a9c-4095-9c56-2e9631bcb7c2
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f13cc7ce-5e56-4c01-be11-404fdaa57157"}
```

## 3. GET /v1/admin/stats

```text
#3 GET http://localhost:7070/v1/admin/stats
correlation: qa-a7fbf742-0171-4e8b-8877-ad74db1aeefe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7fbf742-0171-4e8b-8877-ad74db1aeefe
Content-Type: application/json

--- response: 403 in 17 ms ---
Date: Thu, 03 Dec 2026 00:40:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a7fbf742-0171-4e8b-8877-ad74db1aeefe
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-a7fbf742-0171-4e8b-8877-ad74db1aeefe"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5cc6b4e2-6321-4d79-9238-805153a97603

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5cc6b4e2-6321-4d79-9238-805153a97603
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5cc6b4e2-6321-4d79-9238-805153a97603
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
correlation: qa-e0233a3a-8a53-48e2-a027-4216f89cde0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0233a3a-8a53-48e2-a027-4216f89cde0c
Content-Type: application/json

--- request body ---
{"handle":"qa-e589fb0d348c","password":"****"}

--- response: 401 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e0233a3a-8a53-48e2-a027-4216f89cde0c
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e0233a3a-8a53-48e2-a027-4216f89cde0c"}
```
