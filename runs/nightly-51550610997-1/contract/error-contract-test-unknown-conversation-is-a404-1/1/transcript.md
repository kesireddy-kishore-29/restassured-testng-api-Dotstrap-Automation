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
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-297e3981-e055-4170-86f8-304efd6efce5` |
| 2 | `POST /v1/auth/token` | 200 | 27 | `qa-85db65a8-8d4d-4fce-bad1-8c8597155b2b` |
| 3 | `GET /v1/conversations/{id}/messages` | 404 | 16 | `qa-b4b75be5-47ce-414d-9e89-d8288018e655` |
| 4 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-d6578ba6-29b3-4585-8d17-9be6d9cfcdb7` |
| 5 | `POST /v1/auth/token` | 401 | 7 | `qa-161b005d-c14c-4873-a1d4-b4451c419673` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-297e3981-e055-4170-86f8-304efd6efce5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-297e3981-e055-4170-86f8-304efd6efce5
Content-Type: application/json

--- request body ---
{"handle":"qa-fa3017c197ff","displayName":"QA fa3017c197ff","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-297e3981-e055-4170-86f8-304efd6efce5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 311
RateLimit-Reset: 6
Location: /v1/accounts/qa-fa3017c197ff
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f183b210-9568-4824-9471-abaf3e7267f9","handle":"qa-fa3017c197ff","displayName":"QA fa3017c197ff","region":"eu","role":"user","createdAt":"2026-12-24T08:59:21.571750330Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-85db65a8-8d4d-4fce-bad1-8c8597155b2b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85db65a8-8d4d-4fce-bad1-8c8597155b2b
Content-Type: application/json

--- request body ---
{"handle":"qa-fa3017c197ff","password":"****"}

--- response: 200 in 27 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-85db65a8-8d4d-4fce-bad1-8c8597155b2b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f183b210-9568-4824-9471-abaf3e7267f9"}
```

## 3. GET /v1/conversations/{id}/messages

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist/messages
correlation: qa-b4b75be5-47ce-414d-9e89-d8288018e655

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4b75be5-47ce-414d-9e89-d8288018e655
Content-Type: application/json

--- response: 404 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b4b75be5-47ce-414d-9e89-d8288018e655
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

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist/messages","correlationId":"qa-b4b75be5-47ce-414d-9e89-d8288018e655"}
```

## 4. DELETE /v1/accounts/me

```text
#4 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d6578ba6-29b3-4585-8d17-9be6d9cfcdb7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6578ba6-29b3-4585-8d17-9be6d9cfcdb7
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d6578ba6-29b3-4585-8d17-9be6d9cfcdb7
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
correlation: qa-161b005d-c14c-4873-a1d4-b4451c419673

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-161b005d-c14c-4873-a1d4-b4451c419673
Content-Type: application/json

--- request body ---
{"handle":"qa-fa3017c197ff","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-161b005d-c14c-4873-a1d4-b4451c419673
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 293
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-161b005d-c14c-4873-a1d4-b4451c419673"}
```
