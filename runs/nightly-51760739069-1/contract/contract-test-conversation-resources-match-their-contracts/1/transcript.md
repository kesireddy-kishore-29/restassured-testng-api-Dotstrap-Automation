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
| 1 | `POST /v1/accounts` | 201 | 9 | `qa-f7ced3d2-81d2-4fe4-8a03-fce9422e9c1f` |
| 2 | `POST /v1/accounts` | 201 | 7 | `qa-6f75531d-c171-4301-8b86-8e393a5512f4` |
| 3 | `POST /v1/auth/token` | 200 | 14 | `qa-c0266084-0acd-4ddf-b5dd-b5b69986c3ff` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-262177e2-95dc-46bf-9103-828f0741c14e` |
| 5 | `GET /v1/conversations` | 200 | 21 | `qa-db06c9b1-c1dc-4d44-9367-1ce6d52a5b90` |
| 6 | `GET /v1/conversations/{id}` | 200 | 29 | `qa-f73659b1-7b23-4bbb-b594-9b525e221ca1` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 8 | `qa-991c01b8-3278-46f2-a159-7d56fe44320e` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 8 | `qa-382d7bee-318d-4303-9a43-f5ab7a1b0757` |
| 9 | `POST /v1/auth/token` | 200 | 17 | `qa-6a0685c0-a8f8-4299-b2bf-0bb068d348a5` |
| 10 | `POST /v1/conversations/{id}/read` | 200 | 8 | `qa-8b7b654e-549e-4d57-9444-8b502dbc2e78` |
| 11 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-6e5bf219-1c13-44ca-8f0b-93d627c561e5` |
| 12 | `POST /v1/auth/token` | 401 | 5 | `qa-406ace30-2f9a-449f-b7d4-4705c8622098` |
| 13 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-362221a0-8209-46e2-922c-2bb9f36d62da` |
| 14 | `POST /v1/auth/token` | 401 | 5 | `qa-fe33afe5-e131-46d3-af95-6e7d5b1d7669` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f7ced3d2-81d2-4fe4-8a03-fce9422e9c1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7ced3d2-81d2-4fe4-8a03-fce9422e9c1f
Content-Type: application/json

--- request body ---
{"handle":"qa-4fe72632a895","displayName":"QA 4fe72632a895","password":"****","region":"eu"}

--- response: 201 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-f7ced3d2-81d2-4fe4-8a03-fce9422e9c1f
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
Location: /v1/accounts/qa-4fe72632a895
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ba5282b5-799b-4e47-8776-c5098d34fca3","handle":"qa-4fe72632a895","displayName":"QA 4fe72632a895","region":"eu","role":"user","createdAt":"2026-12-25T09:11:16.246045290Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6f75531d-c171-4301-8b86-8e393a5512f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f75531d-c171-4301-8b86-8e393a5512f4
Content-Type: application/json

--- request body ---
{"handle":"qa-8ef5abe1b028","displayName":"QA 8ef5abe1b028","password":"****","region":"eu"}

--- response: 201 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f75531d-c171-4301-8b86-8e393a5512f4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 282
RateLimit-Reset: 6
Location: /v1/accounts/qa-8ef5abe1b028
X-Served-Region: eu
Content-Length: 181

{"id":"acc_22d726f5-2b15-4c60-aea8-d31f327a88d3","handle":"qa-8ef5abe1b028","displayName":"QA 8ef5abe1b028","region":"eu","role":"user","createdAt":"2026-12-25T09:11:16.259937974Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c0266084-0acd-4ddf-b5dd-b5b69986c3ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0266084-0acd-4ddf-b5dd-b5b69986c3ff
Content-Type: application/json

--- request body ---
{"handle":"qa-4fe72632a895","password":"****"}

--- response: 200 in 14 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0266084-0acd-4ddf-b5dd-b5b69986c3ff
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 279
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ba5282b5-799b-4e47-8776-c5098d34fca3"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-262177e2-95dc-46bf-9103-828f0741c14e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-262177e2-95dc-46bf-9103-828f0741c14e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8ef5abe1b028","subject":"Contract check","message":"Hello"}

--- response: 201 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-262177e2-95dc-46bf-9103-828f0741c14e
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
Location: /v1/conversations/cnv_a3e1d017-c531-4e40-bceb-543242666a94
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a3e1d017-c531-4e40-bceb-543242666a94","subject":"Contract check","status":"open","region":"eu","participants":["qa-4fe72632a895","qa-8ef5abe1b028"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:16.295692037Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-db06c9b1-c1dc-4d44-9367-1ce6d52a5b90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db06c9b1-c1dc-4d44-9367-1ce6d52a5b90
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-db06c9b1-c1dc-4d44-9367-1ce6d52a5b90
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

{"items":[{"id":"cnv_a3e1d017-c531-4e40-bceb-543242666a94","subject":"Contract check","status":"open","region":"eu","participants":["qa-4fe72632a895","qa-8ef5abe1b028"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:16.295692037Z"}],"total":1}
```

## 6. GET /v1/conversations/{id}

```text
#6 GET http://localhost:7070/v1/conversations/cnv_a3e1d017-c531-4e40-bceb-543242666a94
correlation: qa-f73659b1-7b23-4bbb-b594-9b525e221ca1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f73659b1-7b23-4bbb-b594-9b525e221ca1
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-f73659b1-7b23-4bbb-b594-9b525e221ca1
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

{"id":"cnv_a3e1d017-c531-4e40-bceb-543242666a94","subject":"Contract check","status":"open","region":"eu","participants":["qa-4fe72632a895","qa-8ef5abe1b028"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:16.295692037Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_a3e1d017-c531-4e40-bceb-543242666a94/messages
correlation: qa-991c01b8-3278-46f2-a159-7d56fe44320e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-991c01b8-3278-46f2-a159-7d56fe44320e
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-991c01b8-3278-46f2-a159-7d56fe44320e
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

{"id":"msg_e786d346-42a6-4575-bb36-91194c4fbf42","conversationId":"cnv_a3e1d017-c531-4e40-bceb-543242666a94","sender":"qa-4fe72632a895","body":"Second","createdAt":"2026-12-25T09:11:16.393670935Z"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_a3e1d017-c531-4e40-bceb-543242666a94/messages
correlation: qa-382d7bee-318d-4303-9a43-f5ab7a1b0757

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-382d7bee-318d-4303-9a43-f5ab7a1b0757
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-382d7bee-318d-4303-9a43-f5ab7a1b0757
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

{"items":[{"id":"msg_76a8666d-31ba-4c6f-b6d8-5beaf5a6a6c8","conversationId":"cnv_a3e1d017-c531-4e40-bceb-543242666a94","sender":"qa-4fe72632a895","body":"Hello","createdAt":"2026-12-25T09:11:16.295698506Z"},{"id":"msg_e786d346-42a6-4575-bb36-91194c4fbf42","conversationId":"cnv_a3e1d017-c531-4e40-bceb-543242666a94","sender":"qa-4fe72632a895","body":"Second","createdAt":"2026-12-25T09:11:16.393670935Z"}],"total":2}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-6a0685c0-a8f8-4299-b2bf-0bb068d348a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a0685c0-a8f8-4299-b2bf-0bb068d348a5
Content-Type: application/json

--- request body ---
{"handle":"qa-8ef5abe1b028","password":"****"}

--- response: 200 in 17 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a0685c0-a8f8-4299-b2bf-0bb068d348a5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 276
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_22d726f5-2b15-4c60-aea8-d31f327a88d3"}
```

## 10. POST /v1/conversations/{id}/read

```text
#10 POST http://localhost:7070/v1/conversations/cnv_a3e1d017-c531-4e40-bceb-543242666a94/read
correlation: qa-8b7b654e-549e-4d57-9444-8b502dbc2e78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b7b654e-549e-4d57-9444-8b502dbc2e78
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b7b654e-549e-4d57-9444-8b502dbc2e78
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

{"conversationId":"cnv_a3e1d017-c531-4e40-bceb-543242666a94","unreadCount":0}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6e5bf219-1c13-44ca-8f0b-93d627c561e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e5bf219-1c13-44ca-8f0b-93d627c561e5
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6e5bf219-1c13-44ca-8f0b-93d627c561e5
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
correlation: qa-406ace30-2f9a-449f-b7d4-4705c8622098

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-406ace30-2f9a-449f-b7d4-4705c8622098
Content-Type: application/json

--- request body ---
{"handle":"qa-8ef5abe1b028","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-406ace30-2f9a-449f-b7d4-4705c8622098
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 274
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-406ace30-2f9a-449f-b7d4-4705c8622098"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-362221a0-8209-46e2-922c-2bb9f36d62da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-362221a0-8209-46e2-922c-2bb9f36d62da
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-362221a0-8209-46e2-922c-2bb9f36d62da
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
correlation: qa-fe33afe5-e131-46d3-af95-6e7d5b1d7669

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe33afe5-e131-46d3-af95-6e7d5b1d7669
Content-Type: application/json

--- request body ---
{"handle":"qa-4fe72632a895","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fe33afe5-e131-46d3-af95-6e7d5b1d7669
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 273
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fe33afe5-e131-46d3-af95-6e7d5b1d7669"}
```
