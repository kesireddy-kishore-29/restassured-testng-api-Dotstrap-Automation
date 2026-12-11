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
| 1 | `POST /v1/accounts` | 201 | 471 | `qa-887c8af4-e194-4495-b65e-f26e33f4eeb8` |
| 2 | `POST /v1/accounts` | 201 | 213 | `qa-6772fdf4-4e3c-4074-84be-5d9431bb2588` |
| 3 | `POST /v1/auth/token` | 200 | 43 | `qa-a3285262-0c33-4f8c-a2b5-10a09fa5660a` |
| 4 | `POST /v1/conversations` | 201 | 81 | `qa-9d93f74d-37aa-4145-81df-84e075c3db2e` |
| 5 | `GET /v1/conversations` | 200 | 40 | `qa-1d519f33-5a14-44f3-8c14-82e49d52528c` |
| 6 | `GET /v1/conversations/{id}` | 200 | 29 | `qa-05815b52-62f9-4ed5-bf66-ebb754bbe28a` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 36 | `qa-408f4919-fece-406d-9d9f-7f1601cb793f` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 20 | `qa-a96157ef-6d35-4563-99b3-b57780df4b87` |
| 9 | `POST /v1/auth/token` | 200 | 37 | `qa-b14a9f12-dca0-4158-94ee-ab9eeea258cf` |
| 10 | `POST /v1/conversations/{id}/read` | 200 | 16 | `qa-61530ef3-5453-4db6-80ca-81eecdcad87f` |
| 11 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-a171bdcd-34a7-409f-a3f9-a36836205501` |
| 12 | `POST /v1/auth/token` | 401 | 13 | `qa-751ec4d4-6699-4b5f-b420-8588e0f24fd7` |
| 13 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-e7c9d41a-4209-4f3f-8696-c7ae52e1af8c` |
| 14 | `POST /v1/auth/token` | 401 | 22 | `qa-76d432eb-88f7-4d9a-b9d6-3f6ae45a5459` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-887c8af4-e194-4495-b65e-f26e33f4eeb8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-887c8af4-e194-4495-b65e-f26e33f4eeb8
Content-Type: application/json

--- request body ---
{"handle":"qa-d4ff61c02f15","displayName":"QA d4ff61c02f15","password":"****","region":"eu"}

--- response: 201 in 471 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-887c8af4-e194-4495-b65e-f26e33f4eeb8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-d4ff61c02f15
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f1dd6073-0ded-4880-b747-b295494168fb","handle":"qa-d4ff61c02f15","displayName":"QA d4ff61c02f15","region":"eu","role":"user","createdAt":"2026-12-04T03:19:51.452034949Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6772fdf4-4e3c-4074-84be-5d9431bb2588

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6772fdf4-4e3c-4074-84be-5d9431bb2588
Content-Type: application/json

--- request body ---
{"handle":"qa-314b205c21f0","displayName":"QA 314b205c21f0","password":"****","region":"eu"}

--- response: 201 in 213 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-6772fdf4-4e3c-4074-84be-5d9431bb2588
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-314b205c21f0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e5193961-8431-4f17-9c7a-80a52df38d9e","handle":"qa-314b205c21f0","displayName":"QA 314b205c21f0","region":"eu","role":"user","createdAt":"2026-12-04T03:19:52.051004069Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a3285262-0c33-4f8c-a2b5-10a09fa5660a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3285262-0c33-4f8c-a2b5-10a09fa5660a
Content-Type: application/json

--- request body ---
{"handle":"qa-d4ff61c02f15","password":"****"}

--- response: 200 in 43 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3285262-0c33-4f8c-a2b5-10a09fa5660a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f1dd6073-0ded-4880-b747-b295494168fb"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9d93f74d-37aa-4145-81df-84e075c3db2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d93f74d-37aa-4145-81df-84e075c3db2e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-314b205c21f0","subject":"Contract check","message":"Hello"}

--- response: 201 in 81 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d93f74d-37aa-4145-81df-84e075c3db2e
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
Location: /v1/conversations/cnv_5c72c201-3ef7-46a8-8c00-de0590a0dcae
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5c72c201-3ef7-46a8-8c00-de0590a0dcae","subject":"Contract check","status":"open","region":"eu","participants":["qa-d4ff61c02f15","qa-314b205c21f0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:52.211327288Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-1d519f33-5a14-44f3-8c14-82e49d52528c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d519f33-5a14-44f3-8c14-82e49d52528c
Content-Type: application/json

--- response: 200 in 40 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d519f33-5a14-44f3-8c14-82e49d52528c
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

{"items":[{"id":"cnv_5c72c201-3ef7-46a8-8c00-de0590a0dcae","subject":"Contract check","status":"open","region":"eu","participants":["qa-d4ff61c02f15","qa-314b205c21f0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:52.211327288Z"}],"total":1}
```

## 6. GET /v1/conversations/{id}

```text
#6 GET http://localhost:7070/v1/conversations/cnv_5c72c201-3ef7-46a8-8c00-de0590a0dcae
correlation: qa-05815b52-62f9-4ed5-bf66-ebb754bbe28a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05815b52-62f9-4ed5-bf66-ebb754bbe28a
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-05815b52-62f9-4ed5-bf66-ebb754bbe28a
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

{"id":"cnv_5c72c201-3ef7-46a8-8c00-de0590a0dcae","subject":"Contract check","status":"open","region":"eu","participants":["qa-d4ff61c02f15","qa-314b205c21f0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:52.211327288Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_5c72c201-3ef7-46a8-8c00-de0590a0dcae/messages
correlation: qa-408f4919-fece-406d-9d9f-7f1601cb793f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-408f4919-fece-406d-9d9f-7f1601cb793f
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 36 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-408f4919-fece-406d-9d9f-7f1601cb793f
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

{"id":"msg_e0b544d4-94a7-4396-b1cb-ef0720513714","conversationId":"cnv_5c72c201-3ef7-46a8-8c00-de0590a0dcae","sender":"qa-d4ff61c02f15","body":"Second","createdAt":"2026-12-04T03:19:52.479319936Z"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_5c72c201-3ef7-46a8-8c00-de0590a0dcae/messages
correlation: qa-a96157ef-6d35-4563-99b3-b57780df4b87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a96157ef-6d35-4563-99b3-b57780df4b87
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-a96157ef-6d35-4563-99b3-b57780df4b87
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

{"items":[{"id":"msg_44bbd695-2297-4209-a01b-b83c92b6d53a","conversationId":"cnv_5c72c201-3ef7-46a8-8c00-de0590a0dcae","sender":"qa-d4ff61c02f15","body":"Hello","createdAt":"2026-12-04T03:19:52.211622860Z"},{"id":"msg_e0b544d4-94a7-4396-b1cb-ef0720513714","conversationId":"cnv_5c72c201-3ef7-46a8-8c00-de0590a0dcae","sender":"qa-d4ff61c02f15","body":"Second","createdAt":"2026-12-04T03:19:52.479319936Z"}],"total":2}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-b14a9f12-dca0-4158-94ee-ab9eeea258cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b14a9f12-dca0-4158-94ee-ab9eeea258cf
Content-Type: application/json

--- request body ---
{"handle":"qa-314b205c21f0","password":"****"}

--- response: 200 in 37 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-b14a9f12-dca0-4158-94ee-ab9eeea258cf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e5193961-8431-4f17-9c7a-80a52df38d9e"}
```

## 10. POST /v1/conversations/{id}/read

```text
#10 POST http://localhost:7070/v1/conversations/cnv_5c72c201-3ef7-46a8-8c00-de0590a0dcae/read
correlation: qa-61530ef3-5453-4db6-80ca-81eecdcad87f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61530ef3-5453-4db6-80ca-81eecdcad87f
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-61530ef3-5453-4db6-80ca-81eecdcad87f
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

{"conversationId":"cnv_5c72c201-3ef7-46a8-8c00-de0590a0dcae","unreadCount":0}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a171bdcd-34a7-409f-a3f9-a36836205501

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a171bdcd-34a7-409f-a3f9-a36836205501
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a171bdcd-34a7-409f-a3f9-a36836205501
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
correlation: qa-751ec4d4-6699-4b5f-b420-8588e0f24fd7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-751ec4d4-6699-4b5f-b420-8588e0f24fd7
Content-Type: application/json

--- request body ---
{"handle":"qa-314b205c21f0","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-751ec4d4-6699-4b5f-b420-8588e0f24fd7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-751ec4d4-6699-4b5f-b420-8588e0f24fd7"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e7c9d41a-4209-4f3f-8696-c7ae52e1af8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7c9d41a-4209-4f3f-8696-c7ae52e1af8c
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e7c9d41a-4209-4f3f-8696-c7ae52e1af8c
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
correlation: qa-76d432eb-88f7-4d9a-b9d6-3f6ae45a5459

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76d432eb-88f7-4d9a-b9d6-3f6ae45a5459
Content-Type: application/json

--- request body ---
{"handle":"qa-d4ff61c02f15","password":"****"}

--- response: 401 in 22 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-76d432eb-88f7-4d9a-b9d6-3f6ae45a5459
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-76d432eb-88f7-4d9a-b9d6-3f6ae45a5459"}
```
