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
| 1 | `POST /v1/accounts` | 201 | 328 | `qa-642802a5-f7ed-4e1c-be95-d4318513666c` |
| 2 | `POST /v1/auth/token` | 200 | 34 | `qa-cc8255ab-cead-4f0e-8420-bd96000513b2` |
| 3 | `GET /v1/admin/stats` | 403 | 46 | `qa-684e4952-54b0-485f-a963-5e1e48dce2a5` |
| 4 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-6fc43dcf-ef24-4647-bdb8-cbd4b4e17ca6` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-ecd1b52b-6e3e-4ac8-817f-c21ef0b0288e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-642802a5-f7ed-4e1c-be95-d4318513666c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-642802a5-f7ed-4e1c-be95-d4318513666c
Content-Type: application/json

--- request body ---
{"handle":"qa-109401de5350","displayName":"QA 109401de5350","password":"****","region":"eu"}

--- response: 201 in 328 ms ---
Date: Wed, 30 Dec 2026 09:31:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-642802a5-f7ed-4e1c-be95-d4318513666c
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
Location: /v1/accounts/qa-109401de5350
X-Served-Region: eu
Content-Length: 181

{"id":"acc_60ba09e5-48be-4f65-b697-c397f18e81c7","handle":"qa-109401de5350","displayName":"QA 109401de5350","region":"eu","role":"user","createdAt":"2026-12-30T09:31:22.781960235Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-cc8255ab-cead-4f0e-8420-bd96000513b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc8255ab-cead-4f0e-8420-bd96000513b2
Content-Type: application/json

--- request body ---
{"handle":"qa-109401de5350","password":"****"}

--- response: 200 in 34 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc8255ab-cead-4f0e-8420-bd96000513b2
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_60ba09e5-48be-4f65-b697-c397f18e81c7"}
```

## 3. GET /v1/admin/stats

```text
#3 GET http://localhost:7070/v1/admin/stats
correlation: qa-684e4952-54b0-485f-a963-5e1e48dce2a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-684e4952-54b0-485f-a963-5e1e48dce2a5
Content-Type: application/json

--- response: 403 in 46 ms ---
Date: Wed, 30 Dec 2026 09:31:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-684e4952-54b0-485f-a963-5e1e48dce2a5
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"Administrators only.","instance":"/v1/admin/stats","correlationId":"qa-684e4952-54b0-485f-a963-5e1e48dce2a5"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6fc43dcf-ef24-4647-bdb8-cbd4b4e17ca6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6fc43dcf-ef24-4647-bdb8-cbd4b4e17ca6
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6fc43dcf-ef24-4647-bdb8-cbd4b4e17ca6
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
correlation: qa-ecd1b52b-6e3e-4ac8-817f-c21ef0b0288e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecd1b52b-6e3e-4ac8-817f-c21ef0b0288e
Content-Type: application/json

--- request body ---
{"handle":"qa-109401de5350","password":"****"}

--- response: 401 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ecd1b52b-6e3e-4ac8-817f-c21ef0b0288e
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ecd1b52b-6e3e-4ac8-817f-c21ef0b0288e"}
```
