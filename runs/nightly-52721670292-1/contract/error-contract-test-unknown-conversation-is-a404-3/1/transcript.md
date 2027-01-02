# Transcript: Every conversation operation answers an unknown id with a 404 problem [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[3]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-cef3589b-ef40-4728-91e2-90c141fe3d25` |
| 2 | `POST /v1/auth/token` | 200 | 18 | `qa-67cd12d1-3187-4ef7-8a5b-5089e2413033` |
| 3 | `POST /v1/conversations/{id}/read` | 404 | 9 | `qa-5e059f88-894b-4e9d-9170-40d514963e56` |
| 4 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-d99d0d17-942c-4cd1-aa94-bb5ad6df15b2` |
| 5 | `POST /v1/auth/token` | 401 | 9 | `qa-358aef0a-7125-41c7-b3e8-ecfb6707d91f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cef3589b-ef40-4728-91e2-90c141fe3d25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cef3589b-ef40-4728-91e2-90c141fe3d25
Content-Type: application/json

--- request body ---
{"handle":"qa-3c62e86c3a38","displayName":"QA 3c62e86c3a38","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-cef3589b-ef40-4728-91e2-90c141fe3d25
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 309
RateLimit-Reset: 7
Location: /v1/accounts/qa-3c62e86c3a38
X-Served-Region: eu
Content-Length: 181

{"id":"acc_62949b44-7175-4e02-b10c-bb215938b417","handle":"qa-3c62e86c3a38","displayName":"QA 3c62e86c3a38","region":"eu","role":"user","createdAt":"2026-12-30T09:31:19.783373130Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-67cd12d1-3187-4ef7-8a5b-5089e2413033

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67cd12d1-3187-4ef7-8a5b-5089e2413033
Content-Type: application/json

--- request body ---
{"handle":"qa-3c62e86c3a38","password":"****"}

--- response: 200 in 18 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-67cd12d1-3187-4ef7-8a5b-5089e2413033
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 304
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_62949b44-7175-4e02-b10c-bb215938b417"}
```

## 3. POST /v1/conversations/{id}/read

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/read
correlation: qa-5e059f88-894b-4e9d-9170-40d514963e56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e059f88-894b-4e9d-9170-40d514963e56
Content-Type: application/json

--- response: 404 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5e059f88-894b-4e9d-9170-40d514963e56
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
Content-Length: 258

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/read","correlationId":"qa-5e059f88-894b-4e9d-9170-40d514963e56"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d99d0d17-942c-4cd1-aa94-bb5ad6df15b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d99d0d17-942c-4cd1-aa94-bb5ad6df15b2
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d99d0d17-942c-4cd1-aa94-bb5ad6df15b2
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
correlation: qa-358aef0a-7125-41c7-b3e8-ecfb6707d91f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-358aef0a-7125-41c7-b3e8-ecfb6707d91f
Content-Type: application/json

--- request body ---
{"handle":"qa-3c62e86c3a38","password":"****"}

--- response: 401 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-358aef0a-7125-41c7-b3e8-ecfb6707d91f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 296
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-358aef0a-7125-41c7-b3e8-ecfb6707d91f"}
```
