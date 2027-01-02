# Transcript: Every conversation operation answers an unknown id with a 404 problem [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-d5cd8f3b-9717-416b-a5a4-d1e8b47e3349` |
| 2 | `POST /v1/auth/token` | 200 | 19 | `qa-73fe3347-2e49-43e9-abf8-202b09a22219` |
| 3 | `POST /v1/conversations/{id}/messages` | 404 | 8 | `qa-1b1bc57d-51e0-44a3-87c5-23711cfb4288` |
| 4 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-e5194436-4d36-4624-99ba-62079ab50a92` |
| 5 | `POST /v1/auth/token` | 401 | 14 | `qa-916bacce-b227-42cd-887c-7cb565d39877` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d5cd8f3b-9717-416b-a5a4-d1e8b47e3349

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5cd8f3b-9717-416b-a5a4-d1e8b47e3349
Content-Type: application/json

--- request body ---
{"handle":"qa-782b50c1721e","displayName":"QA 782b50c1721e","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5cd8f3b-9717-416b-a5a4-d1e8b47e3349
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 309
RateLimit-Reset: 6
Location: /v1/accounts/qa-782b50c1721e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4568b2d7-9401-4bad-9317-7ed01c4be422","handle":"qa-782b50c1721e","displayName":"QA 782b50c1721e","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.155912070Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-73fe3347-2e49-43e9-abf8-202b09a22219

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73fe3347-2e49-43e9-abf8-202b09a22219
Content-Type: application/json

--- request body ---
{"handle":"qa-782b50c1721e","password":"****"}

--- response: 200 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-73fe3347-2e49-43e9-abf8-202b09a22219
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 304
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4568b2d7-9401-4bad-9317-7ed01c4be422"}
```

## 3. POST /v1/conversations/{id}/messages

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-1b1bc57d-51e0-44a3-87c5-23711cfb4288

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b1bc57d-51e0-44a3-87c5-23711cfb4288
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 404 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1b1bc57d-51e0-44a3-87c5-23711cfb4288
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
Content-Length: 262

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-1b1bc57d-51e0-44a3-87c5-23711cfb4288"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e5194436-4d36-4624-99ba-62079ab50a92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5194436-4d36-4624-99ba-62079ab50a92
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e5194436-4d36-4624-99ba-62079ab50a92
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
correlation: qa-916bacce-b227-42cd-887c-7cb565d39877

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-916bacce-b227-42cd-887c-7cb565d39877
Content-Type: application/json

--- request body ---
{"handle":"qa-782b50c1721e","password":"****"}

--- response: 401 in 14 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-916bacce-b227-42cd-887c-7cb565d39877
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 297
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-916bacce-b227-42cd-887c-7cb565d39877"}
```
