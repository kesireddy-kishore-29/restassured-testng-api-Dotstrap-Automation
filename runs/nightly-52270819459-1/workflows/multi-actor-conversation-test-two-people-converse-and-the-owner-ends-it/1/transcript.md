# Transcript: Two people exchange messages; an outsider is kept out; closing stops the thread

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.MultiActorConversationTest#twoPeopleConverseAndTheOwnerEndsIt` |
| Features | FEAT-CONV-01, FEAT-CONV-02, FEAT-CONV-03, FEAT-AUTHZ-01, FEAT-REGION-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 33 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-aa16f52a-d9fc-4fe4-ac4c-2dc99cde09e1` |
| 2 | `POST /v1/accounts` | 201 | 11 | `qa-8ca53c52-1e59-4c99-9460-904e4b288539` |
| 3 | `POST /v1/accounts` | 201 | 7 | `qa-69010a26-c11a-4dbe-8076-bc592adbc268` |
| 4 | `POST /v1/auth/token` | 200 | 16 | `qa-5c56e7ff-69ed-42cb-a116-998285204f9d` |
| 5 | `POST /v1/conversations` | 201 | 10 | `qa-02395bf2-fea0-44cc-823e-54675d431b10` |
| 6 | `POST /v1/auth/token` | 200 | 12 | `qa-603f128f-6535-4e03-ac8e-6048633a4e95` |
| 7 | `GET /v1/conversations` | 200 | 12 | `qa-08c3acbb-a608-40de-913e-1e6d693e2b79` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 12 | `qa-9ad1dbf8-f99a-43c1-a1f6-a608117b5994` |
| 9 | `POST /v1/conversations/{id}/read` | 200 | 9 | `qa-db2c68bf-b74e-4c84-ae76-0b35dd0adbfb` |
| 10 | `GET /v1/conversations/{id}` | 200 | 7 | `qa-4b3b99b5-02f7-4f88-a298-37b1489db61e` |
| 11 | `POST /v1/conversations/{id}/messages` | 201 | 9 | `qa-ed352dd5-ee70-4555-b82a-71dd5c7d5734` |
| 12 | `POST /v1/conversations/{id}/messages` | 201 | 13 | `qa-dc5d78e5-e676-4b46-8b9e-c8e849fb6083` |
| 13 | `GET /v1/conversations/{id}` | 200 | 8 | `qa-037442ef-ff48-4ca6-8ac6-633db461eaec` |
| 14 | `GET /v1/conversations/{id}/messages` | 200 | 10 | `qa-3d40835b-3476-41b3-be06-fec344c9581f` |
| 15 | `GET /v1/credits/balance` | 200 | 3 | `qa-052030db-684c-42e2-bcb7-7c20dc79a23a` |
| 16 | `GET /v1/credits/balance` | 200 | 4 | `qa-861a49a2-b804-48c3-a6a0-1fc8ab726c85` |
| 17 | `POST /v1/auth/token` | 200 | 8 | `qa-58e5027e-f17e-4fcf-9315-2e3cc31fb2df` |
| 18 | `GET /v1/conversations/{id}` | 403 | 5 | `qa-1aeff213-b11e-49ec-a7ac-9cd1e4e94bab` |
| 19 | `GET /v1/conversations/{id}/messages` | 403 | 11 | `qa-b49e16ab-f388-4af6-aa9b-9ddf77107844` |
| 20 | `POST /v1/conversations/{id}/messages` | 403 | 6 | `qa-be28fa2d-8f79-4668-9e28-f56aba75ff38` |
| 21 | `GET /v1/conversations` | 200 | 7 | `qa-d736bf8f-4ad5-4c4e-ab62-d8eaaf75b56f` |
| 22 | `GET /v1/credits/balance` | 200 | 3 | `qa-51d5fe35-6c16-4e93-a2ff-4b8fde758557` |
| 23 | `POST /v1/conversations/{id}/close` | 200 | 3 | `qa-4954fbc9-71cd-4a2b-aa4e-12f2d2c108cc` |
| 24 | `POST /v1/conversations/{id}/close` | 200 | 4 | `qa-027868d5-6e73-4885-b781-bcceaf322c27` |
| 25 | `GET /v1/conversations/{id}/messages` | 200 | 4 | `qa-69341f7b-ddf9-4ef8-8f0b-a32ea2402863` |
| 26 | `POST /v1/conversations/{id}/messages` | 409 | 8 | `qa-5cad90a6-3b54-44f4-acff-5f2e3a929db0` |
| 27 | `GET /v1/credits/balance` | 200 | 4 | `qa-a7aced55-e851-4c2e-b695-97bee3eab965` |
| 28 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-3452ff39-817c-4270-9cb1-0a9e91001757` |
| 29 | `POST /v1/auth/token` | 401 | 3 | `qa-4a9ccef9-3c60-4d60-8946-4f99e9b0510b` |
| 30 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-af7ec5f2-e51f-4f37-b167-188707316623` |
| 31 | `POST /v1/auth/token` | 401 | 3 | `qa-36b86fe9-0e5a-421d-a79f-6d4c28aee9e2` |
| 32 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-a53a97c7-16f8-430c-aa88-deffc6d6f54d` |
| 33 | `POST /v1/auth/token` | 401 | 2 | `qa-f80f1b78-d9c8-4955-a098-75c14c4a73c9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-aa16f52a-d9fc-4fe4-ac4c-2dc99cde09e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa16f52a-d9fc-4fe4-ac4c-2dc99cde09e1
Content-Type: application/json

--- request body ---
{"handle":"qa-5efdac871eea","displayName":"QA 5efdac871eea","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa16f52a-d9fc-4fe4-ac4c-2dc99cde09e1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 10
Location: /v1/accounts/qa-5efdac871eea
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ab732492-b662-4a6d-a890-013161e803e7","handle":"qa-5efdac871eea","displayName":"QA 5efdac871eea","region":"eu","role":"user","createdAt":"2026-12-28T09:57:15.336040964Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8ca53c52-1e59-4c99-9460-904e4b288539

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ca53c52-1e59-4c99-9460-904e4b288539
Content-Type: application/json

--- request body ---
{"handle":"qa-744db0e5e7b5","displayName":"QA 744db0e5e7b5","password":"****","region":"us"}

--- response: 201 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ca53c52-1e59-4c99-9460-904e4b288539
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 10
Location: /v1/accounts/qa-744db0e5e7b5
X-Served-Region: us
Content-Length: 181

{"id":"acc_f1a6d08e-17a5-442c-851b-1ce99426b18d","handle":"qa-744db0e5e7b5","displayName":"QA 744db0e5e7b5","region":"us","role":"user","createdAt":"2026-12-28T09:57:15.352578255Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-69010a26-c11a-4dbe-8076-bc592adbc268

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69010a26-c11a-4dbe-8076-bc592adbc268
Content-Type: application/json

--- request body ---
{"handle":"qa-01dc693a9a5b","displayName":"QA 01dc693a9a5b","password":"****","region":"in"}

--- response: 201 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-69010a26-c11a-4dbe-8076-bc592adbc268
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 10
Location: /v1/accounts/qa-01dc693a9a5b
X-Served-Region: in
Content-Length: 181

{"id":"acc_efc437c8-9313-46b7-815b-d081665e2392","handle":"qa-01dc693a9a5b","displayName":"QA 01dc693a9a5b","region":"in","role":"user","createdAt":"2026-12-28T09:57:15.367625034Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-5c56e7ff-69ed-42cb-a116-998285204f9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c56e7ff-69ed-42cb-a116-998285204f9d
Content-Type: application/json

--- request body ---
{"handle":"qa-5efdac871eea","password":"****"}

--- response: 200 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c56e7ff-69ed-42cb-a116-998285204f9d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ab732492-b662-4a6d-a890-013161e803e7"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-02395bf2-fea0-44cc-823e-54675d431b10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02395bf2-fea0-44cc-823e-54675d431b10
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-744db0e5e7b5","subject":"Project kickoff","message":"Hi Ben, got a minute?"}

--- response: 201 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-02395bf2-fea0-44cc-823e-54675d431b10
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
Location: /v1/conversations/cnv_ebf392f8-5c89-414e-a458-b88d23777309
X-Data-Region: us
Content-Length: 238

{"id":"cnv_ebf392f8-5c89-414e-a458-b88d23777309","subject":"Project kickoff","status":"open","region":"us","participants":["qa-5efdac871eea","qa-744db0e5e7b5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:15.406918368Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-603f128f-6535-4e03-ac8e-6048633a4e95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-603f128f-6535-4e03-ac8e-6048633a4e95
Content-Type: application/json

--- request body ---
{"handle":"qa-744db0e5e7b5","password":"****"}

--- response: 200 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-603f128f-6535-4e03-ac8e-6048633a4e95
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f1a6d08e-17a5-442c-851b-1ce99426b18d"}
```

## 7. GET /v1/conversations

```text
#7 GET http://localhost:7070/v1/conversations
correlation: qa-08c3acbb-a608-40de-913e-1e6d693e2b79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08c3acbb-a608-40de-913e-1e6d693e2b79
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-08c3acbb-a608-40de-913e-1e6d693e2b79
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
X-Served-Region: us
Content-Length: 260

{"items":[{"id":"cnv_ebf392f8-5c89-414e-a458-b88d23777309","subject":"Project kickoff","status":"open","region":"us","participants":["qa-5efdac871eea","qa-744db0e5e7b5"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-28T09:57:15.406918368Z"}],"total":1}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_ebf392f8-5c89-414e-a458-b88d23777309/messages
correlation: qa-9ad1dbf8-f99a-43c1-a1f6-a608117b5994

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ad1dbf8-f99a-43c1-a1f6-a608117b5994
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ad1dbf8-f99a-43c1-a1f6-a608117b5994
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
X-Served-Region: us
Content-Length: 234

{"items":[{"id":"msg_b0b92395-25b8-4a4a-a2b1-1af9ceb1ec0a","conversationId":"cnv_ebf392f8-5c89-414e-a458-b88d23777309","sender":"qa-5efdac871eea","body":"Hi Ben, got a minute?","createdAt":"2026-12-28T09:57:15.406936328Z"}],"total":1}
```

## 9. POST /v1/conversations/{id}/read

```text
#9 POST http://localhost:7070/v1/conversations/cnv_ebf392f8-5c89-414e-a458-b88d23777309/read
correlation: qa-db2c68bf-b74e-4c84-ae76-0b35dd0adbfb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db2c68bf-b74e-4c84-ae76-0b35dd0adbfb
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-db2c68bf-b74e-4c84-ae76-0b35dd0adbfb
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
X-Served-Region: us
Content-Length: 77

{"conversationId":"cnv_ebf392f8-5c89-414e-a458-b88d23777309","unreadCount":0}
```

## 10. GET /v1/conversations/{id}

```text
#10 GET http://localhost:7070/v1/conversations/cnv_ebf392f8-5c89-414e-a458-b88d23777309
correlation: qa-4b3b99b5-02f7-4f88-a298-37b1489db61e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b3b99b5-02f7-4f88-a298-37b1489db61e
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b3b99b5-02f7-4f88-a298-37b1489db61e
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
X-Served-Region: us
X-Data-Region: us
Content-Length: 238

{"id":"cnv_ebf392f8-5c89-414e-a458-b88d23777309","subject":"Project kickoff","status":"open","region":"us","participants":["qa-5efdac871eea","qa-744db0e5e7b5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:15.406918368Z"}
```

## 11. POST /v1/conversations/{id}/messages

```text
#11 POST http://localhost:7070/v1/conversations/cnv_ebf392f8-5c89-414e-a458-b88d23777309/messages
correlation: qa-ed352dd5-ee70-4555-b82a-71dd5c7d5734

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed352dd5-ee70-4555-b82a-71dd5c7d5734
Content-Type: application/json

--- request body ---
{"body":"Sure, now works"}

--- response: 201 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed352dd5-ee70-4555-b82a-71dd5c7d5734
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
X-Served-Region: us
Content-Length: 206

{"id":"msg_6ead51dd-7e6b-4372-a8ec-d00ecb081793","conversationId":"cnv_ebf392f8-5c89-414e-a458-b88d23777309","sender":"qa-744db0e5e7b5","body":"Sure, now works","createdAt":"2026-12-28T09:57:15.552108068Z"}
```

## 12. POST /v1/conversations/{id}/messages

```text
#12 POST http://localhost:7070/v1/conversations/cnv_ebf392f8-5c89-414e-a458-b88d23777309/messages
correlation: qa-dc5d78e5-e676-4b46-8b9e-c8e849fb6083

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc5d78e5-e676-4b46-8b9e-c8e849fb6083
Content-Type: application/json

--- request body ---
{"body":"Calling you"}

--- response: 201 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc5d78e5-e676-4b46-8b9e-c8e849fb6083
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
X-Served-Region: us
Content-Length: 202

{"id":"msg_b5d749ac-ce22-4536-8c93-c0004713edd3","conversationId":"cnv_ebf392f8-5c89-414e-a458-b88d23777309","sender":"qa-744db0e5e7b5","body":"Calling you","createdAt":"2026-12-28T09:57:15.575989032Z"}
```

## 13. GET /v1/conversations/{id}

```text
#13 GET http://localhost:7070/v1/conversations/cnv_ebf392f8-5c89-414e-a458-b88d23777309
correlation: qa-037442ef-ff48-4ca6-8ac6-633db461eaec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-037442ef-ff48-4ca6-8ac6-633db461eaec
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-037442ef-ff48-4ca6-8ac6-633db461eaec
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
X-Data-Region: us
Content-Length: 238

{"id":"cnv_ebf392f8-5c89-414e-a458-b88d23777309","subject":"Project kickoff","status":"open","region":"us","participants":["qa-5efdac871eea","qa-744db0e5e7b5"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-28T09:57:15.406918368Z"}
```

## 14. GET /v1/conversations/{id}/messages

```text
#14 GET http://localhost:7070/v1/conversations/cnv_ebf392f8-5c89-414e-a458-b88d23777309/messages
correlation: qa-3d40835b-3476-41b3-be06-fec344c9581f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d40835b-3476-41b3-be06-fec344c9581f
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d40835b-3476-41b3-be06-fec344c9581f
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
Content-Length: 644

{"items":[{"id":"msg_b0b92395-25b8-4a4a-a2b1-1af9ceb1ec0a","conversationId":"cnv_ebf392f8-5c89-414e-a458-b88d23777309","sender":"qa-5efdac871eea","body":"Hi Ben, got a minute?","createdAt":"2026-12-28T09:57:15.406936328Z"},{"id":"msg_6ead51dd-7e6b-4372-a8ec-d00ecb081793","conversationId":"cnv_ebf392f8-5c89-414e-a458-b88d23777309","sender":"qa-744db0e5e7b5","body":"Sure, now works","createdAt":"2026-12-28T09:57:15.552108068Z"},{"id":"msg_b5d749ac-ce22-4536-8c93-c0004713edd3","conversationId":"cnv_ebf392f8-5c89-414e-a458-b88d23777309","sender":"qa-744db0e5e7b5","body":"Calling you","createdAt":"2026-12-28T09:57:15.575989032Z"}],"total":3}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-052030db-684c-42e2-bcb7-7c20dc79a23a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-052030db-684c-42e2-bcb7-7c20dc79a23a
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-052030db-684c-42e2-bcb7-7c20dc79a23a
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
Content-Length: 89

{"balance":4,"currency":"credits","accountId":"acc_ab732492-b662-4a6d-a890-013161e803e7"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-861a49a2-b804-48c3-a6a0-1fc8ab726c85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-861a49a2-b804-48c3-a6a0-1fc8ab726c85
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-861a49a2-b804-48c3-a6a0-1fc8ab726c85
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 53
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 89

{"balance":3,"currency":"credits","accountId":"acc_f1a6d08e-17a5-442c-851b-1ce99426b18d"}
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-58e5027e-f17e-4fcf-9315-2e3cc31fb2df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58e5027e-f17e-4fcf-9315-2e3cc31fb2df
Content-Type: application/json

--- request body ---
{"handle":"qa-01dc693a9a5b","password":"****"}

--- response: 200 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-58e5027e-f17e-4fcf-9315-2e3cc31fb2df
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_efc437c8-9313-46b7-815b-d081665e2392"}
```

## 18. GET /v1/conversations/{id}

```text
#18 GET http://localhost:7070/v1/conversations/cnv_ebf392f8-5c89-414e-a458-b88d23777309
correlation: qa-1aeff213-b11e-49ec-a7ac-9cd1e4e94bab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1aeff213-b11e-49ec-a7ac-9cd1e4e94bab
Content-Type: application/json

--- response: 403 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1aeff213-b11e-49ec-a7ac-9cd1e4e94bab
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
X-Served-Region: in
Content-Length: 285

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_ebf392f8-5c89-414e-a458-b88d23777309","correlationId":"qa-1aeff213-b11e-49ec-a7ac-9cd1e4e94bab"}
```

## 19. GET /v1/conversations/{id}/messages

```text
#19 GET http://localhost:7070/v1/conversations/cnv_ebf392f8-5c89-414e-a458-b88d23777309/messages
correlation: qa-b49e16ab-f388-4af6-aa9b-9ddf77107844

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b49e16ab-f388-4af6-aa9b-9ddf77107844
Content-Type: application/json

--- response: 403 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b49e16ab-f388-4af6-aa9b-9ddf77107844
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
X-Served-Region: in
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_ebf392f8-5c89-414e-a458-b88d23777309/messages","correlationId":"qa-b49e16ab-f388-4af6-aa9b-9ddf77107844"}
```

## 20. POST /v1/conversations/{id}/messages

```text
#20 POST http://localhost:7070/v1/conversations/cnv_ebf392f8-5c89-414e-a458-b88d23777309/messages
correlation: qa-be28fa2d-8f79-4668-9e28-f56aba75ff38

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be28fa2d-8f79-4668-9e28-f56aba75ff38
Content-Type: application/json

--- request body ---
{"body":"Hello?"}

--- response: 403 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-be28fa2d-8f79-4668-9e28-f56aba75ff38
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
X-Served-Region: in
Content-Length: 294

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_ebf392f8-5c89-414e-a458-b88d23777309/messages","correlationId":"qa-be28fa2d-8f79-4668-9e28-f56aba75ff38"}
```

## 21. GET /v1/conversations

```text
#21 GET http://localhost:7070/v1/conversations
correlation: qa-d736bf8f-4ad5-4c4e-ab62-d8eaaf75b56f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d736bf8f-4ad5-4c4e-ab62-d8eaaf75b56f
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-d736bf8f-4ad5-4c4e-ab62-d8eaaf75b56f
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
X-Served-Region: in
Content-Length: 22

{"items":[],"total":0}
```

## 22. GET /v1/credits/balance

```text
#22 GET http://localhost:7070/v1/credits/balance
correlation: qa-51d5fe35-6c16-4e93-a2ff-4b8fde758557

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51d5fe35-6c16-4e93-a2ff-4b8fde758557
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-51d5fe35-6c16-4e93-a2ff-4b8fde758557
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
X-Served-Region: in
Content-Length: 89

{"balance":5,"currency":"credits","accountId":"acc_efc437c8-9313-46b7-815b-d081665e2392"}
```

## 23. POST /v1/conversations/{id}/close

```text
#23 POST http://localhost:7070/v1/conversations/cnv_ebf392f8-5c89-414e-a458-b88d23777309/close
correlation: qa-4954fbc9-71cd-4a2b-aa4e-12f2d2c108cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4954fbc9-71cd-4a2b-aa4e-12f2d2c108cc
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-4954fbc9-71cd-4a2b-aa4e-12f2d2c108cc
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
Content-Length: 284

{"id":"cnv_ebf392f8-5c89-414e-a458-b88d23777309","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-5efdac871eea","qa-744db0e5e7b5"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-28T09:57:15.406918368Z","closedAt":"2026-12-28T09:57:15.939325188Z"}
```

## 24. POST /v1/conversations/{id}/close

```text
#24 POST http://localhost:7070/v1/conversations/cnv_ebf392f8-5c89-414e-a458-b88d23777309/close
correlation: qa-027868d5-6e73-4885-b781-bcceaf322c27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-027868d5-6e73-4885-b781-bcceaf322c27
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-027868d5-6e73-4885-b781-bcceaf322c27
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
Content-Length: 284

{"id":"cnv_ebf392f8-5c89-414e-a458-b88d23777309","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-5efdac871eea","qa-744db0e5e7b5"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-28T09:57:15.406918368Z","closedAt":"2026-12-28T09:57:15.939325188Z"}
```

## 25. GET /v1/conversations/{id}/messages

```text
#25 GET http://localhost:7070/v1/conversations/cnv_ebf392f8-5c89-414e-a458-b88d23777309/messages
correlation: qa-69341f7b-ddf9-4ef8-8f0b-a32ea2402863

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69341f7b-ddf9-4ef8-8f0b-a32ea2402863
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-69341f7b-ddf9-4ef8-8f0b-a32ea2402863
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 52
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 644

{"items":[{"id":"msg_b0b92395-25b8-4a4a-a2b1-1af9ceb1ec0a","conversationId":"cnv_ebf392f8-5c89-414e-a458-b88d23777309","sender":"qa-5efdac871eea","body":"Hi Ben, got a minute?","createdAt":"2026-12-28T09:57:15.406936328Z"},{"id":"msg_6ead51dd-7e6b-4372-a8ec-d00ecb081793","conversationId":"cnv_ebf392f8-5c89-414e-a458-b88d23777309","sender":"qa-744db0e5e7b5","body":"Sure, now works","createdAt":"2026-12-28T09:57:15.552108068Z"},{"id":"msg_b5d749ac-ce22-4536-8c93-c0004713edd3","conversationId":"cnv_ebf392f8-5c89-414e-a458-b88d23777309","sender":"qa-744db0e5e7b5","body":"Calling you","createdAt":"2026-12-28T09:57:15.575989032Z"}],"total":3}
```

## 26. POST /v1/conversations/{id}/messages

```text
#26 POST http://localhost:7070/v1/conversations/cnv_ebf392f8-5c89-414e-a458-b88d23777309/messages
correlation: qa-5cad90a6-3b54-44f4-acff-5f2e3a929db0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5cad90a6-3b54-44f4-acff-5f2e3a929db0
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5cad90a6-3b54-44f4-acff-5f2e3a929db0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 51
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 329

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_ebf392f8-5c89-414e-a458-b88d23777309/messages","correlationId":"qa-5cad90a6-3b54-44f4-acff-5f2e3a929db0"}
```

## 27. GET /v1/credits/balance

```text
#27 GET http://localhost:7070/v1/credits/balance
correlation: qa-a7aced55-e851-4c2e-b695-97bee3eab965

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7aced55-e851-4c2e-b695-97bee3eab965
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7aced55-e851-4c2e-b695-97bee3eab965
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 50
RateLimit-Reset: 10
X-Served-Region: us
Content-Length: 89

{"balance":3,"currency":"credits","accountId":"acc_f1a6d08e-17a5-442c-851b-1ce99426b18d"}
```

## 28. DELETE /v1/accounts/me

```text
#28 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3452ff39-817c-4270-9cb1-0a9e91001757

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3452ff39-817c-4270-9cb1-0a9e91001757
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3452ff39-817c-4270-9cb1-0a9e91001757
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
X-Served-Region: in
```

## 29. POST /v1/auth/token

```text
#29 POST http://localhost:7070/v1/auth/token
correlation: qa-4a9ccef9-3c60-4d60-8946-4f99e9b0510b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a9ccef9-3c60-4d60-8946-4f99e9b0510b
Content-Type: application/json

--- request body ---
{"handle":"qa-01dc693a9a5b","password":"****"}

--- response: 401 in 3 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4a9ccef9-3c60-4d60-8946-4f99e9b0510b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4a9ccef9-3c60-4d60-8946-4f99e9b0510b"}
```

## 30. DELETE /v1/accounts/me

```text
#30 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-af7ec5f2-e51f-4f37-b167-188707316623

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af7ec5f2-e51f-4f37-b167-188707316623
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-af7ec5f2-e51f-4f37-b167-188707316623
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 49
RateLimit-Reset: 10
X-Served-Region: us
```

## 31. POST /v1/auth/token

```text
#31 POST http://localhost:7070/v1/auth/token
correlation: qa-36b86fe9-0e5a-421d-a79f-6d4c28aee9e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36b86fe9-0e5a-421d-a79f-6d4c28aee9e2
Content-Type: application/json

--- request body ---
{"handle":"qa-744db0e5e7b5","password":"****"}

--- response: 401 in 3 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-36b86fe9-0e5a-421d-a79f-6d4c28aee9e2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-36b86fe9-0e5a-421d-a79f-6d4c28aee9e2"}
```

## 32. DELETE /v1/accounts/me

```text
#32 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a53a97c7-16f8-430c-aa88-deffc6d6f54d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a53a97c7-16f8-430c-aa88-deffc6d6f54d
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a53a97c7-16f8-430c-aa88-deffc6d6f54d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 53
RateLimit-Reset: 10
X-Served-Region: eu
```

## 33. POST /v1/auth/token

```text
#33 POST http://localhost:7070/v1/auth/token
correlation: qa-f80f1b78-d9c8-4955-a098-75c14c4a73c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f80f1b78-d9c8-4955-a098-75c14c4a73c9
Content-Type: application/json

--- request body ---
{"handle":"qa-5efdac871eea","password":"****"}

--- response: 401 in 2 ms ---
Date: Mon, 28 Dec 2026 09:57:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f80f1b78-d9c8-4955-a098-75c14c4a73c9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f80f1b78-d9c8-4955-a098-75c14c4a73c9"}
```
