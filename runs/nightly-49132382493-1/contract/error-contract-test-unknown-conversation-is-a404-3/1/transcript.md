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
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-4ffc38a3-fd49-4020-bb81-877daa1b51ea` |
| 2 | `POST /v1/auth/token` | 200 | 17 | `qa-d41adb39-f17c-4054-9e85-6d4dd6eb4510` |
| 3 | `POST /v1/conversations/{id}/read` | 404 | 18 | `qa-40c117f3-b184-44cb-bcee-26e87fbd1565` |
| 4 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-02922476-866d-44cc-8fdf-5da1b984a493` |
| 5 | `POST /v1/auth/token` | 401 | 39 | `qa-4c2be306-0f61-4357-9863-9c1f60edb214` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4ffc38a3-fd49-4020-bb81-877daa1b51ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ffc38a3-fd49-4020-bb81-877daa1b51ea
Content-Type: application/json

--- request body ---
{"handle":"qa-3780467eef01","displayName":"QA 3780467eef01","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ffc38a3-fd49-4020-bb81-877daa1b51ea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 286
RateLimit-Reset: 5
Location: /v1/accounts/qa-3780467eef01
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d1a8de1c-1c7d-4318-baae-55a99e0f8702","handle":"qa-3780467eef01","displayName":"QA 3780467eef01","region":"eu","role":"user","createdAt":"2026-12-13T16:11:42.312534530Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-d41adb39-f17c-4054-9e85-6d4dd6eb4510

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d41adb39-f17c-4054-9e85-6d4dd6eb4510
Content-Type: application/json

--- request body ---
{"handle":"qa-3780467eef01","password":"****"}

--- response: 200 in 17 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-d41adb39-f17c-4054-9e85-6d4dd6eb4510
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 283
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d1a8de1c-1c7d-4318-baae-55a99e0f8702"}
```

## 3. POST /v1/conversations/{id}/read

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/read
correlation: qa-40c117f3-b184-44cb-bcee-26e87fbd1565

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40c117f3-b184-44cb-bcee-26e87fbd1565
Content-Type: application/json

--- response: 404 in 18 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-40c117f3-b184-44cb-bcee-26e87fbd1565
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/read","correlationId":"qa-40c117f3-b184-44cb-bcee-26e87fbd1565"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-02922476-866d-44cc-8fdf-5da1b984a493

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02922476-866d-44cc-8fdf-5da1b984a493
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-02922476-866d-44cc-8fdf-5da1b984a493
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
correlation: qa-4c2be306-0f61-4357-9863-9c1f60edb214

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c2be306-0f61-4357-9863-9c1f60edb214
Content-Type: application/json

--- request body ---
{"handle":"qa-3780467eef01","password":"****"}

--- response: 401 in 39 ms ---
Date: Sun, 13 Dec 2026 16:11:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4c2be306-0f61-4357-9863-9c1f60edb214
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 277
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4c2be306-0f61-4357-9863-9c1f60edb214"}
```
