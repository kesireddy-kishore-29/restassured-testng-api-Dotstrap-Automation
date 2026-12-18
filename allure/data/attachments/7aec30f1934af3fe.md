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
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-27e1f895-0918-4113-85e3-b93448581be9` |
| 2 | `POST /v1/accounts` | 201 | 13 | `qa-4db18569-1fda-4acc-8b20-8a45b60d69ce` |
| 3 | `POST /v1/accounts` | 201 | 35 | `qa-33662e77-2933-45d9-a97e-4a59ca80e360` |
| 4 | `POST /v1/auth/token` | 200 | 7 | `qa-d9125f51-651f-4e08-babe-85aabbe126f8` |
| 5 | `POST /v1/conversations` | 201 | 11 | `qa-636a98f8-f1c9-4a5e-bbf0-1ddccb6eaadc` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-863d02e2-1920-48e0-a874-9051ec5e9de5` |
| 7 | `GET /v1/conversations` | 200 | 6 | `qa-8d70b521-fb9d-4fe8-85a2-1ac589617ff9` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 10 | `qa-3e179417-a5fe-45ec-89ba-0b1e76f4df2a` |
| 9 | `POST /v1/conversations/{id}/read` | 200 | 14 | `qa-5ee55ac9-1aab-42de-8732-2bc4d8765222` |
| 10 | `GET /v1/conversations/{id}` | 200 | 4 | `qa-184de9b4-7c66-4b4e-b5d7-bc799b0f6224` |
| 11 | `POST /v1/conversations/{id}/messages` | 201 | 6 | `qa-01f1bd52-cfdb-424c-8309-ee5de52e173f` |
| 12 | `POST /v1/conversations/{id}/messages` | 201 | 5 | `qa-1ec9ada4-4988-459d-bb59-ce4e1f7fa26a` |
| 13 | `GET /v1/conversations/{id}` | 200 | 4 | `qa-99ae0fc9-91b8-49a9-9bb7-31a95cc96081` |
| 14 | `GET /v1/conversations/{id}/messages` | 200 | 5 | `qa-928985c9-cd71-4738-bba9-640820de4eb9` |
| 15 | `GET /v1/credits/balance` | 200 | 5 | `qa-ba5719a9-0e6c-4990-8ed1-e931595c8e4e` |
| 16 | `GET /v1/credits/balance` | 200 | 5 | `qa-9d71b95c-5e10-46c6-9174-2038c7f546de` |
| 17 | `POST /v1/auth/token` | 200 | 8 | `qa-0b4a4486-1459-4dc8-91d0-28e254586023` |
| 18 | `GET /v1/conversations/{id}` | 403 | 3 | `qa-ea968fe2-5f4a-40c0-8668-3817bad8a98b` |
| 19 | `GET /v1/conversations/{id}/messages` | 403 | 7 | `qa-8abda722-14a2-43b1-8642-67a4f7b47c37` |
| 20 | `POST /v1/conversations/{id}/messages` | 403 | 6 | `qa-8ad9eab1-01d7-4037-a900-f75ad493fc14` |
| 21 | `GET /v1/conversations` | 200 | 4 | `qa-782ea9ad-41f7-47e7-9585-54aba147c053` |
| 22 | `GET /v1/credits/balance` | 200 | 4 | `qa-a28a7f0b-f5fd-41af-96da-383c9da4dcba` |
| 23 | `POST /v1/conversations/{id}/close` | 200 | 3 | `qa-c88e00de-ef41-4ded-82b3-073753225610` |
| 24 | `POST /v1/conversations/{id}/close` | 200 | 3 | `qa-a4671a9f-2858-436a-9733-bda1f243c4c0` |
| 25 | `GET /v1/conversations/{id}/messages` | 200 | 7 | `qa-1285c262-43a6-4f28-85ff-b3dd23494618` |
| 26 | `POST /v1/conversations/{id}/messages` | 409 | 5 | `qa-b6cc88ce-9f4e-4d67-93c9-b6b432493a4b` |
| 27 | `GET /v1/credits/balance` | 200 | 3 | `qa-034cd065-e5e6-4d13-85f0-d492513a39e1` |
| 28 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-3e263d8c-c645-4a3c-b520-33d7d833226b` |
| 29 | `POST /v1/auth/token` | 401 | 4 | `qa-340c8563-add4-411f-a718-a71de2dea3a8` |
| 30 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-0aea40e4-8fe2-4502-bbef-eedc2e71d1af` |
| 31 | `POST /v1/auth/token` | 401 | 3 | `qa-b36c9ac1-2aa9-497e-8c88-8580e845efbe` |
| 32 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-22371fa1-6015-49c2-816a-b568253ffbaf` |
| 33 | `POST /v1/auth/token` | 401 | 3 | `qa-fcf6c6a1-6580-4db5-bca6-167e20d1dc04` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-27e1f895-0918-4113-85e3-b93448581be9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27e1f895-0918-4113-85e3-b93448581be9
Content-Type: application/json

--- request body ---
{"handle":"qa-ad43cae9ddd0","displayName":"QA ad43cae9ddd0","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-27e1f895-0918-4113-85e3-b93448581be9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 10
Location: /v1/accounts/qa-ad43cae9ddd0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0acb7571-7f45-4085-bfb3-dea4ac7eb4b6","handle":"qa-ad43cae9ddd0","displayName":"QA ad43cae9ddd0","region":"eu","role":"user","createdAt":"2026-12-18T08:28:08.574182005Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4db18569-1fda-4acc-8b20-8a45b60d69ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4db18569-1fda-4acc-8b20-8a45b60d69ce
Content-Type: application/json

--- request body ---
{"handle":"qa-0ca821cd33ae","displayName":"QA 0ca821cd33ae","password":"****","region":"us"}

--- response: 201 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-4db18569-1fda-4acc-8b20-8a45b60d69ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 9
Location: /v1/accounts/qa-0ca821cd33ae
X-Served-Region: us
Content-Length: 181

{"id":"acc_ba7cba5a-97a2-47d7-82b9-7e252f4ebbdf","handle":"qa-0ca821cd33ae","displayName":"QA 0ca821cd33ae","region":"us","role":"user","createdAt":"2026-12-18T08:28:08.593303970Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-33662e77-2933-45d9-a97e-4a59ca80e360

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33662e77-2933-45d9-a97e-4a59ca80e360
Content-Type: application/json

--- request body ---
{"handle":"qa-30f797137676","displayName":"QA 30f797137676","password":"****","region":"in"}

--- response: 201 in 35 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-33662e77-2933-45d9-a97e-4a59ca80e360
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 9
Location: /v1/accounts/qa-30f797137676
X-Served-Region: in
Content-Length: 181

{"id":"acc_8a4d37ea-9118-41aa-af82-a05503280f24","handle":"qa-30f797137676","displayName":"QA 30f797137676","region":"in","role":"user","createdAt":"2026-12-18T08:28:08.621987048Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-d9125f51-651f-4e08-babe-85aabbe126f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9125f51-651f-4e08-babe-85aabbe126f8
Content-Type: application/json

--- request body ---
{"handle":"qa-ad43cae9ddd0","password":"****"}

--- response: 200 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9125f51-651f-4e08-babe-85aabbe126f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0acb7571-7f45-4085-bfb3-dea4ac7eb4b6"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-636a98f8-f1c9-4a5e-bbf0-1ddccb6eaadc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-636a98f8-f1c9-4a5e-bbf0-1ddccb6eaadc
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0ca821cd33ae","subject":"Project kickoff","message":"Hi Ben, got a minute?"}

--- response: 201 in 11 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-636a98f8-f1c9-4a5e-bbf0-1ddccb6eaadc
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
Location: /v1/conversations/cnv_54920c83-036d-4a66-be6e-bf248c63b3e0
X-Data-Region: us
Content-Length: 238

{"id":"cnv_54920c83-036d-4a66-be6e-bf248c63b3e0","subject":"Project kickoff","status":"open","region":"us","participants":["qa-ad43cae9ddd0","qa-0ca821cd33ae"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:08.675783980Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-863d02e2-1920-48e0-a874-9051ec5e9de5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-863d02e2-1920-48e0-a874-9051ec5e9de5
Content-Type: application/json

--- request body ---
{"handle":"qa-0ca821cd33ae","password":"****"}

--- response: 200 in 19 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-863d02e2-1920-48e0-a874-9051ec5e9de5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ba7cba5a-97a2-47d7-82b9-7e252f4ebbdf"}
```

## 7. GET /v1/conversations

```text
#7 GET http://localhost:7070/v1/conversations
correlation: qa-8d70b521-fb9d-4fe8-85a2-1ac589617ff9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d70b521-fb9d-4fe8-85a2-1ac589617ff9
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d70b521-fb9d-4fe8-85a2-1ac589617ff9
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

{"items":[{"id":"cnv_54920c83-036d-4a66-be6e-bf248c63b3e0","subject":"Project kickoff","status":"open","region":"us","participants":["qa-ad43cae9ddd0","qa-0ca821cd33ae"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-18T08:28:08.675783980Z"}],"total":1}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_54920c83-036d-4a66-be6e-bf248c63b3e0/messages
correlation: qa-3e179417-a5fe-45ec-89ba-0b1e76f4df2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e179417-a5fe-45ec-89ba-0b1e76f4df2a
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e179417-a5fe-45ec-89ba-0b1e76f4df2a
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

{"items":[{"id":"msg_167c2db6-4a57-4724-bb98-ba187a245163","conversationId":"cnv_54920c83-036d-4a66-be6e-bf248c63b3e0","sender":"qa-ad43cae9ddd0","body":"Hi Ben, got a minute?","createdAt":"2026-12-18T08:28:08.675801987Z"}],"total":1}
```

## 9. POST /v1/conversations/{id}/read

```text
#9 POST http://localhost:7070/v1/conversations/cnv_54920c83-036d-4a66-be6e-bf248c63b3e0/read
correlation: qa-5ee55ac9-1aab-42de-8732-2bc4d8765222

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ee55ac9-1aab-42de-8732-2bc4d8765222
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ee55ac9-1aab-42de-8732-2bc4d8765222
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

{"conversationId":"cnv_54920c83-036d-4a66-be6e-bf248c63b3e0","unreadCount":0}
```

## 10. GET /v1/conversations/{id}

```text
#10 GET http://localhost:7070/v1/conversations/cnv_54920c83-036d-4a66-be6e-bf248c63b3e0
correlation: qa-184de9b4-7c66-4b4e-b5d7-bc799b0f6224

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-184de9b4-7c66-4b4e-b5d7-bc799b0f6224
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-184de9b4-7c66-4b4e-b5d7-bc799b0f6224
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

{"id":"cnv_54920c83-036d-4a66-be6e-bf248c63b3e0","subject":"Project kickoff","status":"open","region":"us","participants":["qa-ad43cae9ddd0","qa-0ca821cd33ae"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:08.675783980Z"}
```

## 11. POST /v1/conversations/{id}/messages

```text
#11 POST http://localhost:7070/v1/conversations/cnv_54920c83-036d-4a66-be6e-bf248c63b3e0/messages
correlation: qa-01f1bd52-cfdb-424c-8309-ee5de52e173f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01f1bd52-cfdb-424c-8309-ee5de52e173f
Content-Type: application/json

--- request body ---
{"body":"Sure, now works"}

--- response: 201 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-01f1bd52-cfdb-424c-8309-ee5de52e173f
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

{"id":"msg_38e9392b-d46f-4e88-94c2-c2be1e2f7fa6","conversationId":"cnv_54920c83-036d-4a66-be6e-bf248c63b3e0","sender":"qa-0ca821cd33ae","body":"Sure, now works","createdAt":"2026-12-18T08:28:08.819479645Z"}
```

## 12. POST /v1/conversations/{id}/messages

```text
#12 POST http://localhost:7070/v1/conversations/cnv_54920c83-036d-4a66-be6e-bf248c63b3e0/messages
correlation: qa-1ec9ada4-4988-459d-bb59-ce4e1f7fa26a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ec9ada4-4988-459d-bb59-ce4e1f7fa26a
Content-Type: application/json

--- request body ---
{"body":"Calling you"}

--- response: 201 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ec9ada4-4988-459d-bb59-ce4e1f7fa26a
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

{"id":"msg_65d96bba-0ddb-46f4-a520-dedc11994d8e","conversationId":"cnv_54920c83-036d-4a66-be6e-bf248c63b3e0","sender":"qa-0ca821cd33ae","body":"Calling you","createdAt":"2026-12-18T08:28:08.832308504Z"}
```

## 13. GET /v1/conversations/{id}

```text
#13 GET http://localhost:7070/v1/conversations/cnv_54920c83-036d-4a66-be6e-bf248c63b3e0
correlation: qa-99ae0fc9-91b8-49a9-9bb7-31a95cc96081

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99ae0fc9-91b8-49a9-9bb7-31a95cc96081
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-99ae0fc9-91b8-49a9-9bb7-31a95cc96081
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

{"id":"cnv_54920c83-036d-4a66-be6e-bf248c63b3e0","subject":"Project kickoff","status":"open","region":"us","participants":["qa-ad43cae9ddd0","qa-0ca821cd33ae"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-18T08:28:08.675783980Z"}
```

## 14. GET /v1/conversations/{id}/messages

```text
#14 GET http://localhost:7070/v1/conversations/cnv_54920c83-036d-4a66-be6e-bf248c63b3e0/messages
correlation: qa-928985c9-cd71-4738-bba9-640820de4eb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-928985c9-cd71-4738-bba9-640820de4eb9
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-928985c9-cd71-4738-bba9-640820de4eb9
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

{"items":[{"id":"msg_167c2db6-4a57-4724-bb98-ba187a245163","conversationId":"cnv_54920c83-036d-4a66-be6e-bf248c63b3e0","sender":"qa-ad43cae9ddd0","body":"Hi Ben, got a minute?","createdAt":"2026-12-18T08:28:08.675801987Z"},{"id":"msg_38e9392b-d46f-4e88-94c2-c2be1e2f7fa6","conversationId":"cnv_54920c83-036d-4a66-be6e-bf248c63b3e0","sender":"qa-0ca821cd33ae","body":"Sure, now works","createdAt":"2026-12-18T08:28:08.819479645Z"},{"id":"msg_65d96bba-0ddb-46f4-a520-dedc11994d8e","conversationId":"cnv_54920c83-036d-4a66-be6e-bf248c63b3e0","sender":"qa-0ca821cd33ae","body":"Calling you","createdAt":"2026-12-18T08:28:08.832308504Z"}],"total":3}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-ba5719a9-0e6c-4990-8ed1-e931595c8e4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba5719a9-0e6c-4990-8ed1-e931595c8e4e
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba5719a9-0e6c-4990-8ed1-e931595c8e4e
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

{"balance":4,"currency":"credits","accountId":"acc_0acb7571-7f45-4085-bfb3-dea4ac7eb4b6"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-9d71b95c-5e10-46c6-9174-2038c7f546de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d71b95c-5e10-46c6-9174-2038c7f546de
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d71b95c-5e10-46c6-9174-2038c7f546de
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

{"balance":3,"currency":"credits","accountId":"acc_ba7cba5a-97a2-47d7-82b9-7e252f4ebbdf"}
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-0b4a4486-1459-4dc8-91d0-28e254586023

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b4a4486-1459-4dc8-91d0-28e254586023
Content-Type: application/json

--- request body ---
{"handle":"qa-30f797137676","password":"****"}

--- response: 200 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b4a4486-1459-4dc8-91d0-28e254586023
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8a4d37ea-9118-41aa-af82-a05503280f24"}
```

## 18. GET /v1/conversations/{id}

```text
#18 GET http://localhost:7070/v1/conversations/cnv_54920c83-036d-4a66-be6e-bf248c63b3e0
correlation: qa-ea968fe2-5f4a-40c0-8668-3817bad8a98b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea968fe2-5f4a-40c0-8668-3817bad8a98b
Content-Type: application/json

--- response: 403 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ea968fe2-5f4a-40c0-8668-3817bad8a98b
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_54920c83-036d-4a66-be6e-bf248c63b3e0","correlationId":"qa-ea968fe2-5f4a-40c0-8668-3817bad8a98b"}
```

## 19. GET /v1/conversations/{id}/messages

```text
#19 GET http://localhost:7070/v1/conversations/cnv_54920c83-036d-4a66-be6e-bf248c63b3e0/messages
correlation: qa-8abda722-14a2-43b1-8642-67a4f7b47c37

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8abda722-14a2-43b1-8642-67a4f7b47c37
Content-Type: application/json

--- response: 403 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8abda722-14a2-43b1-8642-67a4f7b47c37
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_54920c83-036d-4a66-be6e-bf248c63b3e0/messages","correlationId":"qa-8abda722-14a2-43b1-8642-67a4f7b47c37"}
```

## 20. POST /v1/conversations/{id}/messages

```text
#20 POST http://localhost:7070/v1/conversations/cnv_54920c83-036d-4a66-be6e-bf248c63b3e0/messages
correlation: qa-8ad9eab1-01d7-4037-a900-f75ad493fc14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ad9eab1-01d7-4037-a900-f75ad493fc14
Content-Type: application/json

--- request body ---
{"body":"Hello?"}

--- response: 403 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8ad9eab1-01d7-4037-a900-f75ad493fc14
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_54920c83-036d-4a66-be6e-bf248c63b3e0/messages","correlationId":"qa-8ad9eab1-01d7-4037-a900-f75ad493fc14"}
```

## 21. GET /v1/conversations

```text
#21 GET http://localhost:7070/v1/conversations
correlation: qa-782ea9ad-41f7-47e7-9585-54aba147c053

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-782ea9ad-41f7-47e7-9585-54aba147c053
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-782ea9ad-41f7-47e7-9585-54aba147c053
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
correlation: qa-a28a7f0b-f5fd-41af-96da-383c9da4dcba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a28a7f0b-f5fd-41af-96da-383c9da4dcba
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-a28a7f0b-f5fd-41af-96da-383c9da4dcba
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

{"balance":5,"currency":"credits","accountId":"acc_8a4d37ea-9118-41aa-af82-a05503280f24"}
```

## 23. POST /v1/conversations/{id}/close

```text
#23 POST http://localhost:7070/v1/conversations/cnv_54920c83-036d-4a66-be6e-bf248c63b3e0/close
correlation: qa-c88e00de-ef41-4ded-82b3-073753225610

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c88e00de-ef41-4ded-82b3-073753225610
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-c88e00de-ef41-4ded-82b3-073753225610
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

{"id":"cnv_54920c83-036d-4a66-be6e-bf248c63b3e0","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-ad43cae9ddd0","qa-0ca821cd33ae"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-18T08:28:08.675783980Z","closedAt":"2026-12-18T08:28:09.094547663Z"}
```

## 24. POST /v1/conversations/{id}/close

```text
#24 POST http://localhost:7070/v1/conversations/cnv_54920c83-036d-4a66-be6e-bf248c63b3e0/close
correlation: qa-a4671a9f-2858-436a-9733-bda1f243c4c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4671a9f-2858-436a-9733-bda1f243c4c0
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4671a9f-2858-436a-9733-bda1f243c4c0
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

{"id":"cnv_54920c83-036d-4a66-be6e-bf248c63b3e0","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-ad43cae9ddd0","qa-0ca821cd33ae"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-18T08:28:08.675783980Z","closedAt":"2026-12-18T08:28:09.094547663Z"}
```

## 25. GET /v1/conversations/{id}/messages

```text
#25 GET http://localhost:7070/v1/conversations/cnv_54920c83-036d-4a66-be6e-bf248c63b3e0/messages
correlation: qa-1285c262-43a6-4f28-85ff-b3dd23494618

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1285c262-43a6-4f28-85ff-b3dd23494618
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-1285c262-43a6-4f28-85ff-b3dd23494618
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

{"items":[{"id":"msg_167c2db6-4a57-4724-bb98-ba187a245163","conversationId":"cnv_54920c83-036d-4a66-be6e-bf248c63b3e0","sender":"qa-ad43cae9ddd0","body":"Hi Ben, got a minute?","createdAt":"2026-12-18T08:28:08.675801987Z"},{"id":"msg_38e9392b-d46f-4e88-94c2-c2be1e2f7fa6","conversationId":"cnv_54920c83-036d-4a66-be6e-bf248c63b3e0","sender":"qa-0ca821cd33ae","body":"Sure, now works","createdAt":"2026-12-18T08:28:08.819479645Z"},{"id":"msg_65d96bba-0ddb-46f4-a520-dedc11994d8e","conversationId":"cnv_54920c83-036d-4a66-be6e-bf248c63b3e0","sender":"qa-0ca821cd33ae","body":"Calling you","createdAt":"2026-12-18T08:28:08.832308504Z"}],"total":3}
```

## 26. POST /v1/conversations/{id}/messages

```text
#26 POST http://localhost:7070/v1/conversations/cnv_54920c83-036d-4a66-be6e-bf248c63b3e0/messages
correlation: qa-b6cc88ce-9f4e-4d67-93c9-b6b432493a4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6cc88ce-9f4e-4d67-93c9-b6b432493a4b
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b6cc88ce-9f4e-4d67-93c9-b6b432493a4b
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_54920c83-036d-4a66-be6e-bf248c63b3e0/messages","correlationId":"qa-b6cc88ce-9f4e-4d67-93c9-b6b432493a4b"}
```

## 27. GET /v1/credits/balance

```text
#27 GET http://localhost:7070/v1/credits/balance
correlation: qa-034cd065-e5e6-4d13-85f0-d492513a39e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-034cd065-e5e6-4d13-85f0-d492513a39e1
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-034cd065-e5e6-4d13-85f0-d492513a39e1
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

{"balance":3,"currency":"credits","accountId":"acc_ba7cba5a-97a2-47d7-82b9-7e252f4ebbdf"}
```

## 28. DELETE /v1/accounts/me

```text
#28 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3e263d8c-c645-4a3c-b520-33d7d833226b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e263d8c-c645-4a3c-b520-33d7d833226b
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3e263d8c-c645-4a3c-b520-33d7d833226b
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
correlation: qa-340c8563-add4-411f-a718-a71de2dea3a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-340c8563-add4-411f-a718-a71de2dea3a8
Content-Type: application/json

--- request body ---
{"handle":"qa-30f797137676","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-340c8563-add4-411f-a718-a71de2dea3a8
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-340c8563-add4-411f-a718-a71de2dea3a8"}
```

## 30. DELETE /v1/accounts/me

```text
#30 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0aea40e4-8fe2-4502-bbef-eedc2e71d1af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0aea40e4-8fe2-4502-bbef-eedc2e71d1af
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0aea40e4-8fe2-4502-bbef-eedc2e71d1af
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
correlation: qa-b36c9ac1-2aa9-497e-8c88-8580e845efbe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b36c9ac1-2aa9-497e-8c88-8580e845efbe
Content-Type: application/json

--- request body ---
{"handle":"qa-0ca821cd33ae","password":"****"}

--- response: 401 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b36c9ac1-2aa9-497e-8c88-8580e845efbe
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b36c9ac1-2aa9-497e-8c88-8580e845efbe"}
```

## 32. DELETE /v1/accounts/me

```text
#32 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-22371fa1-6015-49c2-816a-b568253ffbaf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22371fa1-6015-49c2-816a-b568253ffbaf
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-22371fa1-6015-49c2-816a-b568253ffbaf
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
correlation: qa-fcf6c6a1-6580-4db5-bca6-167e20d1dc04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcf6c6a1-6580-4db5-bca6-167e20d1dc04
Content-Type: application/json

--- request body ---
{"handle":"qa-ad43cae9ddd0","password":"****"}

--- response: 401 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fcf6c6a1-6580-4db5-bca6-167e20d1dc04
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fcf6c6a1-6580-4db5-bca6-167e20d1dc04"}
```
