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
| 1 | `POST /v1/accounts` | 201 | 415 | `qa-37b11a46-bb8a-4b75-a66f-c4fd6120363d` |
| 2 | `POST /v1/auth/token` | 200 | 76 | `qa-6b2aea3f-fbd1-4a7a-8fdc-e2db0d0a558f` |
| 3 | `GET /v1/admin/stats` | 403 | 76 | `qa-fac28dae-82a2-46b4-b965-98b9ea143c58` |
| 4 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-c74d2171-ee98-4c76-931a-272445f5d190` |
| 5 | `POST /v1/auth/token` | 401 | 10 | `qa-acaf338c-9f20-4412-954b-b5ce740fa646` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-37b11a46-bb8a-4b75-a66f-c4fd6120363d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37b11a46-bb8a-4b75-a66f-c4fd6120363d
Content-Type: application/json

--- request body ---
{"handle":"qa-505ee24bce4a","displayName":"QA 505ee24bce4a","password":"****","region":"eu"}

--- response: 201 in 415 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-37b11a46-bb8a-4b75-a66f-c4fd6120363d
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
Location: /v1/accounts/qa-505ee24bce4a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fe6864b9-76e0-4c9a-bfcd-0f66a902280e","handle":"qa-505ee24bce4a","displayName":"QA 505ee24bce4a","region":"eu","role":"user","createdAt":"2026-12-18T08:28:07.458707556Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-6b2aea3f-fbd1-4a7a-8fdc-e2db0d0a558f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b2aea3f-fbd1-4a7a-8fdc-e2db0d0a558f
Content-Type: application/json

--- request body ---
{"handle":"qa-505ee24bce4a","password":"****"}

--- response: 200 in 76 ms ---
Date: Fri, 18 Dec 2026 08:28:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b2aea3f-fbd1-4a7a-8fdc-e2db0d0a558f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fe6864b9-76e0-4c9a-bfcd-0f66a902280e"}
```

## 3. GET /v1/admin/stats

```text
#3 GET http://localhost:7070/v1/admin/stats
correlation: qa-fac28dae-82a2-46b4-b965-98b9ea143c58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fac28dae-82a2-46b4-b965-98b9ea143c58
Content-Type: application/json

--- response: 403 in 76 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fac28dae-82a2-46b4-b965-98b9ea143c58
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-fac28dae-82a2-46b4-b965-98b9ea143c58"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c74d2171-ee98-4c76-931a-272445f5d190

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c74d2171-ee98-4c76-931a-272445f5d190
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c74d2171-ee98-4c76-931a-272445f5d190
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
correlation: qa-acaf338c-9f20-4412-954b-b5ce740fa646

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acaf338c-9f20-4412-954b-b5ce740fa646
Content-Type: application/json

--- request body ---
{"handle":"qa-505ee24bce4a","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-acaf338c-9f20-4412-954b-b5ce740fa646
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-acaf338c-9f20-4412-954b-b5ce740fa646"}
```
