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
| 1 | `POST /v1/accounts` | 201 | 420 | `qa-dbd1c82b-6038-409c-9f45-5ffd568a96eb` |
| 2 | `POST /v1/accounts` | 201 | 21 | `qa-a278b595-3a07-4c3f-a02c-91056ac2bdc2` |
| 3 | `POST /v1/accounts` | 201 | 21 | `qa-17f0fbba-b3d1-450a-a80d-fb27e09f1b41` |
| 4 | `POST /v1/auth/token` | 200 | 30 | `qa-d9175cc4-d38a-4c9f-ae83-0e40fb7e1d54` |
| 5 | `POST /v1/conversations` | 201 | 16 | `qa-d96ee52b-246c-4b19-8d78-2431f8cf417f` |
| 6 | `POST /v1/auth/token` | 200 | 26 | `qa-35772f2a-1a36-4e33-b858-316152d8830f` |
| 7 | `GET /v1/conversations` | 200 | 20 | `qa-63ae7ab9-d358-44cf-bb9d-9d274eb8874a` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 38 | `qa-96d45e83-16d8-4fcb-bb80-59548c83d953` |
| 9 | `POST /v1/conversations/{id}/read` | 200 | 17 | `qa-e0b80925-4250-49e1-9ba3-ffc14aeb742e` |
| 10 | `GET /v1/conversations/{id}` | 200 | 8 | `qa-e1cb354b-c9bb-4234-b348-996932a1141d` |
| 11 | `POST /v1/conversations/{id}/messages` | 201 | 10 | `qa-85f0c7fd-396b-4d04-ac44-3afbe3b60041` |
| 12 | `POST /v1/conversations/{id}/messages` | 201 | 17 | `qa-17328b20-6e61-41d5-8d86-1357a9444ce4` |
| 13 | `GET /v1/conversations/{id}` | 200 | 15 | `qa-eaf70dd9-b34d-4aae-9941-c8d88f3d1879` |
| 14 | `GET /v1/conversations/{id}/messages` | 200 | 8 | `qa-a086e372-0bbf-4549-af6a-2b4e9d29b7e2` |
| 15 | `GET /v1/credits/balance` | 200 | 8 | `qa-699f6e83-c7cd-46b0-ad86-22bf621f38e8` |
| 16 | `GET /v1/credits/balance` | 200 | 18 | `qa-ba0f6bce-8d1f-4053-b5af-97d9b06d1dbd` |
| 17 | `POST /v1/auth/token` | 200 | 20 | `qa-f7ed6ab3-3c69-48a7-b1b5-83cabca7aacb` |
| 18 | `GET /v1/conversations/{id}` | 403 | 8 | `qa-bb75e95b-24fe-413d-97cc-2097afb3a6a4` |
| 19 | `GET /v1/conversations/{id}/messages` | 403 | 7 | `qa-a33bbb7c-41f2-4745-ad24-d576f88bc6a8` |
| 20 | `POST /v1/conversations/{id}/messages` | 403 | 6 | `qa-a9abffde-b71a-4ce6-aa02-02afd5e74ec3` |
| 21 | `GET /v1/conversations` | 200 | 18 | `qa-adff0273-44fc-4d26-a0f7-efc2562fda11` |
| 22 | `GET /v1/credits/balance` | 200 | 4 | `qa-cd903676-ae26-49b4-b427-9e89a9a49d67` |
| 23 | `POST /v1/conversations/{id}/close` | 200 | 6 | `qa-ff110c8b-b04e-4169-bf9b-75a95079ed44` |
| 24 | `POST /v1/conversations/{id}/close` | 200 | 6 | `qa-fb384e43-a8b9-4482-8117-3365457cff4a` |
| 25 | `GET /v1/conversations/{id}/messages` | 200 | 6 | `qa-c86c0e3b-e6ea-4832-acc4-eca82624725a` |
| 26 | `POST /v1/conversations/{id}/messages` | 409 | 5 | `qa-79864fd7-3a02-4eac-afcb-fb6295e0d814` |
| 27 | `GET /v1/credits/balance` | 200 | 7 | `qa-174e210f-df2c-4e71-beed-9233f129bee9` |
| 28 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-6902a649-fba5-46e5-b43e-b3eca5210ca6` |
| 29 | `POST /v1/auth/token` | 401 | 4 | `qa-fcd02acd-7b2b-4859-a4b7-cf99372946f9` |
| 30 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-15565dca-4aa3-43c1-b43b-e42e0a91c276` |
| 31 | `POST /v1/auth/token` | 401 | 5 | `qa-801ddc63-7617-40b1-858a-916dd9afb4b1` |
| 32 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-9de839c0-f658-4223-86ba-26f5cdfe2272` |
| 33 | `POST /v1/auth/token` | 401 | 5 | `qa-a62d9985-28bc-43f2-86bf-46e3bf0f6614` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-dbd1c82b-6038-409c-9f45-5ffd568a96eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dbd1c82b-6038-409c-9f45-5ffd568a96eb
Content-Type: application/json

--- request body ---
{"handle":"qa-1fc46473134d","displayName":"QA 1fc46473134d","password":"****","region":"eu"}

--- response: 201 in 420 ms ---
Date: Mon, 14 Dec 2026 17:40:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-dbd1c82b-6038-409c-9f45-5ffd568a96eb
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
Location: /v1/accounts/qa-1fc46473134d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1ef73642-a766-4741-9e07-935b8958947a","handle":"qa-1fc46473134d","displayName":"QA 1fc46473134d","region":"eu","role":"user","createdAt":"2026-12-14T17:40:26.947226441Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a278b595-3a07-4c3f-a02c-91056ac2bdc2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a278b595-3a07-4c3f-a02c-91056ac2bdc2
Content-Type: application/json

--- request body ---
{"handle":"qa-477318957e3b","displayName":"QA 477318957e3b","password":"****","region":"us"}

--- response: 201 in 21 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-a278b595-3a07-4c3f-a02c-91056ac2bdc2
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
Location: /v1/accounts/qa-477318957e3b
X-Served-Region: us
Content-Length: 181

{"id":"acc_82f86c16-8128-4e70-be00-25255dac1d01","handle":"qa-477318957e3b","displayName":"QA 477318957e3b","region":"us","role":"user","createdAt":"2026-12-14T17:40:27.342966143Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-17f0fbba-b3d1-450a-a80d-fb27e09f1b41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17f0fbba-b3d1-450a-a80d-fb27e09f1b41
Content-Type: application/json

--- request body ---
{"handle":"qa-5fb18ee838ed","displayName":"QA 5fb18ee838ed","password":"****","region":"in"}

--- response: 201 in 21 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-17f0fbba-b3d1-450a-a80d-fb27e09f1b41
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
Location: /v1/accounts/qa-5fb18ee838ed
X-Served-Region: in
Content-Length: 181

{"id":"acc_19905f67-6b93-482c-a26e-e73239ec7848","handle":"qa-5fb18ee838ed","displayName":"QA 5fb18ee838ed","region":"in","role":"user","createdAt":"2026-12-14T17:40:27.381820648Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-d9175cc4-d38a-4c9f-ae83-0e40fb7e1d54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d9175cc4-d38a-4c9f-ae83-0e40fb7e1d54
Content-Type: application/json

--- request body ---
{"handle":"qa-1fc46473134d","password":"****"}

--- response: 200 in 30 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-d9175cc4-d38a-4c9f-ae83-0e40fb7e1d54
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1ef73642-a766-4741-9e07-935b8958947a"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-d96ee52b-246c-4b19-8d78-2431f8cf417f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d96ee52b-246c-4b19-8d78-2431f8cf417f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-477318957e3b","subject":"Project kickoff","message":"Hi Ben, got a minute?"}

--- response: 201 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-d96ee52b-246c-4b19-8d78-2431f8cf417f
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
Location: /v1/conversations/cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef
X-Data-Region: us
Content-Length: 238

{"id":"cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef","subject":"Project kickoff","status":"open","region":"us","participants":["qa-1fc46473134d","qa-477318957e3b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:27.480474215Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-35772f2a-1a36-4e33-b858-316152d8830f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35772f2a-1a36-4e33-b858-316152d8830f
Content-Type: application/json

--- request body ---
{"handle":"qa-477318957e3b","password":"****"}

--- response: 200 in 26 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-35772f2a-1a36-4e33-b858-316152d8830f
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_82f86c16-8128-4e70-be00-25255dac1d01"}
```

## 7. GET /v1/conversations

```text
#7 GET http://localhost:7070/v1/conversations
correlation: qa-63ae7ab9-d358-44cf-bb9d-9d274eb8874a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63ae7ab9-d358-44cf-bb9d-9d274eb8874a
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-63ae7ab9-d358-44cf-bb9d-9d274eb8874a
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

{"items":[{"id":"cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef","subject":"Project kickoff","status":"open","region":"us","participants":["qa-1fc46473134d","qa-477318957e3b"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-14T17:40:27.480474215Z"}],"total":1}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef/messages
correlation: qa-96d45e83-16d8-4fcb-bb80-59548c83d953

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96d45e83-16d8-4fcb-bb80-59548c83d953
Content-Type: application/json

--- response: 200 in 38 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-96d45e83-16d8-4fcb-bb80-59548c83d953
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

{"items":[{"id":"msg_509b16ab-c952-48bc-a053-da1526b9d89c","conversationId":"cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef","sender":"qa-1fc46473134d","body":"Hi Ben, got a minute?","createdAt":"2026-12-14T17:40:27.480483990Z"}],"total":1}
```

## 9. POST /v1/conversations/{id}/read

```text
#9 POST http://localhost:7070/v1/conversations/cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef/read
correlation: qa-e0b80925-4250-49e1-9ba3-ffc14aeb742e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0b80925-4250-49e1-9ba3-ffc14aeb742e
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0b80925-4250-49e1-9ba3-ffc14aeb742e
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

{"conversationId":"cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef","unreadCount":0}
```

## 10. GET /v1/conversations/{id}

```text
#10 GET http://localhost:7070/v1/conversations/cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef
correlation: qa-e1cb354b-c9bb-4234-b348-996932a1141d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1cb354b-c9bb-4234-b348-996932a1141d
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-e1cb354b-c9bb-4234-b348-996932a1141d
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

{"id":"cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef","subject":"Project kickoff","status":"open","region":"us","participants":["qa-1fc46473134d","qa-477318957e3b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:27.480474215Z"}
```

## 11. POST /v1/conversations/{id}/messages

```text
#11 POST http://localhost:7070/v1/conversations/cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef/messages
correlation: qa-85f0c7fd-396b-4d04-ac44-3afbe3b60041

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85f0c7fd-396b-4d04-ac44-3afbe3b60041
Content-Type: application/json

--- request body ---
{"body":"Sure, now works"}

--- response: 201 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-85f0c7fd-396b-4d04-ac44-3afbe3b60041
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

{"id":"msg_0e52cbdb-ff4b-45a1-85ce-e4ea389079e7","conversationId":"cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef","sender":"qa-477318957e3b","body":"Sure, now works","createdAt":"2026-12-14T17:40:28.008065383Z"}
```

## 12. POST /v1/conversations/{id}/messages

```text
#12 POST http://localhost:7070/v1/conversations/cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef/messages
correlation: qa-17328b20-6e61-41d5-8d86-1357a9444ce4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17328b20-6e61-41d5-8d86-1357a9444ce4
Content-Type: application/json

--- request body ---
{"body":"Calling you"}

--- response: 201 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-17328b20-6e61-41d5-8d86-1357a9444ce4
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

{"id":"msg_42201f7f-f590-4091-9285-e58c13d073b3","conversationId":"cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef","sender":"qa-477318957e3b","body":"Calling you","createdAt":"2026-12-14T17:40:28.040152722Z"}
```

## 13. GET /v1/conversations/{id}

```text
#13 GET http://localhost:7070/v1/conversations/cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef
correlation: qa-eaf70dd9-b34d-4aae-9941-c8d88f3d1879

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eaf70dd9-b34d-4aae-9941-c8d88f3d1879
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-eaf70dd9-b34d-4aae-9941-c8d88f3d1879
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

{"id":"cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef","subject":"Project kickoff","status":"open","region":"us","participants":["qa-1fc46473134d","qa-477318957e3b"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-14T17:40:27.480474215Z"}
```

## 14. GET /v1/conversations/{id}/messages

```text
#14 GET http://localhost:7070/v1/conversations/cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef/messages
correlation: qa-a086e372-0bbf-4549-af6a-2b4e9d29b7e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a086e372-0bbf-4549-af6a-2b4e9d29b7e2
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-a086e372-0bbf-4549-af6a-2b4e9d29b7e2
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

{"items":[{"id":"msg_509b16ab-c952-48bc-a053-da1526b9d89c","conversationId":"cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef","sender":"qa-1fc46473134d","body":"Hi Ben, got a minute?","createdAt":"2026-12-14T17:40:27.480483990Z"},{"id":"msg_0e52cbdb-ff4b-45a1-85ce-e4ea389079e7","conversationId":"cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef","sender":"qa-477318957e3b","body":"Sure, now works","createdAt":"2026-12-14T17:40:28.008065383Z"},{"id":"msg_42201f7f-f590-4091-9285-e58c13d073b3","conversationId":"cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef","sender":"qa-477318957e3b","body":"Calling you","createdAt":"2026-12-14T17:40:28.040152722Z"}],"total":3}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-699f6e83-c7cd-46b0-ad86-22bf621f38e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-699f6e83-c7cd-46b0-ad86-22bf621f38e8
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-699f6e83-c7cd-46b0-ad86-22bf621f38e8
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

{"balance":4,"currency":"credits","accountId":"acc_1ef73642-a766-4741-9e07-935b8958947a"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-ba0f6bce-8d1f-4053-b5af-97d9b06d1dbd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba0f6bce-8d1f-4053-b5af-97d9b06d1dbd
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba0f6bce-8d1f-4053-b5af-97d9b06d1dbd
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

{"balance":3,"currency":"credits","accountId":"acc_82f86c16-8128-4e70-be00-25255dac1d01"}
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-f7ed6ab3-3c69-48a7-b1b5-83cabca7aacb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7ed6ab3-3c69-48a7-b1b5-83cabca7aacb
Content-Type: application/json

--- request body ---
{"handle":"qa-5fb18ee838ed","password":"****"}

--- response: 200 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-f7ed6ab3-3c69-48a7-b1b5-83cabca7aacb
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_19905f67-6b93-482c-a26e-e73239ec7848"}
```

## 18. GET /v1/conversations/{id}

```text
#18 GET http://localhost:7070/v1/conversations/cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef
correlation: qa-bb75e95b-24fe-413d-97cc-2097afb3a6a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb75e95b-24fe-413d-97cc-2097afb3a6a4
Content-Type: application/json

--- response: 403 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bb75e95b-24fe-413d-97cc-2097afb3a6a4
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef","correlationId":"qa-bb75e95b-24fe-413d-97cc-2097afb3a6a4"}
```

## 19. GET /v1/conversations/{id}/messages

```text
#19 GET http://localhost:7070/v1/conversations/cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef/messages
correlation: qa-a33bbb7c-41f2-4745-ad24-d576f88bc6a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a33bbb7c-41f2-4745-ad24-d576f88bc6a8
Content-Type: application/json

--- response: 403 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a33bbb7c-41f2-4745-ad24-d576f88bc6a8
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef/messages","correlationId":"qa-a33bbb7c-41f2-4745-ad24-d576f88bc6a8"}
```

## 20. POST /v1/conversations/{id}/messages

```text
#20 POST http://localhost:7070/v1/conversations/cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef/messages
correlation: qa-a9abffde-b71a-4ce6-aa02-02afd5e74ec3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9abffde-b71a-4ce6-aa02-02afd5e74ec3
Content-Type: application/json

--- request body ---
{"body":"Hello?"}

--- response: 403 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a9abffde-b71a-4ce6-aa02-02afd5e74ec3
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef/messages","correlationId":"qa-a9abffde-b71a-4ce6-aa02-02afd5e74ec3"}
```

## 21. GET /v1/conversations

```text
#21 GET http://localhost:7070/v1/conversations
correlation: qa-adff0273-44fc-4d26-a0f7-efc2562fda11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-adff0273-44fc-4d26-a0f7-efc2562fda11
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-adff0273-44fc-4d26-a0f7-efc2562fda11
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
correlation: qa-cd903676-ae26-49b4-b427-9e89a9a49d67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd903676-ae26-49b4-b427-9e89a9a49d67
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd903676-ae26-49b4-b427-9e89a9a49d67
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

{"balance":5,"currency":"credits","accountId":"acc_19905f67-6b93-482c-a26e-e73239ec7848"}
```

## 23. POST /v1/conversations/{id}/close

```text
#23 POST http://localhost:7070/v1/conversations/cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef/close
correlation: qa-ff110c8b-b04e-4169-bf9b-75a95079ed44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff110c8b-b04e-4169-bf9b-75a95079ed44
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff110c8b-b04e-4169-bf9b-75a95079ed44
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

{"id":"cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-1fc46473134d","qa-477318957e3b"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-14T17:40:27.480474215Z","closedAt":"2026-12-14T17:40:28.555561531Z"}
```

## 24. POST /v1/conversations/{id}/close

```text
#24 POST http://localhost:7070/v1/conversations/cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef/close
correlation: qa-fb384e43-a8b9-4482-8117-3365457cff4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb384e43-a8b9-4482-8117-3365457cff4a
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb384e43-a8b9-4482-8117-3365457cff4a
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

{"id":"cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-1fc46473134d","qa-477318957e3b"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-14T17:40:27.480474215Z","closedAt":"2026-12-14T17:40:28.555561531Z"}
```

## 25. GET /v1/conversations/{id}/messages

```text
#25 GET http://localhost:7070/v1/conversations/cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef/messages
correlation: qa-c86c0e3b-e6ea-4832-acc4-eca82624725a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c86c0e3b-e6ea-4832-acc4-eca82624725a
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-c86c0e3b-e6ea-4832-acc4-eca82624725a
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

{"items":[{"id":"msg_509b16ab-c952-48bc-a053-da1526b9d89c","conversationId":"cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef","sender":"qa-1fc46473134d","body":"Hi Ben, got a minute?","createdAt":"2026-12-14T17:40:27.480483990Z"},{"id":"msg_0e52cbdb-ff4b-45a1-85ce-e4ea389079e7","conversationId":"cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef","sender":"qa-477318957e3b","body":"Sure, now works","createdAt":"2026-12-14T17:40:28.008065383Z"},{"id":"msg_42201f7f-f590-4091-9285-e58c13d073b3","conversationId":"cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef","sender":"qa-477318957e3b","body":"Calling you","createdAt":"2026-12-14T17:40:28.040152722Z"}],"total":3}
```

## 26. POST /v1/conversations/{id}/messages

```text
#26 POST http://localhost:7070/v1/conversations/cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef/messages
correlation: qa-79864fd7-3a02-4eac-afcb-fb6295e0d814

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79864fd7-3a02-4eac-afcb-fb6295e0d814
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-79864fd7-3a02-4eac-afcb-fb6295e0d814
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_bcb22eb8-2895-4cac-a53d-81c36b16f1ef/messages","correlationId":"qa-79864fd7-3a02-4eac-afcb-fb6295e0d814"}
```

## 27. GET /v1/credits/balance

```text
#27 GET http://localhost:7070/v1/credits/balance
correlation: qa-174e210f-df2c-4e71-beed-9233f129bee9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-174e210f-df2c-4e71-beed-9233f129bee9
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-174e210f-df2c-4e71-beed-9233f129bee9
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

{"balance":3,"currency":"credits","accountId":"acc_82f86c16-8128-4e70-be00-25255dac1d01"}
```

## 28. DELETE /v1/accounts/me

```text
#28 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6902a649-fba5-46e5-b43e-b3eca5210ca6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6902a649-fba5-46e5-b43e-b3eca5210ca6
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6902a649-fba5-46e5-b43e-b3eca5210ca6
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
correlation: qa-fcd02acd-7b2b-4859-a4b7-cf99372946f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcd02acd-7b2b-4859-a4b7-cf99372946f9
Content-Type: application/json

--- request body ---
{"handle":"qa-5fb18ee838ed","password":"****"}

--- response: 401 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fcd02acd-7b2b-4859-a4b7-cf99372946f9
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fcd02acd-7b2b-4859-a4b7-cf99372946f9"}
```

## 30. DELETE /v1/accounts/me

```text
#30 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-15565dca-4aa3-43c1-b43b-e42e0a91c276

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15565dca-4aa3-43c1-b43b-e42e0a91c276
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-15565dca-4aa3-43c1-b43b-e42e0a91c276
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
correlation: qa-801ddc63-7617-40b1-858a-916dd9afb4b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-801ddc63-7617-40b1-858a-916dd9afb4b1
Content-Type: application/json

--- request body ---
{"handle":"qa-477318957e3b","password":"****"}

--- response: 401 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-801ddc63-7617-40b1-858a-916dd9afb4b1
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-801ddc63-7617-40b1-858a-916dd9afb4b1"}
```

## 32. DELETE /v1/accounts/me

```text
#32 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9de839c0-f658-4223-86ba-26f5cdfe2272

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9de839c0-f658-4223-86ba-26f5cdfe2272
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9de839c0-f658-4223-86ba-26f5cdfe2272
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
correlation: qa-a62d9985-28bc-43f2-86bf-46e3bf0f6614

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a62d9985-28bc-43f2-86bf-46e3bf0f6614
Content-Type: application/json

--- request body ---
{"handle":"qa-1fc46473134d","password":"****"}

--- response: 401 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a62d9985-28bc-43f2-86bf-46e3bf0f6614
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a62d9985-28bc-43f2-86bf-46e3bf0f6614"}
```
