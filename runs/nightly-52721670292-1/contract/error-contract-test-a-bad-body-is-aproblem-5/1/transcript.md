# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[5]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-b4d2dda2-4685-4ba8-8095-febeeaafdf5d` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-c084fcd2-b4ad-45cd-99da-5ac1531cdee3` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-ab3a6819-4187-4edb-a7a5-14ab0bd35e6e` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-40dd8d0d-fa0c-45ba-9bde-bda2a67a2894` |
| 5 | `POST /v1/accounts` | 422 | 17 | `qa-b0243ae4-b596-43fd-94c3-7710706f12de` |
| 6 | `POST /v1/auth/token` | 200 | 36 | `qa-cd5ff960-e3d0-4660-80bc-5b24583068d8` |
| 7 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-7291e1db-9d3f-44c9-a878-51968c35c86e` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-5e3971d9-591c-4e43-be35-2057f7d032c8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-d6e16778-e26f-4d80-b33f-e29a071890bd` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-ddea7f4a-6a34-4ea9-92b2-92e8757597ef` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b4d2dda2-4685-4ba8-8095-febeeaafdf5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4d2dda2-4685-4ba8-8095-febeeaafdf5d
Content-Type: application/json

--- request body ---
{"handle":"qa-828b94eecf37","displayName":"QA 828b94eecf37","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4d2dda2-4685-4ba8-8095-febeeaafdf5d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 507
RateLimit-Reset: 9
Location: /v1/accounts/qa-828b94eecf37
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6178506c-f935-456d-9f3a-a74dba39f824","handle":"qa-828b94eecf37","displayName":"QA 828b94eecf37","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.049800580Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c084fcd2-b4ad-45cd-99da-5ac1531cdee3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c084fcd2-b4ad-45cd-99da-5ac1531cdee3
Content-Type: application/json

--- request body ---
{"handle":"qa-8d90f2946388","displayName":"QA 8d90f2946388","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-c084fcd2-b4ad-45cd-99da-5ac1531cdee3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 497
RateLimit-Reset: 9
Location: /v1/accounts/qa-8d90f2946388
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e6b96ff2-6782-4f70-b560-4da4c52a0321","handle":"qa-8d90f2946388","displayName":"QA 8d90f2946388","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.094961548Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ab3a6819-4187-4edb-a7a5-14ab0bd35e6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab3a6819-4187-4edb-a7a5-14ab0bd35e6e
Content-Type: application/json

--- request body ---
{"handle":"qa-828b94eecf37","password":"****"}

--- response: 200 in 39 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab3a6819-4187-4edb-a7a5-14ab0bd35e6e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 484
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6178506c-f935-456d-9f3a-a74dba39f824"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-40dd8d0d-fa0c-45ba-9bde-bda2a67a2894

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40dd8d0d-fa0c-45ba-9bde-bda2a67a2894
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8d90f2946388","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-40dd8d0d-fa0c-45ba-9bde-bda2a67a2894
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
Location: /v1/conversations/cnv_dc55c787-4aec-4852-af86-bf1a4add7fd7
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_dc55c787-4aec-4852-af86-bf1a4add7fd7","subject":"Error contract","status":"open","region":"eu","participants":["qa-828b94eecf37","qa-8d90f2946388"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:18.176699147Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-b0243ae4-b596-43fd-94c3-7710706f12de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0243ae4-b596-43fd-94c3-7710706f12de
Content-Type: application/json

--- request body ---
{"handle":"ab","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 17 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b0243ae4-b596-43fd-94c3-7710706f12de
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 477
RateLimit-Reset: 9
Content-Length: 338

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-b0243ae4-b596-43fd-94c3-7710706f12de","errors":[{"field":"handle","message":"3-30 characters: a-z, 0-9 and '-', not starting with '-'"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-cd5ff960-e3d0-4660-80bc-5b24583068d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd5ff960-e3d0-4660-80bc-5b24583068d8
Content-Type: application/json

--- request body ---
{"handle":"qa-8d90f2946388","password":"****"}

--- response: 200 in 36 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd5ff960-e3d0-4660-80bc-5b24583068d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 465
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e6b96ff2-6782-4f70-b560-4da4c52a0321"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7291e1db-9d3f-44c9-a878-51968c35c86e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7291e1db-9d3f-44c9-a878-51968c35c86e
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7291e1db-9d3f-44c9-a878-51968c35c86e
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
correlation: qa-5e3971d9-591c-4e43-be35-2057f7d032c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e3971d9-591c-4e43-be35-2057f7d032c8
Content-Type: application/json

--- request body ---
{"handle":"qa-8d90f2946388","password":"****"}

--- response: 401 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5e3971d9-591c-4e43-be35-2057f7d032c8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 458
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5e3971d9-591c-4e43-be35-2057f7d032c8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d6e16778-e26f-4d80-b33f-e29a071890bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6e16778-e26f-4d80-b33f-e29a071890bd
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d6e16778-e26f-4d80-b33f-e29a071890bd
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

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-ddea7f4a-6a34-4ea9-92b2-92e8757597ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ddea7f4a-6a34-4ea9-92b2-92e8757597ef
Content-Type: application/json

--- request body ---
{"handle":"qa-828b94eecf37","password":"****"}

--- response: 401 in 19 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ddea7f4a-6a34-4ea9-92b2-92e8757597ef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 450
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ddea7f4a-6a34-4ea9-92b2-92e8757597ef"}
```
