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
| 1 | `POST /v1/accounts` | 201 | 79 | `qa-bcc92b50-1fef-4c72-82a4-f855a2e6e7eb` |
| 2 | `POST /v1/auth/token` | 200 | 65 | `qa-dc80b252-d18b-492e-8252-3ae11756c665` |
| 3 | `GET /v1/admin/stats` | 403 | 34 | `qa-035b6d8b-b7c3-4609-90d4-d32535d85a32` |
| 4 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-ac575850-56ef-4400-a3e8-b88616152981` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-8b175b3e-08b3-49a7-aa86-81344cf8d1e3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bcc92b50-1fef-4c72-82a4-f855a2e6e7eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcc92b50-1fef-4c72-82a4-f855a2e6e7eb
Content-Type: application/json

--- request body ---
{"handle":"qa-68e0a37067b2","displayName":"QA 68e0a37067b2","password":"****","region":"eu"}

--- response: 201 in 79 ms ---
Date: Tue, 01 Dec 2026 19:31:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-bcc92b50-1fef-4c72-82a4-f855a2e6e7eb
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
Location: /v1/accounts/qa-68e0a37067b2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6a13f9dd-138d-4333-96c5-833a59bd23b0","handle":"qa-68e0a37067b2","displayName":"QA 68e0a37067b2","region":"eu","role":"user","createdAt":"2026-12-01T19:31:36.403626490Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-dc80b252-d18b-492e-8252-3ae11756c665

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc80b252-d18b-492e-8252-3ae11756c665
Content-Type: application/json

--- request body ---
{"handle":"qa-68e0a37067b2","password":"****"}

--- response: 200 in 65 ms ---
Date: Tue, 01 Dec 2026 19:31:36 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc80b252-d18b-492e-8252-3ae11756c665
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6a13f9dd-138d-4333-96c5-833a59bd23b0"}
```

## 3. GET /v1/admin/stats

```text
#3 GET http://localhost:7070/v1/admin/stats
correlation: qa-035b6d8b-b7c3-4609-90d4-d32535d85a32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-035b6d8b-b7c3-4609-90d4-d32535d85a32
Content-Type: application/json

--- response: 403 in 34 ms ---
Date: Tue, 01 Dec 2026 19:31:36 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-035b6d8b-b7c3-4609-90d4-d32535d85a32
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-035b6d8b-b7c3-4609-90d4-d32535d85a32"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ac575850-56ef-4400-a3e8-b88616152981

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac575850-56ef-4400-a3e8-b88616152981
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Tue, 01 Dec 2026 19:31:36 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ac575850-56ef-4400-a3e8-b88616152981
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
correlation: qa-8b175b3e-08b3-49a7-aa86-81344cf8d1e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b175b3e-08b3-49a7-aa86-81344cf8d1e3
Content-Type: application/json

--- request body ---
{"handle":"qa-68e0a37067b2","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8b175b3e-08b3-49a7-aa86-81344cf8d1e3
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8b175b3e-08b3-49a7-aa86-81344cf8d1e3"}
```
