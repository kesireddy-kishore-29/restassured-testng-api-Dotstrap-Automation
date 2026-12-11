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
| 1 | `POST /v1/accounts` | 201 | 49 | `qa-14edb58c-eac6-4013-b417-8dceb2e50e02` |
| 2 | `POST /v1/auth/token` | 200 | 45 | `qa-259ac4aa-eb71-458c-ae46-d987eeb3b52a` |
| 3 | `GET /v1/conversations/{id}/messages` | 404 | 12 | `qa-b4ce414e-9315-4672-9f96-3e4dc3261859` |
| 4 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-c1c4f327-3ef0-4cf4-9418-fdab486d403f` |
| 5 | `POST /v1/auth/token` | 401 | 14 | `qa-4c720372-77ef-4aaf-9901-c0a8763bcf93` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-14edb58c-eac6-4013-b417-8dceb2e50e02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14edb58c-eac6-4013-b417-8dceb2e50e02
Content-Type: application/json

--- request body ---
{"handle":"qa-d341ed6fb68e","displayName":"QA d341ed6fb68e","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-14edb58c-eac6-4013-b417-8dceb2e50e02
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 287
RateLimit-Reset: 5
Location: /v1/accounts/qa-d341ed6fb68e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5029ecb2-d988-4c55-8530-fb11bca9f74a","handle":"qa-d341ed6fb68e","displayName":"QA d341ed6fb68e","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.985217182Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-259ac4aa-eb71-458c-ae46-d987eeb3b52a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-259ac4aa-eb71-458c-ae46-d987eeb3b52a
Content-Type: application/json

--- request body ---
{"handle":"qa-d341ed6fb68e","password":"****"}

--- response: 200 in 45 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-259ac4aa-eb71-458c-ae46-d987eeb3b52a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5029ecb2-d988-4c55-8530-fb11bca9f74a"}
```

## 3. GET /v1/conversations/{id}/messages

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-b4ce414e-9315-4672-9f96-3e4dc3261859

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4ce414e-9315-4672-9f96-3e4dc3261859
Content-Type: application/json

--- response: 404 in 12 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b4ce414e-9315-4672-9f96-3e4dc3261859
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-b4ce414e-9315-4672-9f96-3e4dc3261859"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c1c4f327-3ef0-4cf4-9418-fdab486d403f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1c4f327-3ef0-4cf4-9418-fdab486d403f
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c1c4f327-3ef0-4cf4-9418-fdab486d403f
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
correlation: qa-4c720372-77ef-4aaf-9901-c0a8763bcf93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c720372-77ef-4aaf-9901-c0a8763bcf93
Content-Type: application/json

--- request body ---
{"handle":"qa-d341ed6fb68e","password":"****"}

--- response: 401 in 14 ms ---
Date: Tue, 01 Dec 2026 19:31:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4c720372-77ef-4aaf-9901-c0a8763bcf93
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 279
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4c720372-77ef-4aaf-9901-c0a8763bcf93"}
```
