# Transcript: Every conversation operation answers an unknown id with a 404 problem [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[4]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-cd3fea16-cf7f-4699-8d9d-34d43fa0db61` |
| 2 | `POST /v1/auth/token` | 200 | 20 | `qa-97f85056-1c41-4eef-89e2-ba8a942f6401` |
| 3 | `POST /v1/conversations/{id}/close` | 404 | 7 | `qa-780ea3d0-89c8-472b-9781-9ff56cc0ba78` |
| 4 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-22f46429-4419-4207-b1a7-82ca46f6cb4e` |
| 5 | `POST /v1/auth/token` | 401 | 8 | `qa-23530a6f-04e2-4857-9fbf-bd76d270faa5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cd3fea16-cf7f-4699-8d9d-34d43fa0db61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd3fea16-cf7f-4699-8d9d-34d43fa0db61
Content-Type: application/json

--- request body ---
{"handle":"qa-84b688aca013","displayName":"QA 84b688aca013","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd3fea16-cf7f-4699-8d9d-34d43fa0db61
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 294
RateLimit-Reset: 6
Location: /v1/accounts/qa-84b688aca013
X-Served-Region: eu
Content-Length: 181

{"id":"acc_824253e7-7856-4d5e-93b4-0a28edae538e","handle":"qa-84b688aca013","displayName":"QA 84b688aca013","region":"eu","role":"user","createdAt":"2026-12-26T08:47:57.050999588Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-97f85056-1c41-4eef-89e2-ba8a942f6401

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97f85056-1c41-4eef-89e2-ba8a942f6401
Content-Type: application/json

--- request body ---
{"handle":"qa-84b688aca013","password":"****"}

--- response: 200 in 20 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-97f85056-1c41-4eef-89e2-ba8a942f6401
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 292
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_824253e7-7856-4d5e-93b4-0a28edae538e"}
```

## 3. POST /v1/conversations/{id}/close

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/close
correlation: qa-780ea3d0-89c8-472b-9781-9ff56cc0ba78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-780ea3d0-89c8-472b-9781-9ff56cc0ba78
Content-Type: application/json

--- response: 404 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-780ea3d0-89c8-472b-9781-9ff56cc0ba78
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
Content-Length: 259

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/close","correlationId":"qa-780ea3d0-89c8-472b-9781-9ff56cc0ba78"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-22f46429-4419-4207-b1a7-82ca46f6cb4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22f46429-4419-4207-b1a7-82ca46f6cb4e
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: text/plain
X-Correlation-Id: qa-22f46429-4419-4207-b1a7-82ca46f6cb4e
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
correlation: qa-23530a6f-04e2-4857-9fbf-bd76d270faa5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23530a6f-04e2-4857-9fbf-bd76d270faa5
Content-Type: application/json

--- request body ---
{"handle":"qa-84b688aca013","password":"****"}

--- response: 401 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-23530a6f-04e2-4857-9fbf-bd76d270faa5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 284
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-23530a6f-04e2-4857-9fbf-bd76d270faa5"}
```
