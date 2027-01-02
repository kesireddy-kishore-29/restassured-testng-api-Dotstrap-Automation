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
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-b0a5c10e-7d93-4003-9f16-b08091d9a21a` |
| 2 | `POST /v1/auth/token` | 200 | 26 | `qa-9612c9f1-59ed-4bc4-a228-c064ac4cdb40` |
| 3 | `POST /v1/conversations/{id}/read` | 404 | 16 | `qa-76a0b32e-bb16-45bf-85f6-37292344e7e2` |
| 4 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-6b887e8c-ad96-43e3-a130-a7a1af234884` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-76df0624-b5e5-4fe7-bd6d-96ce593b804f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b0a5c10e-7d93-4003-9f16-b08091d9a21a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0a5c10e-7d93-4003-9f16-b08091d9a21a
Content-Type: application/json

--- request body ---
{"handle":"qa-ccc1edd2b259","displayName":"QA ccc1edd2b259","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-b0a5c10e-7d93-4003-9f16-b08091d9a21a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 310
RateLimit-Reset: 6
Location: /v1/accounts/qa-ccc1edd2b259
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ab4b50e2-1d84-4222-9cd2-f65cd619ac22","handle":"qa-ccc1edd2b259","displayName":"QA ccc1edd2b259","region":"eu","role":"user","createdAt":"2026-12-26T08:47:56.886469631Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-9612c9f1-59ed-4bc4-a228-c064ac4cdb40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9612c9f1-59ed-4bc4-a228-c064ac4cdb40
Content-Type: application/json

--- request body ---
{"handle":"qa-ccc1edd2b259","password":"****"}

--- response: 200 in 26 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-9612c9f1-59ed-4bc4-a228-c064ac4cdb40
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 305
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ab4b50e2-1d84-4222-9cd2-f65cd619ac22"}
```

## 3. POST /v1/conversations/{id}/read

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/read
correlation: qa-76a0b32e-bb16-45bf-85f6-37292344e7e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76a0b32e-bb16-45bf-85f6-37292344e7e2
Content-Type: application/json

--- response: 404 in 16 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-76a0b32e-bb16-45bf-85f6-37292344e7e2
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/read","correlationId":"qa-76a0b32e-bb16-45bf-85f6-37292344e7e2"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6b887e8c-ad96-43e3-a130-a7a1af234884

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b887e8c-ad96-43e3-a130-a7a1af234884
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6b887e8c-ad96-43e3-a130-a7a1af234884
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
correlation: qa-76df0624-b5e5-4fe7-bd6d-96ce593b804f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76df0624-b5e5-4fe7-bd6d-96ce593b804f
Content-Type: application/json

--- request body ---
{"handle":"qa-ccc1edd2b259","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-76df0624-b5e5-4fe7-bd6d-96ce593b804f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 291
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-76df0624-b5e5-4fe7-bd6d-96ce593b804f"}
```
