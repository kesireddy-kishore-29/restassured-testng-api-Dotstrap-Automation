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
| 1 | `POST /v1/accounts` | 201 | 492 | `qa-71bc9978-65a6-4adc-a128-645dba66481b` |
| 2 | `POST /v1/accounts` | 201 | 40 | `qa-4a7a8812-3dd8-4692-a289-2c8715050ffb` |
| 3 | `POST /v1/accounts` | 201 | 31 | `qa-556f0db2-b4a3-4707-8fac-9a42982eb627` |
| 4 | `POST /v1/auth/token` | 200 | 39 | `qa-ee8f3727-4c2e-4ea7-9b15-98dc7423504e` |
| 5 | `POST /v1/conversations` | 201 | 44 | `qa-687c464b-b802-4b07-922f-c157bddd3f6f` |
| 6 | `POST /v1/auth/token` | 200 | 37 | `qa-a2d540c7-e956-4839-b23b-96cadc8829f8` |
| 7 | `GET /v1/conversations` | 200 | 57 | `qa-b666fdca-2555-4382-8a43-8597a9473c8b` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 35 | `qa-091d72ee-46f5-469c-b955-7c9d5b108f0e` |
| 9 | `POST /v1/conversations/{id}/read` | 200 | 30 | `qa-6063ef9b-c6d1-4a85-a261-53ec4c4448a3` |
| 10 | `GET /v1/conversations/{id}` | 200 | 12 | `qa-05c7db88-9c1b-49bb-919b-30eb3280d360` |
| 11 | `POST /v1/conversations/{id}/messages` | 201 | 19 | `qa-37207d27-9d6c-4854-9f4b-63e6c4d9d3be` |
| 12 | `POST /v1/conversations/{id}/messages` | 201 | 22 | `qa-5ee37bc2-966d-4259-8e76-4fd879ad5737` |
| 13 | `GET /v1/conversations/{id}` | 200 | 36 | `qa-1a9a9365-462c-4ec4-b80d-5eef3d2e4ee0` |
| 14 | `GET /v1/conversations/{id}/messages` | 200 | 24 | `qa-7048e9d4-96f7-49b1-b6ff-dd5e81c15ad0` |
| 15 | `GET /v1/credits/balance` | 200 | 12 | `qa-97a024d2-c514-4a6f-a33e-683bff9740d7` |
| 16 | `GET /v1/credits/balance` | 200 | 6 | `qa-f470ecc0-0f4d-412b-8b33-2d6ec920bfef` |
| 17 | `POST /v1/auth/token` | 200 | 14 | `qa-523fe750-5068-4791-8271-8dd8cd076a9c` |
| 18 | `GET /v1/conversations/{id}` | 403 | 5 | `qa-b456cbf5-7869-4aa1-a854-30d7b3594346` |
| 19 | `GET /v1/conversations/{id}/messages` | 403 | 10 | `qa-91315661-9ebe-4540-9242-f8ae0b22778e` |
| 20 | `POST /v1/conversations/{id}/messages` | 403 | 9 | `qa-b56f250b-9e5d-4f16-bd26-ba07d77f331e` |
| 21 | `GET /v1/conversations` | 200 | 7 | `qa-58be06de-cc07-4bb7-89ff-942cbac3437e` |
| 22 | `GET /v1/credits/balance` | 200 | 5 | `qa-a99f67dc-fd2c-48ad-9d39-856d8b89dd69` |
| 23 | `POST /v1/conversations/{id}/close` | 200 | 6 | `qa-500850de-4293-4aea-96a5-99a6a0225676` |
| 24 | `POST /v1/conversations/{id}/close` | 200 | 6 | `qa-5ed90d9a-eee3-4676-aec1-93b10265dc68` |
| 25 | `GET /v1/conversations/{id}/messages` | 200 | 6 | `qa-0b39c6fa-7dd6-4448-8bc2-cc7e6a98ffd9` |
| 26 | `POST /v1/conversations/{id}/messages` | 409 | 5 | `qa-0c0568c0-26ff-4290-ba04-65c4113931a1` |
| 27 | `GET /v1/credits/balance` | 200 | 6 | `qa-2a449060-b11f-460d-a4fd-4633d00384f2` |
| 28 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-4b57b068-cdd8-4ea0-837b-5930664bc7ef` |
| 29 | `POST /v1/auth/token` | 401 | 5 | `qa-5fe18136-0df1-4229-938b-07b1786f6379` |
| 30 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-8ef92cbf-fb68-4bc4-ab6f-70f4994f96c9` |
| 31 | `POST /v1/auth/token` | 401 | 5 | `qa-d6db5edc-7d85-47d0-8b4b-8d5df8f20053` |
| 32 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-b37fec49-e997-440c-9c50-b959c09eb496` |
| 33 | `POST /v1/auth/token` | 401 | 4 | `qa-dda98577-3186-42a6-8711-fb82316bb5cc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-71bc9978-65a6-4adc-a128-645dba66481b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71bc9978-65a6-4adc-a128-645dba66481b
Content-Type: application/json

--- request body ---
{"handle":"qa-4e087a6b11aa","displayName":"QA 4e087a6b11aa","password":"****","region":"eu"}

--- response: 201 in 492 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-71bc9978-65a6-4adc-a128-645dba66481b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-4e087a6b11aa
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f1a6909c-04b2-4c32-8231-b0269f41fdd3","handle":"qa-4e087a6b11aa","displayName":"QA 4e087a6b11aa","region":"eu","role":"user","createdAt":"2026-12-17T08:35:49.215464009Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4a7a8812-3dd8-4692-a289-2c8715050ffb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a7a8812-3dd8-4692-a289-2c8715050ffb
Content-Type: application/json

--- request body ---
{"handle":"qa-7d5edf4358fb","displayName":"QA 7d5edf4358fb","password":"****","region":"us"}

--- response: 201 in 40 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a7a8812-3dd8-4692-a289-2c8715050ffb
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
Location: /v1/accounts/qa-7d5edf4358fb
X-Served-Region: us
Content-Length: 181

{"id":"acc_fe622520-e2b8-42f0-bb3a-bc40c1de27b7","handle":"qa-7d5edf4358fb","displayName":"QA 7d5edf4358fb","region":"us","role":"user","createdAt":"2026-12-17T08:35:49.600269917Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-556f0db2-b4a3-4707-8fac-9a42982eb627

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-556f0db2-b4a3-4707-8fac-9a42982eb627
Content-Type: application/json

--- request body ---
{"handle":"qa-89e19c0c5c6a","displayName":"QA 89e19c0c5c6a","password":"****","region":"in"}

--- response: 201 in 31 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-556f0db2-b4a3-4707-8fac-9a42982eb627
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Location: /v1/accounts/qa-89e19c0c5c6a
X-Served-Region: in
Content-Length: 181

{"id":"acc_bdd31a38-ed20-4b67-b5b5-3bc68217006c","handle":"qa-89e19c0c5c6a","displayName":"QA 89e19c0c5c6a","region":"in","role":"user","createdAt":"2026-12-17T08:35:49.648161298Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-ee8f3727-4c2e-4ea7-9b15-98dc7423504e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee8f3727-4c2e-4ea7-9b15-98dc7423504e
Content-Type: application/json

--- request body ---
{"handle":"qa-4e087a6b11aa","password":"****"}

--- response: 200 in 39 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee8f3727-4c2e-4ea7-9b15-98dc7423504e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f1a6909c-04b2-4c32-8231-b0269f41fdd3"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-687c464b-b802-4b07-922f-c157bddd3f6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-687c464b-b802-4b07-922f-c157bddd3f6f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7d5edf4358fb","subject":"Project kickoff","message":"Hi Ben, got a minute?"}

--- response: 201 in 44 ms ---
Date: Thu, 17 Dec 2026 08:35:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-687c464b-b802-4b07-922f-c157bddd3f6f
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
Location: /v1/conversations/cnv_175a0367-117e-4d3b-9f7e-aa8147916e92
X-Data-Region: us
Content-Length: 238

{"id":"cnv_175a0367-117e-4d3b-9f7e-aa8147916e92","subject":"Project kickoff","status":"open","region":"us","participants":["qa-4e087a6b11aa","qa-7d5edf4358fb"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:49.789923598Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a2d540c7-e956-4839-b23b-96cadc8829f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2d540c7-e956-4839-b23b-96cadc8829f8
Content-Type: application/json

--- request body ---
{"handle":"qa-7d5edf4358fb","password":"****"}

--- response: 200 in 37 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2d540c7-e956-4839-b23b-96cadc8829f8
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fe622520-e2b8-42f0-bb3a-bc40c1de27b7"}
```

## 7. GET /v1/conversations

```text
#7 GET http://localhost:7070/v1/conversations
correlation: qa-b666fdca-2555-4382-8a43-8597a9473c8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b666fdca-2555-4382-8a43-8597a9473c8b
Content-Type: application/json

--- response: 200 in 57 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-b666fdca-2555-4382-8a43-8597a9473c8b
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

{"items":[{"id":"cnv_175a0367-117e-4d3b-9f7e-aa8147916e92","subject":"Project kickoff","status":"open","region":"us","participants":["qa-4e087a6b11aa","qa-7d5edf4358fb"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-17T08:35:49.789923598Z"}],"total":1}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_175a0367-117e-4d3b-9f7e-aa8147916e92/messages
correlation: qa-091d72ee-46f5-469c-b955-7c9d5b108f0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-091d72ee-46f5-469c-b955-7c9d5b108f0e
Content-Type: application/json

--- response: 200 in 35 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-091d72ee-46f5-469c-b955-7c9d5b108f0e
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

{"items":[{"id":"msg_6e8c74d2-a458-4d1a-9649-000ba8078a2c","conversationId":"cnv_175a0367-117e-4d3b-9f7e-aa8147916e92","sender":"qa-4e087a6b11aa","body":"Hi Ben, got a minute?","createdAt":"2026-12-17T08:35:49.789950428Z"}],"total":1}
```

## 9. POST /v1/conversations/{id}/read

```text
#9 POST http://localhost:7070/v1/conversations/cnv_175a0367-117e-4d3b-9f7e-aa8147916e92/read
correlation: qa-6063ef9b-c6d1-4a85-a261-53ec4c4448a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6063ef9b-c6d1-4a85-a261-53ec4c4448a3
Content-Type: application/json

--- response: 200 in 30 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-6063ef9b-c6d1-4a85-a261-53ec4c4448a3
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

{"conversationId":"cnv_175a0367-117e-4d3b-9f7e-aa8147916e92","unreadCount":0}
```

## 10. GET /v1/conversations/{id}

```text
#10 GET http://localhost:7070/v1/conversations/cnv_175a0367-117e-4d3b-9f7e-aa8147916e92
correlation: qa-05c7db88-9c1b-49bb-919b-30eb3280d360

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05c7db88-9c1b-49bb-919b-30eb3280d360
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-05c7db88-9c1b-49bb-919b-30eb3280d360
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

{"id":"cnv_175a0367-117e-4d3b-9f7e-aa8147916e92","subject":"Project kickoff","status":"open","region":"us","participants":["qa-4e087a6b11aa","qa-7d5edf4358fb"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:49.789923598Z"}
```

## 11. POST /v1/conversations/{id}/messages

```text
#11 POST http://localhost:7070/v1/conversations/cnv_175a0367-117e-4d3b-9f7e-aa8147916e92/messages
correlation: qa-37207d27-9d6c-4854-9f4b-63e6c4d9d3be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37207d27-9d6c-4854-9f4b-63e6c4d9d3be
Content-Type: application/json

--- request body ---
{"body":"Sure, now works"}

--- response: 201 in 19 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-37207d27-9d6c-4854-9f4b-63e6c4d9d3be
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

{"id":"msg_00ec8180-4fb8-4bab-a2f8-8d8dad741f1d","conversationId":"cnv_175a0367-117e-4d3b-9f7e-aa8147916e92","sender":"qa-7d5edf4358fb","body":"Sure, now works","createdAt":"2026-12-17T08:35:50.530083441Z"}
```

## 12. POST /v1/conversations/{id}/messages

```text
#12 POST http://localhost:7070/v1/conversations/cnv_175a0367-117e-4d3b-9f7e-aa8147916e92/messages
correlation: qa-5ee37bc2-966d-4259-8e76-4fd879ad5737

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ee37bc2-966d-4259-8e76-4fd879ad5737
Content-Type: application/json

--- request body ---
{"body":"Calling you"}

--- response: 201 in 22 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ee37bc2-966d-4259-8e76-4fd879ad5737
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

{"id":"msg_8672da8e-6281-43dd-9b90-76f0bb5c2403","conversationId":"cnv_175a0367-117e-4d3b-9f7e-aa8147916e92","sender":"qa-7d5edf4358fb","body":"Calling you","createdAt":"2026-12-17T08:35:50.594920036Z"}
```

## 13. GET /v1/conversations/{id}

```text
#13 GET http://localhost:7070/v1/conversations/cnv_175a0367-117e-4d3b-9f7e-aa8147916e92
correlation: qa-1a9a9365-462c-4ec4-b80d-5eef3d2e4ee0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a9a9365-462c-4ec4-b80d-5eef3d2e4ee0
Content-Type: application/json

--- response: 200 in 36 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-1a9a9365-462c-4ec4-b80d-5eef3d2e4ee0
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

{"id":"cnv_175a0367-117e-4d3b-9f7e-aa8147916e92","subject":"Project kickoff","status":"open","region":"us","participants":["qa-4e087a6b11aa","qa-7d5edf4358fb"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-17T08:35:49.789923598Z"}
```

## 14. GET /v1/conversations/{id}/messages

```text
#14 GET http://localhost:7070/v1/conversations/cnv_175a0367-117e-4d3b-9f7e-aa8147916e92/messages
correlation: qa-7048e9d4-96f7-49b1-b6ff-dd5e81c15ad0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7048e9d4-96f7-49b1-b6ff-dd5e81c15ad0
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-7048e9d4-96f7-49b1-b6ff-dd5e81c15ad0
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

{"items":[{"id":"msg_6e8c74d2-a458-4d1a-9649-000ba8078a2c","conversationId":"cnv_175a0367-117e-4d3b-9f7e-aa8147916e92","sender":"qa-4e087a6b11aa","body":"Hi Ben, got a minute?","createdAt":"2026-12-17T08:35:49.789950428Z"},{"id":"msg_00ec8180-4fb8-4bab-a2f8-8d8dad741f1d","conversationId":"cnv_175a0367-117e-4d3b-9f7e-aa8147916e92","sender":"qa-7d5edf4358fb","body":"Sure, now works","createdAt":"2026-12-17T08:35:50.530083441Z"},{"id":"msg_8672da8e-6281-43dd-9b90-76f0bb5c2403","conversationId":"cnv_175a0367-117e-4d3b-9f7e-aa8147916e92","sender":"qa-7d5edf4358fb","body":"Calling you","createdAt":"2026-12-17T08:35:50.594920036Z"}],"total":3}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-97a024d2-c514-4a6f-a33e-683bff9740d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97a024d2-c514-4a6f-a33e-683bff9740d7
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-97a024d2-c514-4a6f-a33e-683bff9740d7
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

{"balance":4,"currency":"credits","accountId":"acc_f1a6909c-04b2-4c32-8231-b0269f41fdd3"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-f470ecc0-0f4d-412b-8b33-2d6ec920bfef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f470ecc0-0f4d-412b-8b33-2d6ec920bfef
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-f470ecc0-0f4d-412b-8b33-2d6ec920bfef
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

{"balance":3,"currency":"credits","accountId":"acc_fe622520-e2b8-42f0-bb3a-bc40c1de27b7"}
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-523fe750-5068-4791-8271-8dd8cd076a9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-523fe750-5068-4791-8271-8dd8cd076a9c
Content-Type: application/json

--- request body ---
{"handle":"qa-89e19c0c5c6a","password":"****"}

--- response: 200 in 14 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-523fe750-5068-4791-8271-8dd8cd076a9c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bdd31a38-ed20-4b67-b5b5-3bc68217006c"}
```

## 18. GET /v1/conversations/{id}

```text
#18 GET http://localhost:7070/v1/conversations/cnv_175a0367-117e-4d3b-9f7e-aa8147916e92
correlation: qa-b456cbf5-7869-4aa1-a854-30d7b3594346

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b456cbf5-7869-4aa1-a854-30d7b3594346
Content-Type: application/json

--- response: 403 in 5 ms ---
Date: Thu, 17 Dec 2026 08:35:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b456cbf5-7869-4aa1-a854-30d7b3594346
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_175a0367-117e-4d3b-9f7e-aa8147916e92","correlationId":"qa-b456cbf5-7869-4aa1-a854-30d7b3594346"}
```

## 19. GET /v1/conversations/{id}/messages

```text
#19 GET http://localhost:7070/v1/conversations/cnv_175a0367-117e-4d3b-9f7e-aa8147916e92/messages
correlation: qa-91315661-9ebe-4540-9242-f8ae0b22778e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91315661-9ebe-4540-9242-f8ae0b22778e
Content-Type: application/json

--- response: 403 in 10 ms ---
Date: Thu, 17 Dec 2026 08:35:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-91315661-9ebe-4540-9242-f8ae0b22778e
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_175a0367-117e-4d3b-9f7e-aa8147916e92/messages","correlationId":"qa-91315661-9ebe-4540-9242-f8ae0b22778e"}
```

## 20. POST /v1/conversations/{id}/messages

```text
#20 POST http://localhost:7070/v1/conversations/cnv_175a0367-117e-4d3b-9f7e-aa8147916e92/messages
correlation: qa-b56f250b-9e5d-4f16-bd26-ba07d77f331e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b56f250b-9e5d-4f16-bd26-ba07d77f331e
Content-Type: application/json

--- request body ---
{"body":"Hello?"}

--- response: 403 in 9 ms ---
Date: Thu, 17 Dec 2026 08:35:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b56f250b-9e5d-4f16-bd26-ba07d77f331e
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_175a0367-117e-4d3b-9f7e-aa8147916e92/messages","correlationId":"qa-b56f250b-9e5d-4f16-bd26-ba07d77f331e"}
```

## 21. GET /v1/conversations

```text
#21 GET http://localhost:7070/v1/conversations
correlation: qa-58be06de-cc07-4bb7-89ff-942cbac3437e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58be06de-cc07-4bb7-89ff-942cbac3437e
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 17 Dec 2026 08:35:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-58be06de-cc07-4bb7-89ff-942cbac3437e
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
correlation: qa-a99f67dc-fd2c-48ad-9d39-856d8b89dd69

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a99f67dc-fd2c-48ad-9d39-856d8b89dd69
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 17 Dec 2026 08:35:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-a99f67dc-fd2c-48ad-9d39-856d8b89dd69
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

{"balance":5,"currency":"credits","accountId":"acc_bdd31a38-ed20-4b67-b5b5-3bc68217006c"}
```

## 23. POST /v1/conversations/{id}/close

```text
#23 POST http://localhost:7070/v1/conversations/cnv_175a0367-117e-4d3b-9f7e-aa8147916e92/close
correlation: qa-500850de-4293-4aea-96a5-99a6a0225676

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-500850de-4293-4aea-96a5-99a6a0225676
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 17 Dec 2026 08:35:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-500850de-4293-4aea-96a5-99a6a0225676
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

{"id":"cnv_175a0367-117e-4d3b-9f7e-aa8147916e92","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-4e087a6b11aa","qa-7d5edf4358fb"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-17T08:35:49.789923598Z","closedAt":"2026-12-17T08:35:51.120169290Z"}
```

## 24. POST /v1/conversations/{id}/close

```text
#24 POST http://localhost:7070/v1/conversations/cnv_175a0367-117e-4d3b-9f7e-aa8147916e92/close
correlation: qa-5ed90d9a-eee3-4676-aec1-93b10265dc68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ed90d9a-eee3-4676-aec1-93b10265dc68
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 17 Dec 2026 08:35:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ed90d9a-eee3-4676-aec1-93b10265dc68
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

{"id":"cnv_175a0367-117e-4d3b-9f7e-aa8147916e92","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-4e087a6b11aa","qa-7d5edf4358fb"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-17T08:35:49.789923598Z","closedAt":"2026-12-17T08:35:51.120169290Z"}
```

## 25. GET /v1/conversations/{id}/messages

```text
#25 GET http://localhost:7070/v1/conversations/cnv_175a0367-117e-4d3b-9f7e-aa8147916e92/messages
correlation: qa-0b39c6fa-7dd6-4448-8bc2-cc7e6a98ffd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b39c6fa-7dd6-4448-8bc2-cc7e6a98ffd9
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 17 Dec 2026 08:35:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b39c6fa-7dd6-4448-8bc2-cc7e6a98ffd9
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

{"items":[{"id":"msg_6e8c74d2-a458-4d1a-9649-000ba8078a2c","conversationId":"cnv_175a0367-117e-4d3b-9f7e-aa8147916e92","sender":"qa-4e087a6b11aa","body":"Hi Ben, got a minute?","createdAt":"2026-12-17T08:35:49.789950428Z"},{"id":"msg_00ec8180-4fb8-4bab-a2f8-8d8dad741f1d","conversationId":"cnv_175a0367-117e-4d3b-9f7e-aa8147916e92","sender":"qa-7d5edf4358fb","body":"Sure, now works","createdAt":"2026-12-17T08:35:50.530083441Z"},{"id":"msg_8672da8e-6281-43dd-9b90-76f0bb5c2403","conversationId":"cnv_175a0367-117e-4d3b-9f7e-aa8147916e92","sender":"qa-7d5edf4358fb","body":"Calling you","createdAt":"2026-12-17T08:35:50.594920036Z"}],"total":3}
```

## 26. POST /v1/conversations/{id}/messages

```text
#26 POST http://localhost:7070/v1/conversations/cnv_175a0367-117e-4d3b-9f7e-aa8147916e92/messages
correlation: qa-0c0568c0-26ff-4290-ba04-65c4113931a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c0568c0-26ff-4290-ba04-65c4113931a1
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 5 ms ---
Date: Thu, 17 Dec 2026 08:35:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0c0568c0-26ff-4290-ba04-65c4113931a1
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_175a0367-117e-4d3b-9f7e-aa8147916e92/messages","correlationId":"qa-0c0568c0-26ff-4290-ba04-65c4113931a1"}
```

## 27. GET /v1/credits/balance

```text
#27 GET http://localhost:7070/v1/credits/balance
correlation: qa-2a449060-b11f-460d-a4fd-4633d00384f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a449060-b11f-460d-a4fd-4633d00384f2
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 17 Dec 2026 08:35:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a449060-b11f-460d-a4fd-4633d00384f2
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

{"balance":3,"currency":"credits","accountId":"acc_fe622520-e2b8-42f0-bb3a-bc40c1de27b7"}
```

## 28. DELETE /v1/accounts/me

```text
#28 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4b57b068-cdd8-4ea0-837b-5930664bc7ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b57b068-cdd8-4ea0-837b-5930664bc7ef
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Thu, 17 Dec 2026 08:35:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4b57b068-cdd8-4ea0-837b-5930664bc7ef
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
correlation: qa-5fe18136-0df1-4229-938b-07b1786f6379

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5fe18136-0df1-4229-938b-07b1786f6379
Content-Type: application/json

--- request body ---
{"handle":"qa-89e19c0c5c6a","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 17 Dec 2026 08:35:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5fe18136-0df1-4229-938b-07b1786f6379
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5fe18136-0df1-4229-938b-07b1786f6379"}
```

## 30. DELETE /v1/accounts/me

```text
#30 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8ef92cbf-fb68-4bc4-ab6f-70f4994f96c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ef92cbf-fb68-4bc4-ab6f-70f4994f96c9
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Thu, 17 Dec 2026 08:35:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8ef92cbf-fb68-4bc4-ab6f-70f4994f96c9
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
correlation: qa-d6db5edc-7d85-47d0-8b4b-8d5df8f20053

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6db5edc-7d85-47d0-8b4b-8d5df8f20053
Content-Type: application/json

--- request body ---
{"handle":"qa-7d5edf4358fb","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 17 Dec 2026 08:35:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d6db5edc-7d85-47d0-8b4b-8d5df8f20053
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d6db5edc-7d85-47d0-8b4b-8d5df8f20053"}
```

## 32. DELETE /v1/accounts/me

```text
#32 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b37fec49-e997-440c-9c50-b959c09eb496

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b37fec49-e997-440c-9c50-b959c09eb496
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Thu, 17 Dec 2026 08:35:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b37fec49-e997-440c-9c50-b959c09eb496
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
correlation: qa-dda98577-3186-42a6-8711-fb82316bb5cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dda98577-3186-42a6-8711-fb82316bb5cc
Content-Type: application/json

--- request body ---
{"handle":"qa-4e087a6b11aa","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 17 Dec 2026 08:35:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dda98577-3186-42a6-8711-fb82316bb5cc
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dda98577-3186-42a6-8711-fb82316bb5cc"}
```
