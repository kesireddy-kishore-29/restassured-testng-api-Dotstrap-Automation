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
| 1 | `POST /v1/accounts` | 201 | 381 | `qa-7579c15f-818f-49e3-b7ca-d0dcc9d3a3e0` |
| 2 | `POST /v1/auth/token` | 200 | 89 | `qa-edc921e4-f912-4c96-aab9-7f53062db657` |
| 3 | `GET /v1/admin/stats` | 403 | 52 | `qa-41185ef7-010a-478a-a182-9b4e450d782e` |
| 4 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-969ee254-b07f-4295-be35-6c7f46ea294d` |
| 5 | `POST /v1/auth/token` | 401 | 5 | `qa-d759ef04-2629-4308-993c-f9783c16ec12` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7579c15f-818f-49e3-b7ca-d0dcc9d3a3e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7579c15f-818f-49e3-b7ca-d0dcc9d3a3e0
Content-Type: application/json

--- request body ---
{"handle":"qa-87fe54d6e0e7","displayName":"QA 87fe54d6e0e7","password":"****","region":"eu"}

--- response: 201 in 381 ms ---
Date: Sat, 26 Dec 2026 08:47:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-7579c15f-818f-49e3-b7ca-d0dcc9d3a3e0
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
Location: /v1/accounts/qa-87fe54d6e0e7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_104591b1-2a4a-494d-a9fe-96f6dfc1b14a","handle":"qa-87fe54d6e0e7","displayName":"QA 87fe54d6e0e7","region":"eu","role":"user","createdAt":"2026-12-26T08:47:50.810946276Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-edc921e4-f912-4c96-aab9-7f53062db657

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edc921e4-f912-4c96-aab9-7f53062db657
Content-Type: application/json

--- request body ---
{"handle":"qa-87fe54d6e0e7","password":"****"}

--- response: 200 in 89 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-edc921e4-f912-4c96-aab9-7f53062db657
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_104591b1-2a4a-494d-a9fe-96f6dfc1b14a"}
```

## 3. GET /v1/admin/stats

```text
#3 GET http://localhost:7070/v1/admin/stats
correlation: qa-41185ef7-010a-478a-a182-9b4e450d782e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41185ef7-010a-478a-a182-9b4e450d782e
Content-Type: application/json

--- response: 403 in 52 ms ---
Date: Sat, 26 Dec 2026 08:47:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-41185ef7-010a-478a-a182-9b4e450d782e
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-41185ef7-010a-478a-a182-9b4e450d782e"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-969ee254-b07f-4295-be35-6c7f46ea294d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-969ee254-b07f-4295-be35-6c7f46ea294d
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-969ee254-b07f-4295-be35-6c7f46ea294d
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
correlation: qa-d759ef04-2629-4308-993c-f9783c16ec12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d759ef04-2629-4308-993c-f9783c16ec12
Content-Type: application/json

--- request body ---
{"handle":"qa-87fe54d6e0e7","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d759ef04-2629-4308-993c-f9783c16ec12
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d759ef04-2629-4308-993c-f9783c16ec12"}
```
