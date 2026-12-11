# Transcript: Every conversation operation answers an unknown id with a 404 problem [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#unknownConversationIsA404[1]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 5 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-fefd6381-083b-4cd4-88ad-76102d58db51` |
| 2 | `POST /v1/auth/token` | 200 | 16 | `qa-78c399b4-109b-4ee9-9b06-cff8ce5ff844` |
| 3 | `GET /v1/conversations/{id}/messages` | 404 | 7 | `qa-ff3782b8-053f-4b27-8001-53a4cc1960a6` |
| 4 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-97b52945-6238-4f72-ba17-2799af7dd4b5` |
| 5 | `POST /v1/auth/token` | 401 | 7 | `qa-b2a2ea17-22c6-41df-a7b1-6cb1cb7a2baa` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fefd6381-083b-4cd4-88ad-76102d58db51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fefd6381-083b-4cd4-88ad-76102d58db51
Content-Type: application/json

--- request body ---
{"handle":"qa-bbce9fdf4cbc","displayName":"QA bbce9fdf4cbc","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-fefd6381-083b-4cd4-88ad-76102d58db51
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 285
RateLimit-Reset: 7
Location: /v1/accounts/qa-bbce9fdf4cbc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_01b3f02c-9be9-4125-9a3b-249ebe91ee6e","handle":"qa-bbce9fdf4cbc","displayName":"QA bbce9fdf4cbc","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.723608665Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-78c399b4-109b-4ee9-9b06-cff8ce5ff844

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78c399b4-109b-4ee9-9b06-cff8ce5ff844
Content-Type: application/json

--- request body ---
{"handle":"qa-bbce9fdf4cbc","password":"****"}

--- response: 200 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-78c399b4-109b-4ee9-9b06-cff8ce5ff844
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 284
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_01b3f02c-9be9-4125-9a3b-249ebe91ee6e"}
```

## 3. GET /v1/conversations/{id}/messages

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-ff3782b8-053f-4b27-8001-53a4cc1960a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff3782b8-053f-4b27-8001-53a4cc1960a6
Content-Type: application/json

--- response: 404 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ff3782b8-053f-4b27-8001-53a4cc1960a6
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-ff3782b8-053f-4b27-8001-53a4cc1960a6"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-97b52945-6238-4f72-ba17-2799af7dd4b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97b52945-6238-4f72-ba17-2799af7dd4b5
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-97b52945-6238-4f72-ba17-2799af7dd4b5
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
correlation: qa-b2a2ea17-22c6-41df-a7b1-6cb1cb7a2baa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2a2ea17-22c6-41df-a7b1-6cb1cb7a2baa
Content-Type: application/json

--- request body ---
{"handle":"qa-bbce9fdf4cbc","password":"****"}

--- response: 401 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b2a2ea17-22c6-41df-a7b1-6cb1cb7a2baa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 277
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b2a2ea17-22c6-41df-a7b1-6cb1cb7a2baa"}
```
