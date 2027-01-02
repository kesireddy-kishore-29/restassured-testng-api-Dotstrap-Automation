# Transcript: Unread counts follow messages and reset when read

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.ConversationsTest#unreadCountFollowsMessagesAndResetsOnRead` |
| Features | FEAT-CONV-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 13 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 366 | `qa-ebf7b214-0d7c-4f2c-b772-252c864d710e` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-246db6d3-fdc6-4541-a112-6cadc22af8f8` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-1e65e0b2-cb6e-445c-8205-8d873bb39bea` |
| 4 | `POST /v1/conversations` | 201 | 50 | `qa-d3ff7e54-d7c5-426d-95f0-7820b1e2ca89` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 61 | `qa-68cf43fa-002e-4c26-a5ec-a3627533628b` |
| 6 | `POST /v1/auth/token` | 200 | 20 | `qa-384a1219-166b-41de-84dd-2a6005939efb` |
| 7 | `GET /v1/conversations/{id}` | 200 | 11 | `qa-d210b3be-9467-43ce-84b9-43703065e618` |
| 8 | `POST /v1/conversations/{id}/read` | 200 | 15 | `qa-24fa3e20-c716-4e86-8b29-9efd25600305` |
| 9 | `GET /v1/conversations/{id}` | 200 | 14 | `qa-e9ea8d84-8c79-4f20-932b-3d32c16e22f6` |
| 10 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-cc1ed6e6-3cdc-4606-9ca9-160b6ed8702e` |
| 11 | `POST /v1/auth/token` | 401 | 10 | `qa-107729ee-2c61-40e7-b142-6646fe9e80fe` |
| 12 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-b089f8c7-e1e0-4170-9fd9-0430e2d1b24b` |
| 13 | `POST /v1/auth/token` | 401 | 8 | `qa-b235ed59-379b-4e70-8ade-10a464e1e812` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ebf7b214-0d7c-4f2c-b772-252c864d710e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ebf7b214-0d7c-4f2c-b772-252c864d710e
Content-Type: application/json

--- request body ---
{"handle":"qa-6b9c7b6fde7c","displayName":"QA 6b9c7b6fde7c","password":"****","region":"eu"}

--- response: 201 in 366 ms ---
Date: Sat, 02 Jan 2027 09:19:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-ebf7b214-0d7c-4f2c-b772-252c864d710e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 11
Location: /v1/accounts/qa-6b9c7b6fde7c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_562e6ee1-6797-416d-ba3c-1ffb63b99e77","handle":"qa-6b9c7b6fde7c","displayName":"QA 6b9c7b6fde7c","region":"eu","role":"user","createdAt":"2027-01-02T09:19:30.789683975Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-246db6d3-fdc6-4541-a112-6cadc22af8f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-246db6d3-fdc6-4541-a112-6cadc22af8f8
Content-Type: application/json

--- request body ---
{"handle":"qa-60ea17bf40fe","displayName":"QA 60ea17bf40fe","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-246db6d3-fdc6-4541-a112-6cadc22af8f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Location: /v1/accounts/qa-60ea17bf40fe
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0cafa53a-9445-4adf-b1af-806c2afa61d9","handle":"qa-60ea17bf40fe","displayName":"QA 60ea17bf40fe","region":"eu","role":"user","createdAt":"2027-01-02T09:19:31.143909505Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1e65e0b2-cb6e-445c-8205-8d873bb39bea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e65e0b2-cb6e-445c-8205-8d873bb39bea
Content-Type: application/json

--- request body ---
{"handle":"qa-6b9c7b6fde7c","password":"****"}

--- response: 200 in 39 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e65e0b2-cb6e-445c-8205-8d873bb39bea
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_562e6ee1-6797-416d-ba3c-1ffb63b99e77"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d3ff7e54-d7c5-426d-95f0-7820b1e2ca89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3ff7e54-d7c5-426d-95f0-7820b1e2ca89
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-60ea17bf40fe","subject":"Updates","message":"First"}

--- response: 201 in 50 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3ff7e54-d7c5-426d-95f0-7820b1e2ca89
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
Location: /v1/conversations/cnv_218c273a-6efd-45fe-9f4a-7e79e84ca2a8
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_218c273a-6efd-45fe-9f4a-7e79e84ca2a8","subject":"Updates","status":"open","region":"eu","participants":["qa-6b9c7b6fde7c","qa-60ea17bf40fe"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:19:31.272523879Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_218c273a-6efd-45fe-9f4a-7e79e84ca2a8/messages
correlation: qa-68cf43fa-002e-4c26-a5ec-a3627533628b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68cf43fa-002e-4c26-a5ec-a3627533628b
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 61 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-68cf43fa-002e-4c26-a5ec-a3627533628b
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
Content-Length: 197

{"id":"msg_bdacd685-2162-4bb6-ba3e-6921986743bb","conversationId":"cnv_218c273a-6efd-45fe-9f4a-7e79e84ca2a8","sender":"qa-6b9c7b6fde7c","body":"Second","createdAt":"2027-01-02T09:19:31.427397109Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-384a1219-166b-41de-84dd-2a6005939efb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-384a1219-166b-41de-84dd-2a6005939efb
Content-Type: application/json

--- request body ---
{"handle":"qa-60ea17bf40fe","password":"****"}

--- response: 200 in 20 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-384a1219-166b-41de-84dd-2a6005939efb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0cafa53a-9445-4adf-b1af-806c2afa61d9"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_218c273a-6efd-45fe-9f4a-7e79e84ca2a8
correlation: qa-d210b3be-9467-43ce-84b9-43703065e618

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d210b3be-9467-43ce-84b9-43703065e618
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-d210b3be-9467-43ce-84b9-43703065e618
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
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_218c273a-6efd-45fe-9f4a-7e79e84ca2a8","subject":"Updates","status":"open","region":"eu","participants":["qa-6b9c7b6fde7c","qa-60ea17bf40fe"],"messageCount":2,"unreadCount":2,"createdAt":"2027-01-02T09:19:31.272523879Z"}
```

## 8. POST /v1/conversations/{id}/read

```text
#8 POST http://localhost:7070/v1/conversations/cnv_218c273a-6efd-45fe-9f4a-7e79e84ca2a8/read
correlation: qa-24fa3e20-c716-4e86-8b29-9efd25600305

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24fa3e20-c716-4e86-8b29-9efd25600305
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-24fa3e20-c716-4e86-8b29-9efd25600305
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
Content-Length: 77

{"conversationId":"cnv_218c273a-6efd-45fe-9f4a-7e79e84ca2a8","unreadCount":0}
```

## 9. GET /v1/conversations/{id}

```text
#9 GET http://localhost:7070/v1/conversations/cnv_218c273a-6efd-45fe-9f4a-7e79e84ca2a8
correlation: qa-e9ea8d84-8c79-4f20-932b-3d32c16e22f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e9ea8d84-8c79-4f20-932b-3d32c16e22f6
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-e9ea8d84-8c79-4f20-932b-3d32c16e22f6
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
Content-Length: 230

{"id":"cnv_218c273a-6efd-45fe-9f4a-7e79e84ca2a8","subject":"Updates","status":"open","region":"eu","participants":["qa-6b9c7b6fde7c","qa-60ea17bf40fe"],"messageCount":2,"unreadCount":0,"createdAt":"2027-01-02T09:19:31.272523879Z"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cc1ed6e6-3cdc-4606-9ca9-160b6ed8702e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc1ed6e6-3cdc-4606-9ca9-160b6ed8702e
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cc1ed6e6-3cdc-4606-9ca9-160b6ed8702e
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-107729ee-2c61-40e7-b142-6646fe9e80fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-107729ee-2c61-40e7-b142-6646fe9e80fe
Content-Type: application/json

--- request body ---
{"handle":"qa-60ea17bf40fe","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-107729ee-2c61-40e7-b142-6646fe9e80fe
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-107729ee-2c61-40e7-b142-6646fe9e80fe"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b089f8c7-e1e0-4170-9fd9-0430e2d1b24b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b089f8c7-e1e0-4170-9fd9-0430e2d1b24b
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b089f8c7-e1e0-4170-9fd9-0430e2d1b24b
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
```

## 13. POST /v1/auth/token

```text
#13 POST http://localhost:7070/v1/auth/token
correlation: qa-b235ed59-379b-4e70-8ade-10a464e1e812

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b235ed59-379b-4e70-8ade-10a464e1e812
Content-Type: application/json

--- request body ---
{"handle":"qa-6b9c7b6fde7c","password":"****"}

--- response: 401 in 8 ms ---
Date: Sat, 02 Jan 2027 09:19:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b235ed59-379b-4e70-8ade-10a464e1e812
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b235ed59-379b-4e70-8ade-10a464e1e812"}
```
