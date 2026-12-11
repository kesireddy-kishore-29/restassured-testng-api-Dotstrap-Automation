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
| 1 | `POST /v1/accounts` | 201 | 14 | `qa-8fb4bb4e-18e8-405b-9887-6a68a21dcfac` |
| 2 | `POST /v1/accounts` | 201 | 16 | `qa-c9b2f24e-7ade-4729-9d30-7f2f7ad6aaf6` |
| 3 | `POST /v1/accounts` | 201 | 11 | `qa-3f040ee9-cd16-4840-b49c-22085011abd6` |
| 4 | `POST /v1/auth/token` | 200 | 8 | `qa-3c8b537c-5ea4-443f-8d06-9dc839d093d9` |
| 5 | `POST /v1/conversations` | 201 | 5 | `qa-3cee49ce-37b5-414c-8015-68fcc2c33399` |
| 6 | `POST /v1/auth/token` | 200 | 7 | `qa-b20b226e-8a47-40cd-9f66-384cd6bf7059` |
| 7 | `GET /v1/conversations` | 200 | 12 | `qa-004b5ece-469c-4cee-8d50-734dd191a415` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 8 | `qa-514e4af6-b047-4f7c-a98b-2acc76c9f280` |
| 9 | `POST /v1/conversations/{id}/read` | 200 | 7 | `qa-94c4d4a9-542d-40f7-97f1-e6c647eb8696` |
| 10 | `GET /v1/conversations/{id}` | 200 | 8 | `qa-0baa237f-1b24-4e58-a75e-496bdf86a5ae` |
| 11 | `POST /v1/conversations/{id}/messages` | 201 | 6 | `qa-e273fcde-ab16-485d-a8ff-b18f53f4f38a` |
| 12 | `POST /v1/conversations/{id}/messages` | 201 | 8 | `qa-af77e166-4d4c-42a2-b1f3-84b18fabe79a` |
| 13 | `GET /v1/conversations/{id}` | 200 | 13 | `qa-545acede-6a1e-468a-85a1-54eed74acc7c` |
| 14 | `GET /v1/conversations/{id}/messages` | 200 | 10 | `qa-74e28358-8dff-48e2-ae5e-563876889acb` |
| 15 | `GET /v1/credits/balance` | 200 | 4 | `qa-b0e51a7d-cab5-474c-a1a5-478a63be96cb` |
| 16 | `GET /v1/credits/balance` | 200 | 6 | `qa-a0ffdf2f-1dd7-498c-95b7-f49b1b6d9200` |
| 17 | `POST /v1/auth/token` | 200 | 11 | `qa-a4543bbc-7b75-4e30-a78b-df9269e6aa44` |
| 18 | `GET /v1/conversations/{id}` | 403 | 23 | `qa-5746cb3d-ff70-49a2-9fe9-dd5c785ef311` |
| 19 | `GET /v1/conversations/{id}/messages` | 403 | 10 | `qa-f853dbca-5ab4-4714-8b10-ee6f33044fd6` |
| 20 | `POST /v1/conversations/{id}/messages` | 403 | 7 | `qa-a4ed5047-beef-46f3-b7e9-56e62d26ff89` |
| 21 | `GET /v1/conversations` | 200 | 4 | `qa-3171f6f4-dd8e-4a30-815e-6c51b8340def` |
| 22 | `GET /v1/credits/balance` | 200 | 4 | `qa-29800c01-d4df-47e3-8185-6d8d929dfa71` |
| 23 | `POST /v1/conversations/{id}/close` | 200 | 6 | `qa-dd59e173-c264-457d-8a7b-1502950d32b2` |
| 24 | `POST /v1/conversations/{id}/close` | 200 | 4 | `qa-6aaf315c-3542-499e-ab03-43eeb37560a8` |
| 25 | `GET /v1/conversations/{id}/messages` | 200 | 4 | `qa-21d71b8f-ceb5-4960-9810-d3dcdaf9fd54` |
| 26 | `POST /v1/conversations/{id}/messages` | 409 | 3 | `qa-1685d7ea-02c8-4691-aa19-1cac3bd0ecc5` |
| 27 | `GET /v1/credits/balance` | 200 | 4 | `qa-0b6c92c3-3a8a-457f-84ee-aef4c34b4f40` |
| 28 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-27557152-1889-4052-8ffc-eb23f134cd65` |
| 29 | `POST /v1/auth/token` | 401 | 4 | `qa-a36b7601-6478-4ea1-adb5-3a829c773368` |
| 30 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-314949bb-115a-43d0-b8b8-9b8cae7fbc8d` |
| 31 | `POST /v1/auth/token` | 401 | 4 | `qa-61c7ef60-cec4-402a-b038-c13fa30622f8` |
| 32 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-19e8d4e7-feed-4517-8f84-0e967b9e3074` |
| 33 | `POST /v1/auth/token` | 401 | 4 | `qa-f82bb97e-df12-4d12-828b-06248c25ab95` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8fb4bb4e-18e8-405b-9887-6a68a21dcfac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8fb4bb4e-18e8-405b-9887-6a68a21dcfac
Content-Type: application/json

--- request body ---
{"handle":"qa-1623db843b76","displayName":"QA 1623db843b76","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-8fb4bb4e-18e8-405b-9887-6a68a21dcfac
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
Location: /v1/accounts/qa-1623db843b76
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d9275074-0de0-4dc1-a1da-c2b371ab1cb4","handle":"qa-1623db843b76","displayName":"QA 1623db843b76","region":"eu","role":"user","createdAt":"2026-12-09T15:03:25.172859439Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c9b2f24e-7ade-4729-9d30-7f2f7ad6aaf6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9b2f24e-7ade-4729-9d30-7f2f7ad6aaf6
Content-Type: application/json

--- request body ---
{"handle":"qa-c5e7aecacb25","displayName":"QA c5e7aecacb25","password":"****","region":"us"}

--- response: 201 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9b2f24e-7ade-4729-9d30-7f2f7ad6aaf6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 10
Location: /v1/accounts/qa-c5e7aecacb25
X-Served-Region: us
Content-Length: 181

{"id":"acc_889dc8ae-e51a-4238-bb88-8b1d86ebd60d","handle":"qa-c5e7aecacb25","displayName":"QA c5e7aecacb25","region":"us","role":"user","createdAt":"2026-12-09T15:03:25.197766735Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-3f040ee9-cd16-4840-b49c-22085011abd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f040ee9-cd16-4840-b49c-22085011abd6
Content-Type: application/json

--- request body ---
{"handle":"qa-57d28f2066ea","displayName":"QA 57d28f2066ea","password":"****","region":"in"}

--- response: 201 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f040ee9-cd16-4840-b49c-22085011abd6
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
Location: /v1/accounts/qa-57d28f2066ea
X-Served-Region: in
Content-Length: 181

{"id":"acc_56e03de5-85a8-416b-b90d-d94c88d8f44c","handle":"qa-57d28f2066ea","displayName":"QA 57d28f2066ea","region":"in","role":"user","createdAt":"2026-12-09T15:03:25.220152019Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-3c8b537c-5ea4-443f-8d06-9dc839d093d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c8b537c-5ea4-443f-8d06-9dc839d093d9
Content-Type: application/json

--- request body ---
{"handle":"qa-1623db843b76","password":"****"}

--- response: 200 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c8b537c-5ea4-443f-8d06-9dc839d093d9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d9275074-0de0-4dc1-a1da-c2b371ab1cb4"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-3cee49ce-37b5-414c-8015-68fcc2c33399

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3cee49ce-37b5-414c-8015-68fcc2c33399
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c5e7aecacb25","subject":"Project kickoff","message":"Hi Ben, got a minute?"}

--- response: 201 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-3cee49ce-37b5-414c-8015-68fcc2c33399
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
Location: /v1/conversations/cnv_510dec41-7f86-4f19-bb07-f1bb84973bff
X-Data-Region: us
Content-Length: 238

{"id":"cnv_510dec41-7f86-4f19-bb07-f1bb84973bff","subject":"Project kickoff","status":"open","region":"us","participants":["qa-1623db843b76","qa-c5e7aecacb25"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:25.258079234Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b20b226e-8a47-40cd-9f66-384cd6bf7059

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b20b226e-8a47-40cd-9f66-384cd6bf7059
Content-Type: application/json

--- request body ---
{"handle":"qa-c5e7aecacb25","password":"****"}

--- response: 200 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-b20b226e-8a47-40cd-9f66-384cd6bf7059
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_889dc8ae-e51a-4238-bb88-8b1d86ebd60d"}
```

## 7. GET /v1/conversations

```text
#7 GET http://localhost:7070/v1/conversations
correlation: qa-004b5ece-469c-4cee-8d50-734dd191a415

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-004b5ece-469c-4cee-8d50-734dd191a415
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-004b5ece-469c-4cee-8d50-734dd191a415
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

{"items":[{"id":"cnv_510dec41-7f86-4f19-bb07-f1bb84973bff","subject":"Project kickoff","status":"open","region":"us","participants":["qa-1623db843b76","qa-c5e7aecacb25"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-09T15:03:25.258079234Z"}],"total":1}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_510dec41-7f86-4f19-bb07-f1bb84973bff/messages
correlation: qa-514e4af6-b047-4f7c-a98b-2acc76c9f280

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-514e4af6-b047-4f7c-a98b-2acc76c9f280
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-514e4af6-b047-4f7c-a98b-2acc76c9f280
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

{"items":[{"id":"msg_793ae808-c6dd-4879-a141-7768e1440dfc","conversationId":"cnv_510dec41-7f86-4f19-bb07-f1bb84973bff","sender":"qa-1623db843b76","body":"Hi Ben, got a minute?","createdAt":"2026-12-09T15:03:25.258094884Z"}],"total":1}
```

## 9. POST /v1/conversations/{id}/read

```text
#9 POST http://localhost:7070/v1/conversations/cnv_510dec41-7f86-4f19-bb07-f1bb84973bff/read
correlation: qa-94c4d4a9-542d-40f7-97f1-e6c647eb8696

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94c4d4a9-542d-40f7-97f1-e6c647eb8696
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-94c4d4a9-542d-40f7-97f1-e6c647eb8696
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

{"conversationId":"cnv_510dec41-7f86-4f19-bb07-f1bb84973bff","unreadCount":0}
```

## 10. GET /v1/conversations/{id}

```text
#10 GET http://localhost:7070/v1/conversations/cnv_510dec41-7f86-4f19-bb07-f1bb84973bff
correlation: qa-0baa237f-1b24-4e58-a75e-496bdf86a5ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0baa237f-1b24-4e58-a75e-496bdf86a5ae
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-0baa237f-1b24-4e58-a75e-496bdf86a5ae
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

{"id":"cnv_510dec41-7f86-4f19-bb07-f1bb84973bff","subject":"Project kickoff","status":"open","region":"us","participants":["qa-1623db843b76","qa-c5e7aecacb25"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:25.258079234Z"}
```

## 11. POST /v1/conversations/{id}/messages

```text
#11 POST http://localhost:7070/v1/conversations/cnv_510dec41-7f86-4f19-bb07-f1bb84973bff/messages
correlation: qa-e273fcde-ab16-485d-a8ff-b18f53f4f38a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e273fcde-ab16-485d-a8ff-b18f53f4f38a
Content-Type: application/json

--- request body ---
{"body":"Sure, now works"}

--- response: 201 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-e273fcde-ab16-485d-a8ff-b18f53f4f38a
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

{"id":"msg_b6557e1b-833d-4632-a2c4-4dd8c1a283d2","conversationId":"cnv_510dec41-7f86-4f19-bb07-f1bb84973bff","sender":"qa-c5e7aecacb25","body":"Sure, now works","createdAt":"2026-12-09T15:03:25.367558216Z"}
```

## 12. POST /v1/conversations/{id}/messages

```text
#12 POST http://localhost:7070/v1/conversations/cnv_510dec41-7f86-4f19-bb07-f1bb84973bff/messages
correlation: qa-af77e166-4d4c-42a2-b1f3-84b18fabe79a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af77e166-4d4c-42a2-b1f3-84b18fabe79a
Content-Type: application/json

--- request body ---
{"body":"Calling you"}

--- response: 201 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-af77e166-4d4c-42a2-b1f3-84b18fabe79a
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

{"id":"msg_6aed42cd-e58f-427d-bde0-de71fc4c2933","conversationId":"cnv_510dec41-7f86-4f19-bb07-f1bb84973bff","sender":"qa-c5e7aecacb25","body":"Calling you","createdAt":"2026-12-09T15:03:25.385415476Z"}
```

## 13. GET /v1/conversations/{id}

```text
#13 GET http://localhost:7070/v1/conversations/cnv_510dec41-7f86-4f19-bb07-f1bb84973bff
correlation: qa-545acede-6a1e-468a-85a1-54eed74acc7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-545acede-6a1e-468a-85a1-54eed74acc7c
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-545acede-6a1e-468a-85a1-54eed74acc7c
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

{"id":"cnv_510dec41-7f86-4f19-bb07-f1bb84973bff","subject":"Project kickoff","status":"open","region":"us","participants":["qa-1623db843b76","qa-c5e7aecacb25"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-09T15:03:25.258079234Z"}
```

## 14. GET /v1/conversations/{id}/messages

```text
#14 GET http://localhost:7070/v1/conversations/cnv_510dec41-7f86-4f19-bb07-f1bb84973bff/messages
correlation: qa-74e28358-8dff-48e2-ae5e-563876889acb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74e28358-8dff-48e2-ae5e-563876889acb
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-74e28358-8dff-48e2-ae5e-563876889acb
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

{"items":[{"id":"msg_793ae808-c6dd-4879-a141-7768e1440dfc","conversationId":"cnv_510dec41-7f86-4f19-bb07-f1bb84973bff","sender":"qa-1623db843b76","body":"Hi Ben, got a minute?","createdAt":"2026-12-09T15:03:25.258094884Z"},{"id":"msg_b6557e1b-833d-4632-a2c4-4dd8c1a283d2","conversationId":"cnv_510dec41-7f86-4f19-bb07-f1bb84973bff","sender":"qa-c5e7aecacb25","body":"Sure, now works","createdAt":"2026-12-09T15:03:25.367558216Z"},{"id":"msg_6aed42cd-e58f-427d-bde0-de71fc4c2933","conversationId":"cnv_510dec41-7f86-4f19-bb07-f1bb84973bff","sender":"qa-c5e7aecacb25","body":"Calling you","createdAt":"2026-12-09T15:03:25.385415476Z"}],"total":3}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-b0e51a7d-cab5-474c-a1a5-478a63be96cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0e51a7d-cab5-474c-a1a5-478a63be96cb
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-b0e51a7d-cab5-474c-a1a5-478a63be96cb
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

{"balance":4,"currency":"credits","accountId":"acc_d9275074-0de0-4dc1-a1da-c2b371ab1cb4"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-a0ffdf2f-1dd7-498c-95b7-f49b1b6d9200

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0ffdf2f-1dd7-498c-95b7-f49b1b6d9200
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-a0ffdf2f-1dd7-498c-95b7-f49b1b6d9200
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

{"balance":3,"currency":"credits","accountId":"acc_889dc8ae-e51a-4238-bb88-8b1d86ebd60d"}
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-a4543bbc-7b75-4e30-a78b-df9269e6aa44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4543bbc-7b75-4e30-a78b-df9269e6aa44
Content-Type: application/json

--- request body ---
{"handle":"qa-57d28f2066ea","password":"****"}

--- response: 200 in 11 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4543bbc-7b75-4e30-a78b-df9269e6aa44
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_56e03de5-85a8-416b-b90d-d94c88d8f44c"}
```

## 18. GET /v1/conversations/{id}

```text
#18 GET http://localhost:7070/v1/conversations/cnv_510dec41-7f86-4f19-bb07-f1bb84973bff
correlation: qa-5746cb3d-ff70-49a2-9fe9-dd5c785ef311

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5746cb3d-ff70-49a2-9fe9-dd5c785ef311
Content-Type: application/json

--- response: 403 in 23 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5746cb3d-ff70-49a2-9fe9-dd5c785ef311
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_510dec41-7f86-4f19-bb07-f1bb84973bff","correlationId":"qa-5746cb3d-ff70-49a2-9fe9-dd5c785ef311"}
```

## 19. GET /v1/conversations/{id}/messages

```text
#19 GET http://localhost:7070/v1/conversations/cnv_510dec41-7f86-4f19-bb07-f1bb84973bff/messages
correlation: qa-f853dbca-5ab4-4714-8b10-ee6f33044fd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f853dbca-5ab4-4714-8b10-ee6f33044fd6
Content-Type: application/json

--- response: 403 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f853dbca-5ab4-4714-8b10-ee6f33044fd6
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_510dec41-7f86-4f19-bb07-f1bb84973bff/messages","correlationId":"qa-f853dbca-5ab4-4714-8b10-ee6f33044fd6"}
```

## 20. POST /v1/conversations/{id}/messages

```text
#20 POST http://localhost:7070/v1/conversations/cnv_510dec41-7f86-4f19-bb07-f1bb84973bff/messages
correlation: qa-a4ed5047-beef-46f3-b7e9-56e62d26ff89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4ed5047-beef-46f3-b7e9-56e62d26ff89
Content-Type: application/json

--- request body ---
{"body":"Hello?"}

--- response: 403 in 7 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a4ed5047-beef-46f3-b7e9-56e62d26ff89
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_510dec41-7f86-4f19-bb07-f1bb84973bff/messages","correlationId":"qa-a4ed5047-beef-46f3-b7e9-56e62d26ff89"}
```

## 21. GET /v1/conversations

```text
#21 GET http://localhost:7070/v1/conversations
correlation: qa-3171f6f4-dd8e-4a30-815e-6c51b8340def

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3171f6f4-dd8e-4a30-815e-6c51b8340def
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-3171f6f4-dd8e-4a30-815e-6c51b8340def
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
correlation: qa-29800c01-d4df-47e3-8185-6d8d929dfa71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-29800c01-d4df-47e3-8185-6d8d929dfa71
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-29800c01-d4df-47e3-8185-6d8d929dfa71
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

{"balance":5,"currency":"credits","accountId":"acc_56e03de5-85a8-416b-b90d-d94c88d8f44c"}
```

## 23. POST /v1/conversations/{id}/close

```text
#23 POST http://localhost:7070/v1/conversations/cnv_510dec41-7f86-4f19-bb07-f1bb84973bff/close
correlation: qa-dd59e173-c264-457d-8a7b-1502950d32b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd59e173-c264-457d-8a7b-1502950d32b2
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd59e173-c264-457d-8a7b-1502950d32b2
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

{"id":"cnv_510dec41-7f86-4f19-bb07-f1bb84973bff","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-1623db843b76","qa-c5e7aecacb25"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-09T15:03:25.258079234Z","closedAt":"2026-12-09T15:03:25.862222080Z"}
```

## 24. POST /v1/conversations/{id}/close

```text
#24 POST http://localhost:7070/v1/conversations/cnv_510dec41-7f86-4f19-bb07-f1bb84973bff/close
correlation: qa-6aaf315c-3542-499e-ab03-43eeb37560a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6aaf315c-3542-499e-ab03-43eeb37560a8
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-6aaf315c-3542-499e-ab03-43eeb37560a8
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

{"id":"cnv_510dec41-7f86-4f19-bb07-f1bb84973bff","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-1623db843b76","qa-c5e7aecacb25"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-09T15:03:25.258079234Z","closedAt":"2026-12-09T15:03:25.862222080Z"}
```

## 25. GET /v1/conversations/{id}/messages

```text
#25 GET http://localhost:7070/v1/conversations/cnv_510dec41-7f86-4f19-bb07-f1bb84973bff/messages
correlation: qa-21d71b8f-ceb5-4960-9810-d3dcdaf9fd54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21d71b8f-ceb5-4960-9810-d3dcdaf9fd54
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-21d71b8f-ceb5-4960-9810-d3dcdaf9fd54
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

{"items":[{"id":"msg_793ae808-c6dd-4879-a141-7768e1440dfc","conversationId":"cnv_510dec41-7f86-4f19-bb07-f1bb84973bff","sender":"qa-1623db843b76","body":"Hi Ben, got a minute?","createdAt":"2026-12-09T15:03:25.258094884Z"},{"id":"msg_b6557e1b-833d-4632-a2c4-4dd8c1a283d2","conversationId":"cnv_510dec41-7f86-4f19-bb07-f1bb84973bff","sender":"qa-c5e7aecacb25","body":"Sure, now works","createdAt":"2026-12-09T15:03:25.367558216Z"},{"id":"msg_6aed42cd-e58f-427d-bde0-de71fc4c2933","conversationId":"cnv_510dec41-7f86-4f19-bb07-f1bb84973bff","sender":"qa-c5e7aecacb25","body":"Calling you","createdAt":"2026-12-09T15:03:25.385415476Z"}],"total":3}
```

## 26. POST /v1/conversations/{id}/messages

```text
#26 POST http://localhost:7070/v1/conversations/cnv_510dec41-7f86-4f19-bb07-f1bb84973bff/messages
correlation: qa-1685d7ea-02c8-4691-aa19-1cac3bd0ecc5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1685d7ea-02c8-4691-aa19-1cac3bd0ecc5
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 3 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1685d7ea-02c8-4691-aa19-1cac3bd0ecc5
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_510dec41-7f86-4f19-bb07-f1bb84973bff/messages","correlationId":"qa-1685d7ea-02c8-4691-aa19-1cac3bd0ecc5"}
```

## 27. GET /v1/credits/balance

```text
#27 GET http://localhost:7070/v1/credits/balance
correlation: qa-0b6c92c3-3a8a-457f-84ee-aef4c34b4f40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0b6c92c3-3a8a-457f-84ee-aef4c34b4f40
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-0b6c92c3-3a8a-457f-84ee-aef4c34b4f40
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

{"balance":3,"currency":"credits","accountId":"acc_889dc8ae-e51a-4238-bb88-8b1d86ebd60d"}
```

## 28. DELETE /v1/accounts/me

```text
#28 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-27557152-1889-4052-8ffc-eb23f134cd65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27557152-1889-4052-8ffc-eb23f134cd65
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-27557152-1889-4052-8ffc-eb23f134cd65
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
correlation: qa-a36b7601-6478-4ea1-adb5-3a829c773368

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a36b7601-6478-4ea1-adb5-3a829c773368
Content-Type: application/json

--- request body ---
{"handle":"qa-57d28f2066ea","password":"****"}

--- response: 401 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a36b7601-6478-4ea1-adb5-3a829c773368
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a36b7601-6478-4ea1-adb5-3a829c773368"}
```

## 30. DELETE /v1/accounts/me

```text
#30 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-314949bb-115a-43d0-b8b8-9b8cae7fbc8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-314949bb-115a-43d0-b8b8-9b8cae7fbc8d
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-314949bb-115a-43d0-b8b8-9b8cae7fbc8d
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
correlation: qa-61c7ef60-cec4-402a-b038-c13fa30622f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61c7ef60-cec4-402a-b038-c13fa30622f8
Content-Type: application/json

--- request body ---
{"handle":"qa-c5e7aecacb25","password":"****"}

--- response: 401 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-61c7ef60-cec4-402a-b038-c13fa30622f8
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-61c7ef60-cec4-402a-b038-c13fa30622f8"}
```

## 32. DELETE /v1/accounts/me

```text
#32 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-19e8d4e7-feed-4517-8f84-0e967b9e3074

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19e8d4e7-feed-4517-8f84-0e967b9e3074
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-19e8d4e7-feed-4517-8f84-0e967b9e3074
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
correlation: qa-f82bb97e-df12-4d12-828b-06248c25ab95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f82bb97e-df12-4d12-828b-06248c25ab95
Content-Type: application/json

--- request body ---
{"handle":"qa-1623db843b76","password":"****"}

--- response: 401 in 4 ms ---
Date: Wed, 09 Dec 2026 15:03:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f82bb97e-df12-4d12-828b-06248c25ab95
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f82bb97e-df12-4d12-828b-06248c25ab95"}
```
