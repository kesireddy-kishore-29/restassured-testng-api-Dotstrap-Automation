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
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-b3deca61-756a-4862-9aaa-10f93e548b72` |
| 2 | `POST /v1/auth/token` | 200 | 12 | `qa-5a56e9e2-5708-4f8c-82bf-64e1f2e40c29` |
| 3 | `GET /v1/conversations/{id}/messages` | 404 | 8 | `qa-bbd4fdde-f1d8-440d-a4b8-e9fe9d054e48` |
| 4 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-e0f957a7-de1e-43cc-ba98-78e1d90e85f2` |
| 5 | `POST /v1/auth/token` | 401 | 19 | `qa-efecdcf4-15ce-4b10-854c-896f8490d022` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b3deca61-756a-4862-9aaa-10f93e548b72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3deca61-756a-4862-9aaa-10f93e548b72
Content-Type: application/json

--- request body ---
{"handle":"qa-72bbea177d67","displayName":"QA 72bbea177d67","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3deca61-756a-4862-9aaa-10f93e548b72
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 286
RateLimit-Reset: 6
Location: /v1/accounts/qa-72bbea177d67
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3755255f-6791-4025-85e6-7f249c6bde33","handle":"qa-72bbea177d67","displayName":"QA 72bbea177d67","region":"eu","role":"user","createdAt":"2026-12-15T21:50:33.497993335Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-5a56e9e2-5708-4f8c-82bf-64e1f2e40c29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a56e9e2-5708-4f8c-82bf-64e1f2e40c29
Content-Type: application/json

--- request body ---
{"handle":"qa-72bbea177d67","password":"****"}

--- response: 200 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a56e9e2-5708-4f8c-82bf-64e1f2e40c29
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 285
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3755255f-6791-4025-85e6-7f249c6bde33"}
```

## 3. GET /v1/conversations/{id}/messages

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-bbd4fdde-f1d8-440d-a4b8-e9fe9d054e48

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbd4fdde-f1d8-440d-a4b8-e9fe9d054e48
Content-Type: application/json

--- response: 404 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bbd4fdde-f1d8-440d-a4b8-e9fe9d054e48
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-bbd4fdde-f1d8-440d-a4b8-e9fe9d054e48"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e0f957a7-de1e-43cc-ba98-78e1d90e85f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0f957a7-de1e-43cc-ba98-78e1d90e85f2
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e0f957a7-de1e-43cc-ba98-78e1d90e85f2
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
correlation: qa-efecdcf4-15ce-4b10-854c-896f8490d022

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-efecdcf4-15ce-4b10-854c-896f8490d022
Content-Type: application/json

--- request body ---
{"handle":"qa-72bbea177d67","password":"****"}

--- response: 401 in 19 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-efecdcf4-15ce-4b10-854c-896f8490d022
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 278
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-efecdcf4-15ce-4b10-854c-896f8490d022"}
```
