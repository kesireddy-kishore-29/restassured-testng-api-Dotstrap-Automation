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
| 1 | `POST /v1/accounts` | 201 | 401 | `qa-0f253b00-27c1-48f9-a4a3-77ce17b86392` |
| 2 | `POST /v1/auth/token` | 200 | 29 | `qa-054933b6-8e83-4106-9990-e21256e59861` |
| 3 | `GET /v1/admin/stats` | 403 | 37 | `qa-5e7e9641-4339-456d-960d-04ae1bf4712d` |
| 4 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-4118e73f-cfdf-4cc8-9ebd-7c3d0e849c17` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-9db56747-fd1b-4359-b682-ea8b2bc0f00b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0f253b00-27c1-48f9-a4a3-77ce17b86392

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f253b00-27c1-48f9-a4a3-77ce17b86392
Content-Type: application/json

--- request body ---
{"handle":"qa-db17a37c9d47","displayName":"QA db17a37c9d47","password":"****","region":"eu"}

--- response: 201 in 401 ms ---
Date: Sun, 27 Dec 2026 08:59:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f253b00-27c1-48f9-a4a3-77ce17b86392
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
Location: /v1/accounts/qa-db17a37c9d47
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e92ecebb-b897-4f78-a7ac-2bd9c9a53bf2","handle":"qa-db17a37c9d47","displayName":"QA db17a37c9d47","region":"eu","role":"user","createdAt":"2026-12-27T08:59:14.634906105Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-054933b6-8e83-4106-9990-e21256e59861

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-054933b6-8e83-4106-9990-e21256e59861
Content-Type: application/json

--- request body ---
{"handle":"qa-db17a37c9d47","password":"****"}

--- response: 200 in 29 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-054933b6-8e83-4106-9990-e21256e59861
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e92ecebb-b897-4f78-a7ac-2bd9c9a53bf2"}
```

## 3. GET /v1/admin/stats

```text
#3 GET http://localhost:7070/v1/admin/stats
correlation: qa-5e7e9641-4339-456d-960d-04ae1bf4712d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e7e9641-4339-456d-960d-04ae1bf4712d
Content-Type: application/json

--- response: 403 in 37 ms ---
Date: Sun, 27 Dec 2026 08:59:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5e7e9641-4339-456d-960d-04ae1bf4712d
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-5e7e9641-4339-456d-960d-04ae1bf4712d"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4118e73f-cfdf-4cc8-9ebd-7c3d0e849c17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4118e73f-cfdf-4cc8-9ebd-7c3d0e849c17
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sun, 27 Dec 2026 08:59:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4118e73f-cfdf-4cc8-9ebd-7c3d0e849c17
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
correlation: qa-9db56747-fd1b-4359-b682-ea8b2bc0f00b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9db56747-fd1b-4359-b682-ea8b2bc0f00b
Content-Type: application/json

--- request body ---
{"handle":"qa-db17a37c9d47","password":"****"}

--- response: 401 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9db56747-fd1b-4359-b682-ea8b2bc0f00b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9db56747-fd1b-4359-b682-ea8b2bc0f00b"}
```
