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
| 1 | `POST /v1/accounts` | 201 | 496 | `qa-8d8a0aed-d8b6-440a-b942-a60b58b7302d` |
| 2 | `POST /v1/accounts` | 201 | 51 | `qa-3f6294fd-221d-48bb-82f0-8f5c62bdfd6c` |
| 3 | `POST /v1/accounts` | 201 | 48 | `qa-3f1c8f52-e7e7-405f-a626-6b92b9be0dee` |
| 4 | `POST /v1/auth/token` | 200 | 23 | `qa-2c836885-bb82-42c3-952b-5d5b01688be5` |
| 5 | `POST /v1/conversations` | 201 | 26 | `qa-81e01325-e4b5-4746-87fe-c0692ce5c10d` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-8dfb90d2-7795-4861-811d-df754d76b9e5` |
| 7 | `GET /v1/conversations` | 200 | 34 | `qa-001dbb7b-40d8-49c3-a178-824945a4ee48` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 19 | `qa-3eef6337-3d13-4997-9415-e38055fc6c89` |
| 9 | `POST /v1/conversations/{id}/read` | 200 | 23 | `qa-588e595d-3e3e-4646-b469-53064e6e158e` |
| 10 | `GET /v1/conversations/{id}` | 200 | 43 | `qa-126ca01c-1885-49b4-af0d-6fd111af77a9` |
| 11 | `POST /v1/conversations/{id}/messages` | 201 | 53 | `qa-53f5c53b-555a-4d7e-a85d-9a5f1fbad922` |
| 12 | `POST /v1/conversations/{id}/messages` | 201 | 18 | `qa-0c2a7442-47e2-4915-a481-557b2019506c` |
| 13 | `GET /v1/conversations/{id}` | 200 | 24 | `qa-1b332e70-ed64-495b-a9c3-2a75abedefe3` |
| 14 | `GET /v1/conversations/{id}/messages` | 200 | 7 | `qa-e087b8fe-2a56-47af-9634-45b18dde8782` |
| 15 | `GET /v1/credits/balance` | 200 | 16 | `qa-f52975bb-0ca6-46e7-9329-d7b117b94382` |
| 16 | `GET /v1/credits/balance` | 200 | 15 | `qa-609063e6-f9f7-4f56-aebf-fbcc9b56d0d2` |
| 17 | `POST /v1/auth/token` | 200 | 25 | `qa-4ccc7b58-a992-4ba1-a024-544424d63d7f` |
| 18 | `GET /v1/conversations/{id}` | 403 | 13 | `qa-310c6504-382a-4e6d-bb65-d5f1d480b9e1` |
| 19 | `GET /v1/conversations/{id}/messages` | 403 | 11 | `qa-9ab12d57-463e-4b68-bcfc-81ba0aedaa9c` |
| 20 | `POST /v1/conversations/{id}/messages` | 403 | 8 | `qa-02bc61d5-51e5-4e96-85b8-fcdba8f7adde` |
| 21 | `GET /v1/conversations` | 200 | 6 | `qa-134db437-db63-4aca-b4f7-e9d8f07aadfa` |
| 22 | `GET /v1/credits/balance` | 200 | 6 | `qa-f46967dc-adee-4e07-8d02-180e096c8146` |
| 23 | `POST /v1/conversations/{id}/close` | 200 | 8 | `qa-19dc7267-4ed0-48de-97dd-7051ec7c21e6` |
| 24 | `POST /v1/conversations/{id}/close` | 200 | 6 | `qa-7ef11bf4-39e1-40a1-a4eb-423e536749aa` |
| 25 | `GET /v1/conversations/{id}/messages` | 200 | 10 | `qa-b1521a5f-cb43-422f-a51f-1cd814130359` |
| 26 | `POST /v1/conversations/{id}/messages` | 409 | 6 | `qa-89158be6-64e5-4835-8f5e-d01d6b4ed9af` |
| 27 | `GET /v1/credits/balance` | 200 | 6 | `qa-f220a0bf-12ec-4f56-a74d-bbb69c091c62` |
| 28 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-9ff7a03a-d7c8-4794-84f5-851e05585820` |
| 29 | `POST /v1/auth/token` | 401 | 10 | `qa-dcab2855-447d-4fbb-a368-563607bf77c8` |
| 30 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-04fbba7d-eaa4-4026-8d0f-9e931dd26ab8` |
| 31 | `POST /v1/auth/token` | 401 | 6 | `qa-c474afdc-3d6a-4fb2-93d5-8011a9c14733` |
| 32 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-07819809-7959-4d51-8113-68deab60cc1e` |
| 33 | `POST /v1/auth/token` | 401 | 8 | `qa-016eb315-8a5b-480a-ae5e-1cb36376f1bd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8d8a0aed-d8b6-440a-b942-a60b58b7302d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d8a0aed-d8b6-440a-b942-a60b58b7302d
Content-Type: application/json

--- request body ---
{"handle":"qa-ec6af2734661","displayName":"QA ec6af2734661","password":"****","region":"eu"}

--- response: 201 in 496 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d8a0aed-d8b6-440a-b942-a60b58b7302d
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
Location: /v1/accounts/qa-ec6af2734661
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b1634c87-3aac-4d42-914e-2295b60be284","handle":"qa-ec6af2734661","displayName":"QA ec6af2734661","region":"eu","role":"user","createdAt":"2026-12-11T18:22:15.514228362Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3f6294fd-221d-48bb-82f0-8f5c62bdfd6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f6294fd-221d-48bb-82f0-8f5c62bdfd6c
Content-Type: application/json

--- request body ---
{"handle":"qa-c4501f96a91b","displayName":"QA c4501f96a91b","password":"****","region":"us"}

--- response: 201 in 51 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f6294fd-221d-48bb-82f0-8f5c62bdfd6c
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
Location: /v1/accounts/qa-c4501f96a91b
X-Served-Region: us
Content-Length: 181

{"id":"acc_20b50ab1-cc09-474a-a1a5-1d4a13821006","handle":"qa-c4501f96a91b","displayName":"QA c4501f96a91b","region":"us","role":"user","createdAt":"2026-12-11T18:22:15.954739546Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-3f1c8f52-e7e7-405f-a626-6b92b9be0dee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f1c8f52-e7e7-405f-a626-6b92b9be0dee
Content-Type: application/json

--- request body ---
{"handle":"qa-bbe857c28ec1","displayName":"QA bbe857c28ec1","password":"****","region":"in"}

--- response: 201 in 48 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f1c8f52-e7e7-405f-a626-6b92b9be0dee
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
Location: /v1/accounts/qa-bbe857c28ec1
X-Served-Region: in
Content-Length: 181

{"id":"acc_cd076106-e003-4afe-b0c3-a39273c567c5","handle":"qa-bbe857c28ec1","displayName":"QA bbe857c28ec1","region":"in","role":"user","createdAt":"2026-12-11T18:22:16.024662980Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-2c836885-bb82-42c3-952b-5d5b01688be5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c836885-bb82-42c3-952b-5d5b01688be5
Content-Type: application/json

--- request body ---
{"handle":"qa-ec6af2734661","password":"****"}

--- response: 200 in 23 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c836885-bb82-42c3-952b-5d5b01688be5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b1634c87-3aac-4d42-914e-2295b60be284"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-81e01325-e4b5-4746-87fe-c0692ce5c10d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81e01325-e4b5-4746-87fe-c0692ce5c10d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c4501f96a91b","subject":"Project kickoff","message":"Hi Ben, got a minute?"}

--- response: 201 in 26 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-81e01325-e4b5-4746-87fe-c0692ce5c10d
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
Location: /v1/conversations/cnv_a704acc3-f773-4c8d-8d52-f319262cecdc
X-Data-Region: us
Content-Length: 238

{"id":"cnv_a704acc3-f773-4c8d-8d52-f319262cecdc","subject":"Project kickoff","status":"open","region":"us","participants":["qa-ec6af2734661","qa-c4501f96a91b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:16.167633017Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8dfb90d2-7795-4861-811d-df754d76b9e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8dfb90d2-7795-4861-811d-df754d76b9e5
Content-Type: application/json

--- request body ---
{"handle":"qa-c4501f96a91b","password":"****"}

--- response: 200 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-8dfb90d2-7795-4861-811d-df754d76b9e5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_20b50ab1-cc09-474a-a1a5-1d4a13821006"}
```

## 7. GET /v1/conversations

```text
#7 GET http://localhost:7070/v1/conversations
correlation: qa-001dbb7b-40d8-49c3-a178-824945a4ee48

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-001dbb7b-40d8-49c3-a178-824945a4ee48
Content-Type: application/json

--- response: 200 in 34 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-001dbb7b-40d8-49c3-a178-824945a4ee48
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

{"items":[{"id":"cnv_a704acc3-f773-4c8d-8d52-f319262cecdc","subject":"Project kickoff","status":"open","region":"us","participants":["qa-ec6af2734661","qa-c4501f96a91b"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-11T18:22:16.167633017Z"}],"total":1}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_a704acc3-f773-4c8d-8d52-f319262cecdc/messages
correlation: qa-3eef6337-3d13-4997-9415-e38055fc6c89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3eef6337-3d13-4997-9415-e38055fc6c89
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-3eef6337-3d13-4997-9415-e38055fc6c89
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

{"items":[{"id":"msg_936b3efd-560b-4153-8447-39b74d1f5644","conversationId":"cnv_a704acc3-f773-4c8d-8d52-f319262cecdc","sender":"qa-ec6af2734661","body":"Hi Ben, got a minute?","createdAt":"2026-12-11T18:22:16.167643070Z"}],"total":1}
```

## 9. POST /v1/conversations/{id}/read

```text
#9 POST http://localhost:7070/v1/conversations/cnv_a704acc3-f773-4c8d-8d52-f319262cecdc/read
correlation: qa-588e595d-3e3e-4646-b469-53064e6e158e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-588e595d-3e3e-4646-b469-53064e6e158e
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-588e595d-3e3e-4646-b469-53064e6e158e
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

{"conversationId":"cnv_a704acc3-f773-4c8d-8d52-f319262cecdc","unreadCount":0}
```

## 10. GET /v1/conversations/{id}

```text
#10 GET http://localhost:7070/v1/conversations/cnv_a704acc3-f773-4c8d-8d52-f319262cecdc
correlation: qa-126ca01c-1885-49b4-af0d-6fd111af77a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-126ca01c-1885-49b4-af0d-6fd111af77a9
Content-Type: application/json

--- response: 200 in 43 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-126ca01c-1885-49b4-af0d-6fd111af77a9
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

{"id":"cnv_a704acc3-f773-4c8d-8d52-f319262cecdc","subject":"Project kickoff","status":"open","region":"us","participants":["qa-ec6af2734661","qa-c4501f96a91b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:16.167633017Z"}
```

## 11. POST /v1/conversations/{id}/messages

```text
#11 POST http://localhost:7070/v1/conversations/cnv_a704acc3-f773-4c8d-8d52-f319262cecdc/messages
correlation: qa-53f5c53b-555a-4d7e-a85d-9a5f1fbad922

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-53f5c53b-555a-4d7e-a85d-9a5f1fbad922
Content-Type: application/json

--- request body ---
{"body":"Sure, now works"}

--- response: 201 in 53 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-53f5c53b-555a-4d7e-a85d-9a5f1fbad922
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

{"id":"msg_b04b1f4e-0e53-4a25-9c21-6fa50e660165","conversationId":"cnv_a704acc3-f773-4c8d-8d52-f319262cecdc","sender":"qa-c4501f96a91b","body":"Sure, now works","createdAt":"2026-12-11T18:22:16.812688536Z"}
```

## 12. POST /v1/conversations/{id}/messages

```text
#12 POST http://localhost:7070/v1/conversations/cnv_a704acc3-f773-4c8d-8d52-f319262cecdc/messages
correlation: qa-0c2a7442-47e2-4915-a481-557b2019506c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c2a7442-47e2-4915-a481-557b2019506c
Content-Type: application/json

--- request body ---
{"body":"Calling you"}

--- response: 201 in 18 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c2a7442-47e2-4915-a481-557b2019506c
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

{"id":"msg_632863d8-31a8-4fb5-9bef-a6cfe305bf2b","conversationId":"cnv_a704acc3-f773-4c8d-8d52-f319262cecdc","sender":"qa-c4501f96a91b","body":"Calling you","createdAt":"2026-12-11T18:22:16.871787664Z"}
```

## 13. GET /v1/conversations/{id}

```text
#13 GET http://localhost:7070/v1/conversations/cnv_a704acc3-f773-4c8d-8d52-f319262cecdc
correlation: qa-1b332e70-ed64-495b-a9c3-2a75abedefe3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b332e70-ed64-495b-a9c3-2a75abedefe3
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b332e70-ed64-495b-a9c3-2a75abedefe3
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

{"id":"cnv_a704acc3-f773-4c8d-8d52-f319262cecdc","subject":"Project kickoff","status":"open","region":"us","participants":["qa-ec6af2734661","qa-c4501f96a91b"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-11T18:22:16.167633017Z"}
```

## 14. GET /v1/conversations/{id}/messages

```text
#14 GET http://localhost:7070/v1/conversations/cnv_a704acc3-f773-4c8d-8d52-f319262cecdc/messages
correlation: qa-e087b8fe-2a56-47af-9634-45b18dde8782

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e087b8fe-2a56-47af-9634-45b18dde8782
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-e087b8fe-2a56-47af-9634-45b18dde8782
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

{"items":[{"id":"msg_936b3efd-560b-4153-8447-39b74d1f5644","conversationId":"cnv_a704acc3-f773-4c8d-8d52-f319262cecdc","sender":"qa-ec6af2734661","body":"Hi Ben, got a minute?","createdAt":"2026-12-11T18:22:16.167643070Z"},{"id":"msg_b04b1f4e-0e53-4a25-9c21-6fa50e660165","conversationId":"cnv_a704acc3-f773-4c8d-8d52-f319262cecdc","sender":"qa-c4501f96a91b","body":"Sure, now works","createdAt":"2026-12-11T18:22:16.812688536Z"},{"id":"msg_632863d8-31a8-4fb5-9bef-a6cfe305bf2b","conversationId":"cnv_a704acc3-f773-4c8d-8d52-f319262cecdc","sender":"qa-c4501f96a91b","body":"Calling you","createdAt":"2026-12-11T18:22:16.871787664Z"}],"total":3}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-f52975bb-0ca6-46e7-9329-d7b117b94382

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f52975bb-0ca6-46e7-9329-d7b117b94382
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-f52975bb-0ca6-46e7-9329-d7b117b94382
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

{"balance":4,"currency":"credits","accountId":"acc_b1634c87-3aac-4d42-914e-2295b60be284"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-609063e6-f9f7-4f56-aebf-fbcc9b56d0d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-609063e6-f9f7-4f56-aebf-fbcc9b56d0d2
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-609063e6-f9f7-4f56-aebf-fbcc9b56d0d2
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

{"balance":3,"currency":"credits","accountId":"acc_20b50ab1-cc09-474a-a1a5-1d4a13821006"}
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-4ccc7b58-a992-4ba1-a024-544424d63d7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ccc7b58-a992-4ba1-a024-544424d63d7f
Content-Type: application/json

--- request body ---
{"handle":"qa-bbe857c28ec1","password":"****"}

--- response: 200 in 25 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ccc7b58-a992-4ba1-a024-544424d63d7f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cd076106-e003-4afe-b0c3-a39273c567c5"}
```

## 18. GET /v1/conversations/{id}

```text
#18 GET http://localhost:7070/v1/conversations/cnv_a704acc3-f773-4c8d-8d52-f319262cecdc
correlation: qa-310c6504-382a-4e6d-bb65-d5f1d480b9e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-310c6504-382a-4e6d-bb65-d5f1d480b9e1
Content-Type: application/json

--- response: 403 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-310c6504-382a-4e6d-bb65-d5f1d480b9e1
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_a704acc3-f773-4c8d-8d52-f319262cecdc","correlationId":"qa-310c6504-382a-4e6d-bb65-d5f1d480b9e1"}
```

## 19. GET /v1/conversations/{id}/messages

```text
#19 GET http://localhost:7070/v1/conversations/cnv_a704acc3-f773-4c8d-8d52-f319262cecdc/messages
correlation: qa-9ab12d57-463e-4b68-bcfc-81ba0aedaa9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ab12d57-463e-4b68-bcfc-81ba0aedaa9c
Content-Type: application/json

--- response: 403 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9ab12d57-463e-4b68-bcfc-81ba0aedaa9c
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_a704acc3-f773-4c8d-8d52-f319262cecdc/messages","correlationId":"qa-9ab12d57-463e-4b68-bcfc-81ba0aedaa9c"}
```

## 20. POST /v1/conversations/{id}/messages

```text
#20 POST http://localhost:7070/v1/conversations/cnv_a704acc3-f773-4c8d-8d52-f319262cecdc/messages
correlation: qa-02bc61d5-51e5-4e96-85b8-fcdba8f7adde

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02bc61d5-51e5-4e96-85b8-fcdba8f7adde
Content-Type: application/json

--- request body ---
{"body":"Hello?"}

--- response: 403 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-02bc61d5-51e5-4e96-85b8-fcdba8f7adde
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_a704acc3-f773-4c8d-8d52-f319262cecdc/messages","correlationId":"qa-02bc61d5-51e5-4e96-85b8-fcdba8f7adde"}
```

## 21. GET /v1/conversations

```text
#21 GET http://localhost:7070/v1/conversations
correlation: qa-134db437-db63-4aca-b4f7-e9d8f07aadfa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-134db437-db63-4aca-b4f7-e9d8f07aadfa
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-134db437-db63-4aca-b4f7-e9d8f07aadfa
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
correlation: qa-f46967dc-adee-4e07-8d02-180e096c8146

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f46967dc-adee-4e07-8d02-180e096c8146
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-f46967dc-adee-4e07-8d02-180e096c8146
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

{"balance":5,"currency":"credits","accountId":"acc_cd076106-e003-4afe-b0c3-a39273c567c5"}
```

## 23. POST /v1/conversations/{id}/close

```text
#23 POST http://localhost:7070/v1/conversations/cnv_a704acc3-f773-4c8d-8d52-f319262cecdc/close
correlation: qa-19dc7267-4ed0-48de-97dd-7051ec7c21e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19dc7267-4ed0-48de-97dd-7051ec7c21e6
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-19dc7267-4ed0-48de-97dd-7051ec7c21e6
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

{"id":"cnv_a704acc3-f773-4c8d-8d52-f319262cecdc","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-ec6af2734661","qa-c4501f96a91b"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-11T18:22:16.167633017Z","closedAt":"2026-12-11T18:22:17.449233488Z"}
```

## 24. POST /v1/conversations/{id}/close

```text
#24 POST http://localhost:7070/v1/conversations/cnv_a704acc3-f773-4c8d-8d52-f319262cecdc/close
correlation: qa-7ef11bf4-39e1-40a1-a4eb-423e536749aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ef11bf4-39e1-40a1-a4eb-423e536749aa
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ef11bf4-39e1-40a1-a4eb-423e536749aa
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

{"id":"cnv_a704acc3-f773-4c8d-8d52-f319262cecdc","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-ec6af2734661","qa-c4501f96a91b"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-11T18:22:16.167633017Z","closedAt":"2026-12-11T18:22:17.449233488Z"}
```

## 25. GET /v1/conversations/{id}/messages

```text
#25 GET http://localhost:7070/v1/conversations/cnv_a704acc3-f773-4c8d-8d52-f319262cecdc/messages
correlation: qa-b1521a5f-cb43-422f-a51f-1cd814130359

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1521a5f-cb43-422f-a51f-1cd814130359
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-b1521a5f-cb43-422f-a51f-1cd814130359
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

{"items":[{"id":"msg_936b3efd-560b-4153-8447-39b74d1f5644","conversationId":"cnv_a704acc3-f773-4c8d-8d52-f319262cecdc","sender":"qa-ec6af2734661","body":"Hi Ben, got a minute?","createdAt":"2026-12-11T18:22:16.167643070Z"},{"id":"msg_b04b1f4e-0e53-4a25-9c21-6fa50e660165","conversationId":"cnv_a704acc3-f773-4c8d-8d52-f319262cecdc","sender":"qa-c4501f96a91b","body":"Sure, now works","createdAt":"2026-12-11T18:22:16.812688536Z"},{"id":"msg_632863d8-31a8-4fb5-9bef-a6cfe305bf2b","conversationId":"cnv_a704acc3-f773-4c8d-8d52-f319262cecdc","sender":"qa-c4501f96a91b","body":"Calling you","createdAt":"2026-12-11T18:22:16.871787664Z"}],"total":3}
```

## 26. POST /v1/conversations/{id}/messages

```text
#26 POST http://localhost:7070/v1/conversations/cnv_a704acc3-f773-4c8d-8d52-f319262cecdc/messages
correlation: qa-89158be6-64e5-4835-8f5e-d01d6b4ed9af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89158be6-64e5-4835-8f5e-d01d6b4ed9af
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-89158be6-64e5-4835-8f5e-d01d6b4ed9af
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_a704acc3-f773-4c8d-8d52-f319262cecdc/messages","correlationId":"qa-89158be6-64e5-4835-8f5e-d01d6b4ed9af"}
```

## 27. GET /v1/credits/balance

```text
#27 GET http://localhost:7070/v1/credits/balance
correlation: qa-f220a0bf-12ec-4f56-a74d-bbb69c091c62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f220a0bf-12ec-4f56-a74d-bbb69c091c62
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-f220a0bf-12ec-4f56-a74d-bbb69c091c62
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

{"balance":3,"currency":"credits","accountId":"acc_20b50ab1-cc09-474a-a1a5-1d4a13821006"}
```

## 28. DELETE /v1/accounts/me

```text
#28 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9ff7a03a-d7c8-4794-84f5-851e05585820

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ff7a03a-d7c8-4794-84f5-851e05585820
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9ff7a03a-d7c8-4794-84f5-851e05585820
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
correlation: qa-dcab2855-447d-4fbb-a368-563607bf77c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcab2855-447d-4fbb-a368-563607bf77c8
Content-Type: application/json

--- request body ---
{"handle":"qa-bbe857c28ec1","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dcab2855-447d-4fbb-a368-563607bf77c8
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dcab2855-447d-4fbb-a368-563607bf77c8"}
```

## 30. DELETE /v1/accounts/me

```text
#30 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-04fbba7d-eaa4-4026-8d0f-9e931dd26ab8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04fbba7d-eaa4-4026-8d0f-9e931dd26ab8
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-04fbba7d-eaa4-4026-8d0f-9e931dd26ab8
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
correlation: qa-c474afdc-3d6a-4fb2-93d5-8011a9c14733

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c474afdc-3d6a-4fb2-93d5-8011a9c14733
Content-Type: application/json

--- request body ---
{"handle":"qa-c4501f96a91b","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c474afdc-3d6a-4fb2-93d5-8011a9c14733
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c474afdc-3d6a-4fb2-93d5-8011a9c14733"}
```

## 32. DELETE /v1/accounts/me

```text
#32 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-07819809-7959-4d51-8113-68deab60cc1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07819809-7959-4d51-8113-68deab60cc1e
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-07819809-7959-4d51-8113-68deab60cc1e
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
correlation: qa-016eb315-8a5b-480a-ae5e-1cb36376f1bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-016eb315-8a5b-480a-ae5e-1cb36376f1bd
Content-Type: application/json

--- request body ---
{"handle":"qa-ec6af2734661","password":"****"}

--- response: 401 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-016eb315-8a5b-480a-ae5e-1cb36376f1bd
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-016eb315-8a5b-480a-ae5e-1cb36376f1bd"}
```
