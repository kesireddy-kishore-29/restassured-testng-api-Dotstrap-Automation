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
| 1 | `POST /v1/accounts` | 201 | 305 | `qa-5bf3b9e9-57be-4a30-9394-c0d65324a65e` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-0e3acf2c-3b76-44ee-8047-38c7556da22c` |
| 3 | `POST /v1/auth/token` | 200 | 19 | `qa-1c77b8ff-afe5-4642-8795-cc104c191da7` |
| 4 | `POST /v1/conversations` | 201 | 29 | `qa-e13617da-68c2-4d52-a7c3-8b02383b611e` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 33 | `qa-274d0998-82ef-4dd0-a145-24881e8ec94c` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-87c64d4c-b6f3-44bb-bb09-159e22287613` |
| 7 | `GET /v1/conversations/{id}` | 200 | 15 | `qa-ce4ddb1c-a306-493a-bfe3-7a315fd031a3` |
| 8 | `POST /v1/conversations/{id}/read` | 200 | 21 | `qa-341d7370-8059-4a07-9e61-07b758ead088` |
| 9 | `GET /v1/conversations/{id}` | 200 | 7 | `qa-41727fa2-e68f-440d-821d-93c5104a6649` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-d57b3911-d11f-4aec-884e-071ab0a1ecbd` |
| 11 | `POST /v1/auth/token` | 401 | 9 | `qa-803ad50e-dfc3-4c76-bc8f-7e3a53cf168b` |
| 12 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-0cf36ad8-90eb-4f92-9a80-cab7ec1cf846` |
| 13 | `POST /v1/auth/token` | 401 | 5 | `qa-4e3fcba7-98f0-4e9f-9577-69cc9ad88912` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5bf3b9e9-57be-4a30-9394-c0d65324a65e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bf3b9e9-57be-4a30-9394-c0d65324a65e
Content-Type: application/json

--- request body ---
{"handle":"qa-ba1de48584eb","displayName":"QA ba1de48584eb","password":"****","region":"eu"}

--- response: 201 in 305 ms ---
Date: Thu, 03 Dec 2026 00:40:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-5bf3b9e9-57be-4a30-9394-c0d65324a65e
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
Location: /v1/accounts/qa-ba1de48584eb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_962d6df2-4a59-45bd-bfe8-6849e8d69c21","handle":"qa-ba1de48584eb","displayName":"QA ba1de48584eb","region":"eu","role":"user","createdAt":"2026-12-03T00:40:34.842552063Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0e3acf2c-3b76-44ee-8047-38c7556da22c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e3acf2c-3b76-44ee-8047-38c7556da22c
Content-Type: application/json

--- request body ---
{"handle":"qa-a1d536518f3c","displayName":"QA a1d536518f3c","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e3acf2c-3b76-44ee-8047-38c7556da22c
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
Location: /v1/accounts/qa-a1d536518f3c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1291639c-8848-4fe7-acfd-dbe189611a58","handle":"qa-a1d536518f3c","displayName":"QA a1d536518f3c","region":"eu","role":"user","createdAt":"2026-12-03T00:40:35.126863151Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1c77b8ff-afe5-4642-8795-cc104c191da7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c77b8ff-afe5-4642-8795-cc104c191da7
Content-Type: application/json

--- request body ---
{"handle":"qa-ba1de48584eb","password":"****"}

--- response: 200 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c77b8ff-afe5-4642-8795-cc104c191da7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_962d6df2-4a59-45bd-bfe8-6849e8d69c21"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e13617da-68c2-4d52-a7c3-8b02383b611e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e13617da-68c2-4d52-a7c3-8b02383b611e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a1d536518f3c","subject":"Updates","message":"First"}

--- response: 201 in 29 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-e13617da-68c2-4d52-a7c3-8b02383b611e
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
Location: /v1/conversations/cnv_31f3d691-c0a9-490b-9af8-18770e5967b7
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_31f3d691-c0a9-490b-9af8-18770e5967b7","subject":"Updates","status":"open","region":"eu","participants":["qa-ba1de48584eb","qa-a1d536518f3c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:35.247838442Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_31f3d691-c0a9-490b-9af8-18770e5967b7/messages
correlation: qa-274d0998-82ef-4dd0-a145-24881e8ec94c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-274d0998-82ef-4dd0-a145-24881e8ec94c
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 33 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-274d0998-82ef-4dd0-a145-24881e8ec94c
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

{"id":"msg_3f2d493b-cbdb-4546-907e-cb443cba06d0","conversationId":"cnv_31f3d691-c0a9-490b-9af8-18770e5967b7","sender":"qa-ba1de48584eb","body":"Second","createdAt":"2026-12-03T00:40:35.317429230Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-87c64d4c-b6f3-44bb-bb09-159e22287613

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87c64d4c-b6f3-44bb-bb09-159e22287613
Content-Type: application/json

--- request body ---
{"handle":"qa-a1d536518f3c","password":"****"}

--- response: 200 in 23 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-87c64d4c-b6f3-44bb-bb09-159e22287613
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1291639c-8848-4fe7-acfd-dbe189611a58"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_31f3d691-c0a9-490b-9af8-18770e5967b7
correlation: qa-ce4ddb1c-a306-493a-bfe3-7a315fd031a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce4ddb1c-a306-493a-bfe3-7a315fd031a3
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce4ddb1c-a306-493a-bfe3-7a315fd031a3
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

{"id":"cnv_31f3d691-c0a9-490b-9af8-18770e5967b7","subject":"Updates","status":"open","region":"eu","participants":["qa-ba1de48584eb","qa-a1d536518f3c"],"messageCount":2,"unreadCount":2,"createdAt":"2026-12-03T00:40:35.247838442Z"}
```

## 8. POST /v1/conversations/{id}/read

```text
#8 POST http://localhost:7070/v1/conversations/cnv_31f3d691-c0a9-490b-9af8-18770e5967b7/read
correlation: qa-341d7370-8059-4a07-9e61-07b758ead088

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-341d7370-8059-4a07-9e61-07b758ead088
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-341d7370-8059-4a07-9e61-07b758ead088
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

{"conversationId":"cnv_31f3d691-c0a9-490b-9af8-18770e5967b7","unreadCount":0}
```

## 9. GET /v1/conversations/{id}

```text
#9 GET http://localhost:7070/v1/conversations/cnv_31f3d691-c0a9-490b-9af8-18770e5967b7
correlation: qa-41727fa2-e68f-440d-821d-93c5104a6649

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41727fa2-e68f-440d-821d-93c5104a6649
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/json
X-Correlation-Id: qa-41727fa2-e68f-440d-821d-93c5104a6649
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

{"id":"cnv_31f3d691-c0a9-490b-9af8-18770e5967b7","subject":"Updates","status":"open","region":"eu","participants":["qa-ba1de48584eb","qa-a1d536518f3c"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-03T00:40:35.247838442Z"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d57b3911-d11f-4aec-884e-071ab0a1ecbd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d57b3911-d11f-4aec-884e-071ab0a1ecbd
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d57b3911-d11f-4aec-884e-071ab0a1ecbd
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
correlation: qa-803ad50e-dfc3-4c76-bc8f-7e3a53cf168b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-803ad50e-dfc3-4c76-bc8f-7e3a53cf168b
Content-Type: application/json

--- request body ---
{"handle":"qa-a1d536518f3c","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-803ad50e-dfc3-4c76-bc8f-7e3a53cf168b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-803ad50e-dfc3-4c76-bc8f-7e3a53cf168b"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0cf36ad8-90eb-4f92-9a80-cab7ec1cf846

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0cf36ad8-90eb-4f92-9a80-cab7ec1cf846
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0cf36ad8-90eb-4f92-9a80-cab7ec1cf846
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
correlation: qa-4e3fcba7-98f0-4e9f-9577-69cc9ad88912

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e3fcba7-98f0-4e9f-9577-69cc9ad88912
Content-Type: application/json

--- request body ---
{"handle":"qa-ba1de48584eb","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4e3fcba7-98f0-4e9f-9577-69cc9ad88912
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4e3fcba7-98f0-4e9f-9577-69cc9ad88912"}
```
