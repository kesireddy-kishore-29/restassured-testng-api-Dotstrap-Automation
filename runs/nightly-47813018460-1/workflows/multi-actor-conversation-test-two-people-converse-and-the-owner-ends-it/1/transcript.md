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
| 1 | `POST /v1/accounts` | 201 | 450 | `qa-4a1021a2-0519-4a3a-a78c-1a80cbf78ae6` |
| 2 | `POST /v1/accounts` | 201 | 53 | `qa-f500d11f-5db0-4f34-807a-5a187918a0f7` |
| 3 | `POST /v1/accounts` | 201 | 25 | `qa-7f136119-c1ca-4fd0-a51c-129100b77a9a` |
| 4 | `POST /v1/auth/token` | 200 | 25 | `qa-2ec58aac-c4f5-429d-97ec-696274f14ed5` |
| 5 | `POST /v1/conversations` | 201 | 24 | `qa-c5f3d41f-83da-4921-adf5-dedbff598e95` |
| 6 | `POST /v1/auth/token` | 200 | 11 | `qa-17b859d8-f316-4ade-8594-be176420334b` |
| 7 | `GET /v1/conversations` | 200 | 12 | `qa-ca6067a1-cc3d-46b9-b5d0-aee1e9f1aa7a` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 45 | `qa-6de2492d-5836-4173-a266-85739054558d` |
| 9 | `POST /v1/conversations/{id}/read` | 200 | 15 | `qa-7304a997-4b06-4585-b3a8-1ecd83b2fe71` |
| 10 | `GET /v1/conversations/{id}` | 200 | 22 | `qa-2a9c1926-0758-4ecc-99ee-38abe8e6d749` |
| 11 | `POST /v1/conversations/{id}/messages` | 201 | 36 | `qa-fae5e6a0-44fe-41b7-9223-29bd8feced5a` |
| 12 | `POST /v1/conversations/{id}/messages` | 201 | 20 | `qa-524c7b07-ef40-4a66-98b4-eefe08140f6a` |
| 13 | `GET /v1/conversations/{id}` | 200 | 17 | `qa-acff658e-c205-455f-a652-9172b1c5a19b` |
| 14 | `GET /v1/conversations/{id}/messages` | 200 | 18 | `qa-dd7e4052-07c1-4ea8-83f9-a82cf9a53fbb` |
| 15 | `GET /v1/credits/balance` | 200 | 8 | `qa-d3a30779-a733-4bf6-b81b-5c4952d3e3d2` |
| 16 | `GET /v1/credits/balance` | 200 | 12 | `qa-73bbfa98-665a-4ece-912d-a86634f22d47` |
| 17 | `POST /v1/auth/token` | 200 | 17 | `qa-fcb0891a-08dd-405e-b62a-d4866552323a` |
| 18 | `GET /v1/conversations/{id}` | 403 | 9 | `qa-02ffb586-eb79-4aa9-be9a-fdf83b7ebade` |
| 19 | `GET /v1/conversations/{id}/messages` | 403 | 9 | `qa-118a8734-f960-4cf0-ba08-3fb7bfee8af2` |
| 20 | `POST /v1/conversations/{id}/messages` | 403 | 9 | `qa-919ffeb3-49bf-4332-862d-099e9c72ec5b` |
| 21 | `GET /v1/conversations` | 200 | 9 | `qa-5215060c-cda5-4743-90a1-17b432af5e32` |
| 22 | `GET /v1/credits/balance` | 200 | 7 | `qa-3f4b0445-a22e-4c2f-93ec-63bd8951968b` |
| 23 | `POST /v1/conversations/{id}/close` | 200 | 6 | `qa-e1d5799e-0a95-4d8c-99e7-f3b1f8d96c8c` |
| 24 | `POST /v1/conversations/{id}/close` | 200 | 6 | `qa-3ddeff0c-5f41-4c04-b939-fb082c13aeb9` |
| 25 | `GET /v1/conversations/{id}/messages` | 200 | 33 | `qa-abade2f8-b6e4-4575-b867-f74465202980` |
| 26 | `POST /v1/conversations/{id}/messages` | 409 | 6 | `qa-04035fd6-91ec-4683-9045-a37dbbe3453f` |
| 27 | `GET /v1/credits/balance` | 200 | 7 | `qa-907d81cb-3524-44be-96bb-0f773225c74c` |
| 28 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-0c4fe255-8604-4f99-964f-16267c1eb416` |
| 29 | `POST /v1/auth/token` | 401 | 7 | `qa-0514f3a9-451e-45d0-8732-c21138f13610` |
| 30 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-56ea2f2b-bf4e-48c8-9a4f-dff886f48958` |
| 31 | `POST /v1/auth/token` | 401 | 7 | `qa-7360cb60-6650-4507-8a5a-0e96b0f853d0` |
| 32 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-edf25767-3794-4c90-a878-f92be1f37063` |
| 33 | `POST /v1/auth/token` | 401 | 5 | `qa-74b4eca2-837c-4f98-8841-3044a305aab7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4a1021a2-0519-4a3a-a78c-1a80cbf78ae6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a1021a2-0519-4a3a-a78c-1a80cbf78ae6
Content-Type: application/json

--- request body ---
{"handle":"qa-69656bf24ed2","displayName":"QA 69656bf24ed2","password":"****","region":"eu"}

--- response: 201 in 450 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a1021a2-0519-4a3a-a78c-1a80cbf78ae6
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
Location: /v1/accounts/qa-69656bf24ed2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a54f3273-4eaf-4f61-9a00-473862217549","handle":"qa-69656bf24ed2","displayName":"QA 69656bf24ed2","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.838651675Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f500d11f-5db0-4f34-807a-5a187918a0f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f500d11f-5db0-4f34-807a-5a187918a0f7
Content-Type: application/json

--- request body ---
{"handle":"qa-081e153cf5d3","displayName":"QA 081e153cf5d3","password":"****","region":"us"}

--- response: 201 in 53 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-f500d11f-5db0-4f34-807a-5a187918a0f7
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
Location: /v1/accounts/qa-081e153cf5d3
X-Served-Region: us
Content-Length: 181

{"id":"acc_b229f962-9456-418c-b27b-2aa82f9fadaa","handle":"qa-081e153cf5d3","displayName":"QA 081e153cf5d3","region":"us","role":"user","createdAt":"2026-12-07T11:44:50.308704404Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-7f136119-c1ca-4fd0-a51c-129100b77a9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f136119-c1ca-4fd0-a51c-129100b77a9a
Content-Type: application/json

--- request body ---
{"handle":"qa-75f037034176","displayName":"QA 75f037034176","password":"****","region":"in"}

--- response: 201 in 25 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-7f136119-c1ca-4fd0-a51c-129100b77a9a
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
Location: /v1/accounts/qa-75f037034176
X-Served-Region: in
Content-Length: 181

{"id":"acc_f6851392-e598-43b7-8d2c-0786936da200","handle":"qa-75f037034176","displayName":"QA 75f037034176","region":"in","role":"user","createdAt":"2026-12-07T11:44:50.381417253Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-2ec58aac-c4f5-429d-97ec-696274f14ed5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ec58aac-c4f5-429d-97ec-696274f14ed5
Content-Type: application/json

--- request body ---
{"handle":"qa-69656bf24ed2","password":"****"}

--- response: 200 in 25 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ec58aac-c4f5-429d-97ec-696274f14ed5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a54f3273-4eaf-4f61-9a00-473862217549"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-c5f3d41f-83da-4921-adf5-dedbff598e95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5f3d41f-83da-4921-adf5-dedbff598e95
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-081e153cf5d3","subject":"Project kickoff","message":"Hi Ben, got a minute?"}

--- response: 201 in 24 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5f3d41f-83da-4921-adf5-dedbff598e95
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
Location: /v1/conversations/cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653
X-Data-Region: us
Content-Length: 238

{"id":"cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653","subject":"Project kickoff","status":"open","region":"us","participants":["qa-69656bf24ed2","qa-081e153cf5d3"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:50.483102459Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-17b859d8-f316-4ade-8594-be176420334b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17b859d8-f316-4ade-8594-be176420334b
Content-Type: application/json

--- request body ---
{"handle":"qa-081e153cf5d3","password":"****"}

--- response: 200 in 11 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-17b859d8-f316-4ade-8594-be176420334b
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b229f962-9456-418c-b27b-2aa82f9fadaa"}
```

## 7. GET /v1/conversations

```text
#7 GET http://localhost:7070/v1/conversations
correlation: qa-ca6067a1-cc3d-46b9-b5d0-aee1e9f1aa7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca6067a1-cc3d-46b9-b5d0-aee1e9f1aa7a
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca6067a1-cc3d-46b9-b5d0-aee1e9f1aa7a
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

{"items":[{"id":"cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653","subject":"Project kickoff","status":"open","region":"us","participants":["qa-69656bf24ed2","qa-081e153cf5d3"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-07T11:44:50.483102459Z"}],"total":1}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653/messages
correlation: qa-6de2492d-5836-4173-a266-85739054558d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6de2492d-5836-4173-a266-85739054558d
Content-Type: application/json

--- response: 200 in 45 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-6de2492d-5836-4173-a266-85739054558d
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

{"items":[{"id":"msg_469ab2e6-d238-48eb-998f-8177db906567","conversationId":"cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653","sender":"qa-69656bf24ed2","body":"Hi Ben, got a minute?","createdAt":"2026-12-07T11:44:50.483113520Z"}],"total":1}
```

## 9. POST /v1/conversations/{id}/read

```text
#9 POST http://localhost:7070/v1/conversations/cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653/read
correlation: qa-7304a997-4b06-4585-b3a8-1ecd83b2fe71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7304a997-4b06-4585-b3a8-1ecd83b2fe71
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-7304a997-4b06-4585-b3a8-1ecd83b2fe71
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

{"conversationId":"cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653","unreadCount":0}
```

## 10. GET /v1/conversations/{id}

```text
#10 GET http://localhost:7070/v1/conversations/cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653
correlation: qa-2a9c1926-0758-4ecc-99ee-38abe8e6d749

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a9c1926-0758-4ecc-99ee-38abe8e6d749
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a9c1926-0758-4ecc-99ee-38abe8e6d749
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

{"id":"cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653","subject":"Project kickoff","status":"open","region":"us","participants":["qa-69656bf24ed2","qa-081e153cf5d3"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:50.483102459Z"}
```

## 11. POST /v1/conversations/{id}/messages

```text
#11 POST http://localhost:7070/v1/conversations/cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653/messages
correlation: qa-fae5e6a0-44fe-41b7-9223-29bd8feced5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fae5e6a0-44fe-41b7-9223-29bd8feced5a
Content-Type: application/json

--- request body ---
{"body":"Sure, now works"}

--- response: 201 in 36 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-fae5e6a0-44fe-41b7-9223-29bd8feced5a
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

{"id":"msg_c0356eda-5dd6-49da-adc0-aef391f9441a","conversationId":"cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653","sender":"qa-081e153cf5d3","body":"Sure, now works","createdAt":"2026-12-07T11:44:51.044637427Z"}
```

## 12. POST /v1/conversations/{id}/messages

```text
#12 POST http://localhost:7070/v1/conversations/cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653/messages
correlation: qa-524c7b07-ef40-4a66-98b4-eefe08140f6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-524c7b07-ef40-4a66-98b4-eefe08140f6a
Content-Type: application/json

--- request body ---
{"body":"Calling you"}

--- response: 201 in 20 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-524c7b07-ef40-4a66-98b4-eefe08140f6a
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

{"id":"msg_5a376907-2739-4f92-959d-74887774a510","conversationId":"cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653","sender":"qa-081e153cf5d3","body":"Calling you","createdAt":"2026-12-07T11:44:51.109694495Z"}
```

## 13. GET /v1/conversations/{id}

```text
#13 GET http://localhost:7070/v1/conversations/cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653
correlation: qa-acff658e-c205-455f-a652-9172b1c5a19b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-acff658e-c205-455f-a652-9172b1c5a19b
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-acff658e-c205-455f-a652-9172b1c5a19b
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

{"id":"cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653","subject":"Project kickoff","status":"open","region":"us","participants":["qa-69656bf24ed2","qa-081e153cf5d3"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-07T11:44:50.483102459Z"}
```

## 14. GET /v1/conversations/{id}/messages

```text
#14 GET http://localhost:7070/v1/conversations/cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653/messages
correlation: qa-dd7e4052-07c1-4ea8-83f9-a82cf9a53fbb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd7e4052-07c1-4ea8-83f9-a82cf9a53fbb
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd7e4052-07c1-4ea8-83f9-a82cf9a53fbb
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

{"items":[{"id":"msg_469ab2e6-d238-48eb-998f-8177db906567","conversationId":"cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653","sender":"qa-69656bf24ed2","body":"Hi Ben, got a minute?","createdAt":"2026-12-07T11:44:50.483113520Z"},{"id":"msg_c0356eda-5dd6-49da-adc0-aef391f9441a","conversationId":"cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653","sender":"qa-081e153cf5d3","body":"Sure, now works","createdAt":"2026-12-07T11:44:51.044637427Z"},{"id":"msg_5a376907-2739-4f92-959d-74887774a510","conversationId":"cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653","sender":"qa-081e153cf5d3","body":"Calling you","createdAt":"2026-12-07T11:44:51.109694495Z"}],"total":3}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-d3a30779-a733-4bf6-b81b-5c4952d3e3d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3a30779-a733-4bf6-b81b-5c4952d3e3d2
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3a30779-a733-4bf6-b81b-5c4952d3e3d2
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

{"balance":4,"currency":"credits","accountId":"acc_a54f3273-4eaf-4f61-9a00-473862217549"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-73bbfa98-665a-4ece-912d-a86634f22d47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73bbfa98-665a-4ece-912d-a86634f22d47
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-73bbfa98-665a-4ece-912d-a86634f22d47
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

{"balance":3,"currency":"credits","accountId":"acc_b229f962-9456-418c-b27b-2aa82f9fadaa"}
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-fcb0891a-08dd-405e-b62a-d4866552323a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcb0891a-08dd-405e-b62a-d4866552323a
Content-Type: application/json

--- request body ---
{"handle":"qa-75f037034176","password":"****"}

--- response: 200 in 17 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-fcb0891a-08dd-405e-b62a-d4866552323a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f6851392-e598-43b7-8d2c-0786936da200"}
```

## 18. GET /v1/conversations/{id}

```text
#18 GET http://localhost:7070/v1/conversations/cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653
correlation: qa-02ffb586-eb79-4aa9-be9a-fdf83b7ebade

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02ffb586-eb79-4aa9-be9a-fdf83b7ebade
Content-Type: application/json

--- response: 403 in 9 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-02ffb586-eb79-4aa9-be9a-fdf83b7ebade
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653","correlationId":"qa-02ffb586-eb79-4aa9-be9a-fdf83b7ebade"}
```

## 19. GET /v1/conversations/{id}/messages

```text
#19 GET http://localhost:7070/v1/conversations/cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653/messages
correlation: qa-118a8734-f960-4cf0-ba08-3fb7bfee8af2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-118a8734-f960-4cf0-ba08-3fb7bfee8af2
Content-Type: application/json

--- response: 403 in 9 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-118a8734-f960-4cf0-ba08-3fb7bfee8af2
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653/messages","correlationId":"qa-118a8734-f960-4cf0-ba08-3fb7bfee8af2"}
```

## 20. POST /v1/conversations/{id}/messages

```text
#20 POST http://localhost:7070/v1/conversations/cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653/messages
correlation: qa-919ffeb3-49bf-4332-862d-099e9c72ec5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-919ffeb3-49bf-4332-862d-099e9c72ec5b
Content-Type: application/json

--- request body ---
{"body":"Hello?"}

--- response: 403 in 9 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-919ffeb3-49bf-4332-862d-099e9c72ec5b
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653/messages","correlationId":"qa-919ffeb3-49bf-4332-862d-099e9c72ec5b"}
```

## 21. GET /v1/conversations

```text
#21 GET http://localhost:7070/v1/conversations
correlation: qa-5215060c-cda5-4743-90a1-17b432af5e32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5215060c-cda5-4743-90a1-17b432af5e32
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-5215060c-cda5-4743-90a1-17b432af5e32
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
correlation: qa-3f4b0445-a22e-4c2f-93ec-63bd8951968b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f4b0445-a22e-4c2f-93ec-63bd8951968b
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f4b0445-a22e-4c2f-93ec-63bd8951968b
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

{"balance":5,"currency":"credits","accountId":"acc_f6851392-e598-43b7-8d2c-0786936da200"}
```

## 23. POST /v1/conversations/{id}/close

```text
#23 POST http://localhost:7070/v1/conversations/cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653/close
correlation: qa-e1d5799e-0a95-4d8c-99e7-f3b1f8d96c8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1d5799e-0a95-4d8c-99e7-f3b1f8d96c8c
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-e1d5799e-0a95-4d8c-99e7-f3b1f8d96c8c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 55
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 284

{"id":"cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-69656bf24ed2","qa-081e153cf5d3"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-07T11:44:50.483102459Z","closedAt":"2026-12-07T11:44:51.693747904Z"}
```

## 24. POST /v1/conversations/{id}/close

```text
#24 POST http://localhost:7070/v1/conversations/cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653/close
correlation: qa-3ddeff0c-5f41-4c04-b939-fb082c13aeb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ddeff0c-5f41-4c04-b939-fb082c13aeb9
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ddeff0c-5f41-4c04-b939-fb082c13aeb9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 54
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 284

{"id":"cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-69656bf24ed2","qa-081e153cf5d3"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-07T11:44:50.483102459Z","closedAt":"2026-12-07T11:44:51.693747904Z"}
```

## 25. GET /v1/conversations/{id}/messages

```text
#25 GET http://localhost:7070/v1/conversations/cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653/messages
correlation: qa-abade2f8-b6e4-4575-b867-f74465202980

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-abade2f8-b6e4-4575-b867-f74465202980
Content-Type: application/json

--- response: 200 in 33 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-abade2f8-b6e4-4575-b867-f74465202980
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

{"items":[{"id":"msg_469ab2e6-d238-48eb-998f-8177db906567","conversationId":"cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653","sender":"qa-69656bf24ed2","body":"Hi Ben, got a minute?","createdAt":"2026-12-07T11:44:50.483113520Z"},{"id":"msg_c0356eda-5dd6-49da-adc0-aef391f9441a","conversationId":"cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653","sender":"qa-081e153cf5d3","body":"Sure, now works","createdAt":"2026-12-07T11:44:51.044637427Z"},{"id":"msg_5a376907-2739-4f92-959d-74887774a510","conversationId":"cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653","sender":"qa-081e153cf5d3","body":"Calling you","createdAt":"2026-12-07T11:44:51.109694495Z"}],"total":3}
```

## 26. POST /v1/conversations/{id}/messages

```text
#26 POST http://localhost:7070/v1/conversations/cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653/messages
correlation: qa-04035fd6-91ec-4683-9045-a37dbbe3453f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04035fd6-91ec-4683-9045-a37dbbe3453f
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-04035fd6-91ec-4683-9045-a37dbbe3453f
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_f13a75fc-ad22-4c67-b8ac-3b045d419653/messages","correlationId":"qa-04035fd6-91ec-4683-9045-a37dbbe3453f"}
```

## 27. GET /v1/credits/balance

```text
#27 GET http://localhost:7070/v1/credits/balance
correlation: qa-907d81cb-3524-44be-96bb-0f773225c74c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-907d81cb-3524-44be-96bb-0f773225c74c
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-907d81cb-3524-44be-96bb-0f773225c74c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 50
RateLimit-Reset: 9
X-Served-Region: us
Content-Length: 89

{"balance":3,"currency":"credits","accountId":"acc_b229f962-9456-418c-b27b-2aa82f9fadaa"}
```

## 28. DELETE /v1/accounts/me

```text
#28 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0c4fe255-8604-4f99-964f-16267c1eb416

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c4fe255-8604-4f99-964f-16267c1eb416
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0c4fe255-8604-4f99-964f-16267c1eb416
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
correlation: qa-0514f3a9-451e-45d0-8732-c21138f13610

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0514f3a9-451e-45d0-8732-c21138f13610
Content-Type: application/json

--- request body ---
{"handle":"qa-75f037034176","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0514f3a9-451e-45d0-8732-c21138f13610
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 558
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0514f3a9-451e-45d0-8732-c21138f13610"}
```

## 30. DELETE /v1/accounts/me

```text
#30 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-56ea2f2b-bf4e-48c8-9a4f-dff886f48958

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56ea2f2b-bf4e-48c8-9a4f-dff886f48958
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-56ea2f2b-bf4e-48c8-9a4f-dff886f48958
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 49
RateLimit-Reset: 9
X-Served-Region: us
```

## 31. POST /v1/auth/token

```text
#31 POST http://localhost:7070/v1/auth/token
correlation: qa-7360cb60-6650-4507-8a5a-0e96b0f853d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7360cb60-6650-4507-8a5a-0e96b0f853d0
Content-Type: application/json

--- request body ---
{"handle":"qa-081e153cf5d3","password":"****"}

--- response: 401 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7360cb60-6650-4507-8a5a-0e96b0f853d0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7360cb60-6650-4507-8a5a-0e96b0f853d0"}
```

## 32. DELETE /v1/accounts/me

```text
#32 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-edf25767-3794-4c90-a878-f92be1f37063

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edf25767-3794-4c90-a878-f92be1f37063
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-edf25767-3794-4c90-a878-f92be1f37063
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 53
RateLimit-Reset: 9
X-Served-Region: eu
```

## 33. POST /v1/auth/token

```text
#33 POST http://localhost:7070/v1/auth/token
correlation: qa-74b4eca2-837c-4f98-8841-3044a305aab7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74b4eca2-837c-4f98-8841-3044a305aab7
Content-Type: application/json

--- request body ---
{"handle":"qa-69656bf24ed2","password":"****"}

--- response: 401 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-74b4eca2-837c-4f98-8841-3044a305aab7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 556
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-74b4eca2-837c-4f98-8841-3044a305aab7"}
```
