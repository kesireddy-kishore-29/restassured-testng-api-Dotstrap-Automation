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
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-752299f3-f841-4e12-a75c-98b2cc420511` |
| 2 | `POST /v1/auth/token` | 200 | 37 | `qa-23e74068-3c02-44d1-9fa9-eb534718a2d5` |
| 3 | `GET /v1/admin/stats` | 403 | 24 | `qa-9bedeffe-2739-4122-8e10-cc8d0d92286c` |
| 4 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-06380518-6ab2-4348-a308-377944337857` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-e70e9cb8-10f2-4cd2-bd34-d03af1efc786` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-752299f3-f841-4e12-a75c-98b2cc420511

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-752299f3-f841-4e12-a75c-98b2cc420511
Content-Type: application/json

--- request body ---
{"handle":"qa-0bc3933688b4","displayName":"QA 0bc3933688b4","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-752299f3-f841-4e12-a75c-98b2cc420511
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
Location: /v1/accounts/qa-0bc3933688b4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1c63e2d8-015b-4482-9d61-6eb6bf788f59","handle":"qa-0bc3933688b4","displayName":"QA 0bc3933688b4","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.878070388Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-23e74068-3c02-44d1-9fa9-eb534718a2d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23e74068-3c02-44d1-9fa9-eb534718a2d5
Content-Type: application/json

--- request body ---
{"handle":"qa-0bc3933688b4","password":"****"}

--- response: 200 in 37 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-23e74068-3c02-44d1-9fa9-eb534718a2d5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1c63e2d8-015b-4482-9d61-6eb6bf788f59"}
```

## 3. GET /v1/admin/stats

```text
#3 GET http://localhost:7070/v1/admin/stats
correlation: qa-9bedeffe-2739-4122-8e10-cc8d0d92286c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9bedeffe-2739-4122-8e10-cc8d0d92286c
Content-Type: application/json

--- response: 403 in 24 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9bedeffe-2739-4122-8e10-cc8d0d92286c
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-9bedeffe-2739-4122-8e10-cc8d0d92286c"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-06380518-6ab2-4348-a308-377944337857

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06380518-6ab2-4348-a308-377944337857
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-06380518-6ab2-4348-a308-377944337857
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
correlation: qa-e70e9cb8-10f2-4cd2-bd34-d03af1efc786

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e70e9cb8-10f2-4cd2-bd34-d03af1efc786
Content-Type: application/json

--- request body ---
{"handle":"qa-0bc3933688b4","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e70e9cb8-10f2-4cd2-bd34-d03af1efc786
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e70e9cb8-10f2-4cd2-bd34-d03af1efc786"}
```
