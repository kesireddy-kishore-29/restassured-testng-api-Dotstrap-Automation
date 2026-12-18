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
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-e6acd02e-80e0-4839-a9cf-8e8aeaf23682` |
| 2 | `POST /v1/auth/token` | 200 | 32 | `qa-fd4b7bad-fed8-4911-b497-9d4f1cc3c112` |
| 3 | `GET /v1/admin/stats` | 403 | 7 | `qa-998a9c08-8891-4dd4-94f2-c3073d16f502` |
| 4 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-426d767d-27d2-45bf-9613-5d606c5129c5` |
| 5 | `POST /v1/auth/token` | 401 | 5 | `qa-9d258530-c2f2-4941-a675-7207b99cf78a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e6acd02e-80e0-4839-a9cf-8e8aeaf23682

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6acd02e-80e0-4839-a9cf-8e8aeaf23682
Content-Type: application/json

--- request body ---
{"handle":"qa-0a07e7c9a9ce","displayName":"QA 0a07e7c9a9ce","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6acd02e-80e0-4839-a9cf-8e8aeaf23682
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
Location: /v1/accounts/qa-0a07e7c9a9ce
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bf75216d-5555-40b0-b6f9-0d52fc993da5","handle":"qa-0a07e7c9a9ce","displayName":"QA 0a07e7c9a9ce","region":"eu","role":"user","createdAt":"2026-12-13T16:11:31.448242655Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-fd4b7bad-fed8-4911-b497-9d4f1cc3c112

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd4b7bad-fed8-4911-b497-9d4f1cc3c112
Content-Type: application/json

--- request body ---
{"handle":"qa-0a07e7c9a9ce","password":"****"}

--- response: 200 in 32 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd4b7bad-fed8-4911-b497-9d4f1cc3c112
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bf75216d-5555-40b0-b6f9-0d52fc993da5"}
```

## 3. GET /v1/admin/stats

```text
#3 GET http://localhost:7070/v1/admin/stats
correlation: qa-998a9c08-8891-4dd4-94f2-c3073d16f502

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-998a9c08-8891-4dd4-94f2-c3073d16f502
Content-Type: application/json

--- response: 403 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-998a9c08-8891-4dd4-94f2-c3073d16f502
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-998a9c08-8891-4dd4-94f2-c3073d16f502"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-426d767d-27d2-45bf-9613-5d606c5129c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-426d767d-27d2-45bf-9613-5d606c5129c5
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-426d767d-27d2-45bf-9613-5d606c5129c5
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
correlation: qa-9d258530-c2f2-4941-a675-7207b99cf78a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d258530-c2f2-4941-a675-7207b99cf78a
Content-Type: application/json

--- request body ---
{"handle":"qa-0a07e7c9a9ce","password":"****"}

--- response: 401 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9d258530-c2f2-4941-a675-7207b99cf78a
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9d258530-c2f2-4941-a675-7207b99cf78a"}
```
