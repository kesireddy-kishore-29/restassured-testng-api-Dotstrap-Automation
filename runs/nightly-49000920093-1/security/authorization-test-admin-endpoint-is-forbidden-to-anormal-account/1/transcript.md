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
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-7081ca50-b0e2-403d-a3f1-825ee730af5a` |
| 2 | `POST /v1/auth/token` | 200 | 23 | `qa-f974f6ce-3489-4e57-a3bc-ecbe99954fff` |
| 3 | `GET /v1/admin/stats` | 403 | 49 | `qa-5b52d261-49a8-473c-9fda-7a59487ade61` |
| 4 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-3884f3b3-dd6a-4161-b5f1-638bb765c2eb` |
| 5 | `POST /v1/auth/token` | 401 | 7 | `qa-30ee1bfb-496a-4b96-9399-c979c5331286` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7081ca50-b0e2-403d-a3f1-825ee730af5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7081ca50-b0e2-403d-a3f1-825ee730af5a
Content-Type: application/json

--- request body ---
{"handle":"qa-01ee559c989b","displayName":"QA 01ee559c989b","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-7081ca50-b0e2-403d-a3f1-825ee730af5a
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
Location: /v1/accounts/qa-01ee559c989b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6e5913da-f508-48b6-a091-e4fd0ab05fac","handle":"qa-01ee559c989b","displayName":"QA 01ee559c989b","region":"eu","role":"user","createdAt":"2026-12-12T17:00:05.316534541Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-f974f6ce-3489-4e57-a3bc-ecbe99954fff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f974f6ce-3489-4e57-a3bc-ecbe99954fff
Content-Type: application/json

--- request body ---
{"handle":"qa-01ee559c989b","password":"****"}

--- response: 200 in 23 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/json
X-Correlation-Id: qa-f974f6ce-3489-4e57-a3bc-ecbe99954fff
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6e5913da-f508-48b6-a091-e4fd0ab05fac"}
```

## 3. GET /v1/admin/stats

```text
#3 GET http://localhost:7070/v1/admin/stats
correlation: qa-5b52d261-49a8-473c-9fda-7a59487ade61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b52d261-49a8-473c-9fda-7a59487ade61
Content-Type: application/json

--- response: 403 in 49 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5b52d261-49a8-473c-9fda-7a59487ade61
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-5b52d261-49a8-473c-9fda-7a59487ade61"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3884f3b3-dd6a-4161-b5f1-638bb765c2eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3884f3b3-dd6a-4161-b5f1-638bb765c2eb
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3884f3b3-dd6a-4161-b5f1-638bb765c2eb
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
correlation: qa-30ee1bfb-496a-4b96-9399-c979c5331286

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30ee1bfb-496a-4b96-9399-c979c5331286
Content-Type: application/json

--- request body ---
{"handle":"qa-01ee559c989b","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:05 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-30ee1bfb-496a-4b96-9399-c979c5331286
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-30ee1bfb-496a-4b96-9399-c979c5331286"}
```
