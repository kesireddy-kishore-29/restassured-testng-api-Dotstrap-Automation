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
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-68d8f9c4-03de-43cd-a878-2b0f8874c544` |
| 2 | `POST /v1/auth/token` | 200 | 15 | `qa-67e09dfe-98e7-46ba-922f-5eab08051c3b` |
| 3 | `POST /v1/conversations/{id}/messages` | 404 | 10 | `qa-e11312fa-ef56-48eb-97ff-2c2293d86208` |
| 4 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-274f128a-b824-495b-80e9-ea4803c58adb` |
| 5 | `POST /v1/auth/token` | 401 | 6 | `qa-57f344fc-dd78-4f39-8f18-390d196d982b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-68d8f9c4-03de-43cd-a878-2b0f8874c544

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68d8f9c4-03de-43cd-a878-2b0f8874c544
Content-Type: application/json

--- request body ---
{"handle":"qa-8a5fc75dcb90","displayName":"QA 8a5fc75dcb90","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-68d8f9c4-03de-43cd-a878-2b0f8874c544
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 307
RateLimit-Reset: 7
Location: /v1/accounts/qa-8a5fc75dcb90
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0543859d-0d1f-4d3a-85eb-310333acb83c","handle":"qa-8a5fc75dcb90","displayName":"QA 8a5fc75dcb90","region":"eu","role":"user","createdAt":"2026-12-30T09:31:19.780559003Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-67e09dfe-98e7-46ba-922f-5eab08051c3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67e09dfe-98e7-46ba-922f-5eab08051c3b
Content-Type: application/json

--- request body ---
{"handle":"qa-8a5fc75dcb90","password":"****"}

--- response: 200 in 15 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-67e09dfe-98e7-46ba-922f-5eab08051c3b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 301
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0543859d-0d1f-4d3a-85eb-310333acb83c"}
```

## 3. POST /v1/conversations/{id}/messages

```text
#3 POST http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-e11312fa-ef56-48eb-97ff-2c2293d86208

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e11312fa-ef56-48eb-97ff-2c2293d86208
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 404 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e11312fa-ef56-48eb-97ff-2c2293d86208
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-e11312fa-ef56-48eb-97ff-2c2293d86208"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-274f128a-b824-495b-80e9-ea4803c58adb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-274f128a-b824-495b-80e9-ea4803c58adb
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-274f128a-b824-495b-80e9-ea4803c58adb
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
correlation: qa-57f344fc-dd78-4f39-8f18-390d196d982b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57f344fc-dd78-4f39-8f18-390d196d982b
Content-Type: application/json

--- request body ---
{"handle":"qa-8a5fc75dcb90","password":"****"}

--- response: 401 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-57f344fc-dd78-4f39-8f18-390d196d982b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 294
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-57f344fc-dd78-4f39-8f18-390d196d982b"}
```
