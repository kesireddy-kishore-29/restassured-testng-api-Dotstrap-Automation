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
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-93c29a7e-1832-44fd-a151-d2d7d9460b46` |
| 2 | `POST /v1/auth/token` | 200 | 34 | `qa-ba034cdf-916f-449c-ac62-8616ceeca8bf` |
| 3 | `GET /v1/admin/stats` | 403 | 24 | `qa-aa88464c-5a16-41f1-8571-d623bc53603f` |
| 4 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-f8142bd9-8529-4973-b13d-75feefaaed64` |
| 5 | `POST /v1/auth/token` | 401 | 14 | `qa-2165442d-6f63-4781-b31d-379dfb35ef3b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-93c29a7e-1832-44fd-a151-d2d7d9460b46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93c29a7e-1832-44fd-a151-d2d7d9460b46
Content-Type: application/json

--- request body ---
{"handle":"qa-cf75b34b0872","displayName":"QA cf75b34b0872","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-93c29a7e-1832-44fd-a151-d2d7d9460b46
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
Location: /v1/accounts/qa-cf75b34b0872
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d419cc9e-f930-489e-bc70-8344497a568b","handle":"qa-cf75b34b0872","displayName":"QA cf75b34b0872","region":"eu","role":"user","createdAt":"2026-12-08T13:25:22.888101968Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ba034cdf-916f-449c-ac62-8616ceeca8bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba034cdf-916f-449c-ac62-8616ceeca8bf
Content-Type: application/json

--- request body ---
{"handle":"qa-cf75b34b0872","password":"****"}

--- response: 200 in 34 ms ---
Date: Tue, 08 Dec 2026 13:25:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba034cdf-916f-449c-ac62-8616ceeca8bf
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d419cc9e-f930-489e-bc70-8344497a568b"}
```

## 3. GET /v1/admin/stats

```text
#3 GET http://localhost:7070/v1/admin/stats
correlation: qa-aa88464c-5a16-41f1-8571-d623bc53603f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa88464c-5a16-41f1-8571-d623bc53603f
Content-Type: application/json

--- response: 403 in 24 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aa88464c-5a16-41f1-8571-d623bc53603f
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-aa88464c-5a16-41f1-8571-d623bc53603f"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f8142bd9-8529-4973-b13d-75feefaaed64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8142bd9-8529-4973-b13d-75feefaaed64
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f8142bd9-8529-4973-b13d-75feefaaed64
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
correlation: qa-2165442d-6f63-4781-b31d-379dfb35ef3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2165442d-6f63-4781-b31d-379dfb35ef3b
Content-Type: application/json

--- request body ---
{"handle":"qa-cf75b34b0872","password":"****"}

--- response: 401 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2165442d-6f63-4781-b31d-379dfb35ef3b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2165442d-6f63-4781-b31d-379dfb35ef3b"}
```
