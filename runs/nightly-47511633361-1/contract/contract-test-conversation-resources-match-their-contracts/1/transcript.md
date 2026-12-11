# Transcript: Conversation, message, page and read-state match their schemas

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#conversationResourcesMatchTheirContracts` |
| Features | FEAT-CONTRACT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 324 | `qa-ebab10a3-bfd9-4113-970d-0ef0c0603de4` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-8644c3e4-ac1e-4247-830a-4c379ca02e3f` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-6bc4ed57-fbaf-4a7c-9e7f-2e63424f27f1` |
| 4 | `POST /v1/conversations` | 201 | 52 | `qa-5a27655b-212d-4107-8abe-21a8e10159e4` |
| 5 | `GET /v1/conversations` | 200 | 27 | `qa-6c61dd6e-e991-48d8-a424-457cd66df52e` |
| 6 | `GET /v1/conversations/{id}` | 200 | 22 | `qa-4b277f3b-3f1e-4d2d-ae42-d0fd8419302b` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 17 | `qa-32ffea83-7446-4c6b-a005-48a1b940e31d` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 13 | `qa-6cb2a6ec-c146-43c2-a2d8-edd374cdc338` |
| 9 | `POST /v1/auth/token` | 200 | 17 | `qa-28ec9544-5158-4296-89f7-44d4ff11cc60` |
| 10 | `POST /v1/conversations/{id}/read` | 200 | 13 | `qa-b96fcfaa-11cf-4f63-8ae0-6ff99c21e9af` |
| 11 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-dcff9d37-9149-4de4-9c64-2f0c4e576fc2` |
| 12 | `POST /v1/auth/token` | 401 | 10 | `qa-c0aad751-a71c-45d9-964c-169b61dbc01b` |
| 13 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-017befef-95a1-4138-9b76-c101868e4044` |
| 14 | `POST /v1/auth/token` | 401 | 12 | `qa-b408d075-618f-46d5-9b1b-cd6ba1d92484` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ebab10a3-bfd9-4113-970d-0ef0c0603de4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ebab10a3-bfd9-4113-970d-0ef0c0603de4
Content-Type: application/json

--- request body ---
{"handle":"qa-fdb66e3e82ef","displayName":"QA fdb66e3e82ef","password":"****","region":"eu"}

--- response: 201 in 324 ms ---
Date: Sat, 05 Dec 2026 10:53:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-ebab10a3-bfd9-4113-970d-0ef0c0603de4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-fdb66e3e82ef
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5595a8ea-533b-4497-ac64-95222aebd06e","handle":"qa-fdb66e3e82ef","displayName":"QA fdb66e3e82ef","region":"eu","role":"user","createdAt":"2026-12-05T10:53:47.382154420Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8644c3e4-ac1e-4247-830a-4c379ca02e3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8644c3e4-ac1e-4247-830a-4c379ca02e3f
Content-Type: application/json

--- request body ---
{"handle":"qa-bd2c49985702","displayName":"QA bd2c49985702","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Sat, 05 Dec 2026 10:53:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-8644c3e4-ac1e-4247-830a-4c379ca02e3f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Location: /v1/accounts/qa-bd2c49985702
X-Served-Region: eu
Content-Length: 181

{"id":"acc_17becc57-e1d9-42fd-b165-e4c11db1e13d","handle":"qa-bd2c49985702","displayName":"QA bd2c49985702","region":"eu","role":"user","createdAt":"2026-12-05T10:53:47.677776642Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6bc4ed57-fbaf-4a7c-9e7f-2e63424f27f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6bc4ed57-fbaf-4a7c-9e7f-2e63424f27f1
Content-Type: application/json

--- request body ---
{"handle":"qa-fdb66e3e82ef","password":"****"}

--- response: 200 in 26 ms ---
Date: Sat, 05 Dec 2026 10:53:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-6bc4ed57-fbaf-4a7c-9e7f-2e63424f27f1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5595a8ea-533b-4497-ac64-95222aebd06e"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5a27655b-212d-4107-8abe-21a8e10159e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a27655b-212d-4107-8abe-21a8e10159e4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bd2c49985702","subject":"Contract check","message":"Hello"}

--- response: 201 in 52 ms ---
Date: Sat, 05 Dec 2026 10:53:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a27655b-212d-4107-8abe-21a8e10159e4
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
Location: /v1/conversations/cnv_bff5de7f-1163-49e1-9458-d6c1f342d26e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_bff5de7f-1163-49e1-9458-d6c1f342d26e","subject":"Contract check","status":"open","region":"eu","participants":["qa-fdb66e3e82ef","qa-bd2c49985702"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:47.823880170Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-6c61dd6e-e991-48d8-a424-457cd66df52e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6c61dd6e-e991-48d8-a424-457cd66df52e
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Sat, 05 Dec 2026 10:53:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-6c61dd6e-e991-48d8-a424-457cd66df52e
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
Content-Length: 259

{"items":[{"id":"cnv_bff5de7f-1163-49e1-9458-d6c1f342d26e","subject":"Contract check","status":"open","region":"eu","participants":["qa-fdb66e3e82ef","qa-bd2c49985702"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:47.823880170Z"}],"total":1}
```

## 6. GET /v1/conversations/{id}

```text
#6 GET http://localhost:7070/v1/conversations/cnv_bff5de7f-1163-49e1-9458-d6c1f342d26e
correlation: qa-4b277f3b-3f1e-4d2d-ae42-d0fd8419302b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b277f3b-3f1e-4d2d-ae42-d0fd8419302b
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Sat, 05 Dec 2026 10:53:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b277f3b-3f1e-4d2d-ae42-d0fd8419302b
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
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_bff5de7f-1163-49e1-9458-d6c1f342d26e","subject":"Contract check","status":"open","region":"eu","participants":["qa-fdb66e3e82ef","qa-bd2c49985702"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:47.823880170Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_bff5de7f-1163-49e1-9458-d6c1f342d26e/messages
correlation: qa-32ffea83-7446-4c6b-a005-48a1b940e31d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32ffea83-7446-4c6b-a005-48a1b940e31d
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-32ffea83-7446-4c6b-a005-48a1b940e31d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 197

{"id":"msg_03f19fcf-d977-4d85-befd-cd47cf295a03","conversationId":"cnv_bff5de7f-1163-49e1-9458-d6c1f342d26e","sender":"qa-fdb66e3e82ef","body":"Second","createdAt":"2026-12-05T10:53:47.982185902Z"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_bff5de7f-1163-49e1-9458-d6c1f342d26e/messages
correlation: qa-6cb2a6ec-c146-43c2-a2d8-edd374cdc338

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6cb2a6ec-c146-43c2-a2d8-edd374cdc338
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-6cb2a6ec-c146-43c2-a2d8-edd374cdc338
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 416

{"items":[{"id":"msg_5e03cfc5-5978-4765-b121-bee1ab793788","conversationId":"cnv_bff5de7f-1163-49e1-9458-d6c1f342d26e","sender":"qa-fdb66e3e82ef","body":"Hello","createdAt":"2026-12-05T10:53:47.825179597Z"},{"id":"msg_03f19fcf-d977-4d85-befd-cd47cf295a03","conversationId":"cnv_bff5de7f-1163-49e1-9458-d6c1f342d26e","sender":"qa-fdb66e3e82ef","body":"Second","createdAt":"2026-12-05T10:53:47.982185902Z"}],"total":2}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-28ec9544-5158-4296-89f7-44d4ff11cc60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28ec9544-5158-4296-89f7-44d4ff11cc60
Content-Type: application/json

--- request body ---
{"handle":"qa-bd2c49985702","password":"****"}

--- response: 200 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-28ec9544-5158-4296-89f7-44d4ff11cc60
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_17becc57-e1d9-42fd-b165-e4c11db1e13d"}
```

## 10. POST /v1/conversations/{id}/read

```text
#10 POST http://localhost:7070/v1/conversations/cnv_bff5de7f-1163-49e1-9458-d6c1f342d26e/read
correlation: qa-b96fcfaa-11cf-4f63-8ae0-6ff99c21e9af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b96fcfaa-11cf-4f63-8ae0-6ff99c21e9af
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-b96fcfaa-11cf-4f63-8ae0-6ff99c21e9af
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
Content-Length: 77

{"conversationId":"cnv_bff5de7f-1163-49e1-9458-d6c1f342d26e","unreadCount":0}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dcff9d37-9149-4de4-9c64-2f0c4e576fc2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcff9d37-9149-4de4-9c64-2f0c4e576fc2
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dcff9d37-9149-4de4-9c64-2f0c4e576fc2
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

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-c0aad751-a71c-45d9-964c-169b61dbc01b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0aad751-a71c-45d9-964c-169b61dbc01b
Content-Type: application/json

--- request body ---
{"handle":"qa-bd2c49985702","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c0aad751-a71c-45d9-964c-169b61dbc01b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c0aad751-a71c-45d9-964c-169b61dbc01b"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-017befef-95a1-4138-9b76-c101868e4044

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-017befef-95a1-4138-9b76-c101868e4044
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: text/plain
X-Correlation-Id: qa-017befef-95a1-4138-9b76-c101868e4044
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 10
X-Served-Region: eu
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-b408d075-618f-46d5-9b1b-cd6ba1d92484

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b408d075-618f-46d5-9b1b-cd6ba1d92484
Content-Type: application/json

--- request body ---
{"handle":"qa-fdb66e3e82ef","password":"****"}

--- response: 401 in 12 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b408d075-618f-46d5-9b1b-cd6ba1d92484
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b408d075-618f-46d5-9b1b-cd6ba1d92484"}
```
