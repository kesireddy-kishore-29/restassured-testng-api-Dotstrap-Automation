# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[14]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-b853e41f-5626-49fe-b29d-083e099838f8` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-077fb1d6-4dfe-4964-9f60-18f2b2214a48` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-fcb3d13c-7036-4cbc-ae7c-7b32274495a3` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-39feed3c-8693-4989-8bc5-abfea3b51129` |
| 5 | `POST /v1/conversations/{id}/messages` | 422 | 12 | `qa-0c7d167b-975a-4b17-880b-2450e229eaa3` |
| 6 | `POST /v1/auth/token` | 200 | 20 | `qa-02a7bb77-84ba-46b1-8f10-c055ab637277` |
| 7 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-384eac41-c3be-4c45-bf25-6c2470639d64` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-0fe16876-cd87-4ad3-80a1-0d8cce0b57d2` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-ef739766-07dd-4c93-8dea-ec94fd59c066` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-9e7f45fe-920c-4577-a848-80768ead250a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b853e41f-5626-49fe-b29d-083e099838f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b853e41f-5626-49fe-b29d-083e099838f8
Content-Type: application/json

--- request body ---
{"handle":"qa-1b4ae81ff66d","displayName":"QA 1b4ae81ff66d","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-b853e41f-5626-49fe-b29d-083e099838f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 348
RateLimit-Reset: 7
Location: /v1/accounts/qa-1b4ae81ff66d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4df5bcb4-2c84-4fb6-a374-6951099b6b31","handle":"qa-1b4ae81ff66d","displayName":"QA 1b4ae81ff66d","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.161757020Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-077fb1d6-4dfe-4964-9f60-18f2b2214a48

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-077fb1d6-4dfe-4964-9f60-18f2b2214a48
Content-Type: application/json

--- request body ---
{"handle":"qa-22224885101b","displayName":"QA 22224885101b","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-077fb1d6-4dfe-4964-9f60-18f2b2214a48
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 342
RateLimit-Reset: 7
Location: /v1/accounts/qa-22224885101b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a5200cb4-2020-4773-84bc-3042aca9426e","handle":"qa-22224885101b","displayName":"QA 22224885101b","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.202300159Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-fcb3d13c-7036-4cbc-ae7c-7b32274495a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcb3d13c-7036-4cbc-ae7c-7b32274495a3
Content-Type: application/json

--- request body ---
{"handle":"qa-1b4ae81ff66d","password":"****"}

--- response: 200 in 21 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-fcb3d13c-7036-4cbc-ae7c-7b32274495a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 340
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4df5bcb4-2c84-4fb6-a374-6951099b6b31"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-39feed3c-8693-4989-8bc5-abfea3b51129

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39feed3c-8693-4989-8bc5-abfea3b51129
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-22224885101b","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-39feed3c-8693-4989-8bc5-abfea3b51129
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
Location: /v1/conversations/cnv_f3c84767-972f-4894-8725-74e8f7c79d9c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f3c84767-972f-4894-8725-74e8f7c79d9c","subject":"Error contract","status":"open","region":"eu","participants":["qa-1b4ae81ff66d","qa-22224885101b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:21.264628608Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_f3c84767-972f-4894-8725-74e8f7c79d9c/messages
correlation: qa-0c7d167b-975a-4b17-880b-2450e229eaa3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c7d167b-975a-4b17-880b-2450e229eaa3
Content-Type: application/json

--- request body ---
{"body":" "}

--- response: 422 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0c7d167b-975a-4b17-880b-2450e229eaa3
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
Content-Length: 363

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations/cnv_f3c84767-972f-4894-8725-74e8f7c79d9c/messages","correlationId":"qa-0c7d167b-975a-4b17-880b-2450e229eaa3","errors":[{"field":"body","message":"1-2000 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-02a7bb77-84ba-46b1-8f10-c055ab637277

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02a7bb77-84ba-46b1-8f10-c055ab637277
Content-Type: application/json

--- request body ---
{"handle":"qa-22224885101b","password":"****"}

--- response: 200 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-02a7bb77-84ba-46b1-8f10-c055ab637277
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 325
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a5200cb4-2020-4773-84bc-3042aca9426e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-384eac41-c3be-4c45-bf25-6c2470639d64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-384eac41-c3be-4c45-bf25-6c2470639d64
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-384eac41-c3be-4c45-bf25-6c2470639d64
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
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-0fe16876-cd87-4ad3-80a1-0d8cce0b57d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0fe16876-cd87-4ad3-80a1-0d8cce0b57d2
Content-Type: application/json

--- request body ---
{"handle":"qa-22224885101b","password":"****"}

--- response: 401 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0fe16876-cd87-4ad3-80a1-0d8cce0b57d2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 320
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0fe16876-cd87-4ad3-80a1-0d8cce0b57d2"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ef739766-07dd-4c93-8dea-ec94fd59c066

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef739766-07dd-4c93-8dea-ec94fd59c066
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ef739766-07dd-4c93-8dea-ec94fd59c066
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-9e7f45fe-920c-4577-a848-80768ead250a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e7f45fe-920c-4577-a848-80768ead250a
Content-Type: application/json

--- request body ---
{"handle":"qa-1b4ae81ff66d","password":"****"}

--- response: 401 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9e7f45fe-920c-4577-a848-80768ead250a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 314
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9e7f45fe-920c-4577-a848-80768ead250a"}
```
