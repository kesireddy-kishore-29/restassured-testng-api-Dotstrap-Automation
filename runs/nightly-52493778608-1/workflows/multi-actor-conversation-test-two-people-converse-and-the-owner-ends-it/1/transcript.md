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
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-66054ba4-3daf-4ed3-b1b3-c613d706c9b3` |
| 2 | `POST /v1/accounts` | 201 | 16 | `qa-efb30835-8e00-49d2-b5e6-c0734d084f19` |
| 3 | `POST /v1/accounts` | 201 | 24 | `qa-9646f178-3a62-46c0-866f-9fd99bf0c263` |
| 4 | `POST /v1/auth/token` | 200 | 13 | `qa-cc68a4e1-e053-45dc-ad92-7aad45fb79a0` |
| 5 | `POST /v1/conversations` | 201 | 5 | `qa-f739cbec-f07f-4218-a140-c4a32d89f240` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-9107f454-3751-4522-9c05-d9b2ae391a06` |
| 7 | `GET /v1/conversations` | 200 | 25 | `qa-3e6896e2-d642-4a93-a6c6-f7538ec943c2` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 15 | `qa-2b917f7a-e612-4847-9ff7-95a9474a3797` |
| 9 | `POST /v1/conversations/{id}/read` | 200 | 10 | `qa-496ab4e3-dcdf-441e-9876-31738e96972e` |
| 10 | `GET /v1/conversations/{id}` | 200 | 11 | `qa-7929dbb9-b51b-465f-a80e-516674a56c5d` |
| 11 | `POST /v1/conversations/{id}/messages` | 201 | 11 | `qa-8cef0d8d-7159-44d1-adbb-f46d56bff2f4` |
| 12 | `POST /v1/conversations/{id}/messages` | 201 | 7 | `qa-aab12743-3341-43c5-a045-770c62118bb4` |
| 13 | `GET /v1/conversations/{id}` | 200 | 6 | `qa-e897b2a3-0ac5-4cf8-8134-0a3d62d07e9d` |
| 14 | `GET /v1/conversations/{id}/messages` | 200 | 6 | `qa-8e98efe6-565c-47ce-963e-f652882957df` |
| 15 | `GET /v1/credits/balance` | 200 | 7 | `qa-d2f0f766-a89d-48bd-b8d4-41eb4bdf14e0` |
| 16 | `GET /v1/credits/balance` | 200 | 8 | `qa-7bd258d1-a41f-4fb4-8f4c-99377c2ccb58` |
| 17 | `POST /v1/auth/token` | 200 | 12 | `qa-2d2af3e1-c543-47ec-8e18-6df4da81b530` |
| 18 | `GET /v1/conversations/{id}` | 403 | 8 | `qa-cc13d8bc-e168-49ac-9f62-c5cb2a242eb7` |
| 19 | `GET /v1/conversations/{id}/messages` | 403 | 12 | `qa-e47ea765-5dd9-419e-8b7c-27bcf090fb60` |
| 20 | `POST /v1/conversations/{id}/messages` | 403 | 7 | `qa-e1fda982-fe1c-4850-b020-8a240f9d3ecf` |
| 21 | `GET /v1/conversations` | 200 | 6 | `qa-cdab34bd-4941-4760-9755-3000ac727098` |
| 22 | `GET /v1/credits/balance` | 200 | 4 | `qa-9489284d-94ec-4270-a487-4e9f942909b1` |
| 23 | `POST /v1/conversations/{id}/close` | 200 | 7 | `qa-db0b68bb-e7a6-47b0-b56d-16ff37c2b4be` |
| 24 | `POST /v1/conversations/{id}/close` | 200 | 9 | `qa-0125a95e-b554-4f3b-b4ec-c260849d1d85` |
| 25 | `GET /v1/conversations/{id}/messages` | 200 | 8 | `qa-bc27a27a-d7a9-4efb-861b-9e2f6be645d9` |
| 26 | `POST /v1/conversations/{id}/messages` | 409 | 5 | `qa-b96f22ea-3c62-4e6f-a4eb-61ef541bbe12` |
| 27 | `GET /v1/credits/balance` | 200 | 5 | `qa-9a58b9bb-537e-48ea-9f73-8aed8325a9b4` |
| 28 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-281544d8-016c-41f0-a99c-dd7484c8b82f` |
| 29 | `POST /v1/auth/token` | 401 | 5 | `qa-fc6a2046-4648-4fd4-99c6-de20d2d6a452` |
| 30 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-f4d638c7-137f-4b18-b4c4-66dd02b499dd` |
| 31 | `POST /v1/auth/token` | 401 | 4 | `qa-f713f613-5377-4a15-9929-023729184bcf` |
| 32 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-299ebdd0-2dbb-4873-bdd4-8cee3afb4c02` |
| 33 | `POST /v1/auth/token` | 401 | 5 | `qa-a3e4df1a-7930-444b-a1c3-82f3b221fc23` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-66054ba4-3daf-4ed3-b1b3-c613d706c9b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66054ba4-3daf-4ed3-b1b3-c613d706c9b3
Content-Type: application/json

--- request body ---
{"handle":"qa-176cccfb4078","displayName":"QA 176cccfb4078","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-66054ba4-3daf-4ed3-b1b3-c613d706c9b3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 9
Location: /v1/accounts/qa-176cccfb4078
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1cb10c29-797f-4a0e-8254-f7f80a52500a","handle":"qa-176cccfb4078","displayName":"QA 176cccfb4078","region":"eu","role":"user","createdAt":"2026-12-29T09:44:19.694417667Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-efb30835-8e00-49d2-b5e6-c0734d084f19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-efb30835-8e00-49d2-b5e6-c0734d084f19
Content-Type: application/json

--- request body ---
{"handle":"qa-fbe3a818df7e","displayName":"QA fbe3a818df7e","password":"****","region":"us"}

--- response: 201 in 16 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-efb30835-8e00-49d2-b5e6-c0734d084f19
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
Location: /v1/accounts/qa-fbe3a818df7e
X-Served-Region: us
Content-Length: 181

{"id":"acc_4062df38-18e6-4b76-868b-2f939249fde5","handle":"qa-fbe3a818df7e","displayName":"QA fbe3a818df7e","region":"us","role":"user","createdAt":"2026-12-29T09:44:19.716864247Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-9646f178-3a62-46c0-866f-9fd99bf0c263

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9646f178-3a62-46c0-866f-9fd99bf0c263
Content-Type: application/json

--- request body ---
{"handle":"qa-dfc0de4aa479","displayName":"QA dfc0de4aa479","password":"****","region":"in"}

--- response: 201 in 24 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-9646f178-3a62-46c0-866f-9fd99bf0c263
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
Location: /v1/accounts/qa-dfc0de4aa479
X-Served-Region: in
Content-Length: 181

{"id":"acc_d34a07b4-ce88-4609-9bea-39c133583f7f","handle":"qa-dfc0de4aa479","displayName":"QA dfc0de4aa479","region":"in","role":"user","createdAt":"2026-12-29T09:44:19.758014833Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-cc68a4e1-e053-45dc-ad92-7aad45fb79a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc68a4e1-e053-45dc-ad92-7aad45fb79a0
Content-Type: application/json

--- request body ---
{"handle":"qa-176cccfb4078","password":"****"}

--- response: 200 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc68a4e1-e053-45dc-ad92-7aad45fb79a0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1cb10c29-797f-4a0e-8254-f7f80a52500a"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-f739cbec-f07f-4218-a140-c4a32d89f240

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f739cbec-f07f-4218-a140-c4a32d89f240
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-fbe3a818df7e","subject":"Project kickoff","message":"Hi Ben, got a minute?"}

--- response: 201 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f739cbec-f07f-4218-a140-c4a32d89f240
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
Location: /v1/conversations/cnv_91d2e025-cd13-4860-98b6-63664da4afa7
X-Data-Region: us
Content-Length: 238

{"id":"cnv_91d2e025-cd13-4860-98b6-63664da4afa7","subject":"Project kickoff","status":"open","region":"us","participants":["qa-176cccfb4078","qa-fbe3a818df7e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:19.803418925Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9107f454-3751-4522-9c05-d9b2ae391a06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9107f454-3751-4522-9c05-d9b2ae391a06
Content-Type: application/json

--- request body ---
{"handle":"qa-fbe3a818df7e","password":"****"}

--- response: 200 in 19 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-9107f454-3751-4522-9c05-d9b2ae391a06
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4062df38-18e6-4b76-868b-2f939249fde5"}
```

## 7. GET /v1/conversations

```text
#7 GET http://localhost:7070/v1/conversations
correlation: qa-3e6896e2-d642-4a93-a6c6-f7538ec943c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e6896e2-d642-4a93-a6c6-f7538ec943c2
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e6896e2-d642-4a93-a6c6-f7538ec943c2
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

{"items":[{"id":"cnv_91d2e025-cd13-4860-98b6-63664da4afa7","subject":"Project kickoff","status":"open","region":"us","participants":["qa-176cccfb4078","qa-fbe3a818df7e"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-29T09:44:19.803418925Z"}],"total":1}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_91d2e025-cd13-4860-98b6-63664da4afa7/messages
correlation: qa-2b917f7a-e612-4847-9ff7-95a9474a3797

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b917f7a-e612-4847-9ff7-95a9474a3797
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b917f7a-e612-4847-9ff7-95a9474a3797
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

{"items":[{"id":"msg_a6c8970b-90d2-4c89-a8f2-b6c37827ff8b","conversationId":"cnv_91d2e025-cd13-4860-98b6-63664da4afa7","sender":"qa-176cccfb4078","body":"Hi Ben, got a minute?","createdAt":"2026-12-29T09:44:19.803454754Z"}],"total":1}
```

## 9. POST /v1/conversations/{id}/read

```text
#9 POST http://localhost:7070/v1/conversations/cnv_91d2e025-cd13-4860-98b6-63664da4afa7/read
correlation: qa-496ab4e3-dcdf-441e-9876-31738e96972e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-496ab4e3-dcdf-441e-9876-31738e96972e
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-496ab4e3-dcdf-441e-9876-31738e96972e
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

{"conversationId":"cnv_91d2e025-cd13-4860-98b6-63664da4afa7","unreadCount":0}
```

## 10. GET /v1/conversations/{id}

```text
#10 GET http://localhost:7070/v1/conversations/cnv_91d2e025-cd13-4860-98b6-63664da4afa7
correlation: qa-7929dbb9-b51b-465f-a80e-516674a56c5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7929dbb9-b51b-465f-a80e-516674a56c5d
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-7929dbb9-b51b-465f-a80e-516674a56c5d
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

{"id":"cnv_91d2e025-cd13-4860-98b6-63664da4afa7","subject":"Project kickoff","status":"open","region":"us","participants":["qa-176cccfb4078","qa-fbe3a818df7e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:19.803418925Z"}
```

## 11. POST /v1/conversations/{id}/messages

```text
#11 POST http://localhost:7070/v1/conversations/cnv_91d2e025-cd13-4860-98b6-63664da4afa7/messages
correlation: qa-8cef0d8d-7159-44d1-adbb-f46d56bff2f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8cef0d8d-7159-44d1-adbb-f46d56bff2f4
Content-Type: application/json

--- request body ---
{"body":"Sure, now works"}

--- response: 201 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-8cef0d8d-7159-44d1-adbb-f46d56bff2f4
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

{"id":"msg_56bf2817-10eb-41d9-a996-e2277a86d5fb","conversationId":"cnv_91d2e025-cd13-4860-98b6-63664da4afa7","sender":"qa-fbe3a818df7e","body":"Sure, now works","createdAt":"2026-12-29T09:44:19.989518092Z"}
```

## 12. POST /v1/conversations/{id}/messages

```text
#12 POST http://localhost:7070/v1/conversations/cnv_91d2e025-cd13-4860-98b6-63664da4afa7/messages
correlation: qa-aab12743-3341-43c5-a045-770c62118bb4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aab12743-3341-43c5-a045-770c62118bb4
Content-Type: application/json

--- request body ---
{"body":"Calling you"}

--- response: 201 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-aab12743-3341-43c5-a045-770c62118bb4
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

{"id":"msg_6fe013a2-346f-4b51-8d28-f037a0a10fc8","conversationId":"cnv_91d2e025-cd13-4860-98b6-63664da4afa7","sender":"qa-fbe3a818df7e","body":"Calling you","createdAt":"2026-12-29T09:44:20.006147481Z"}
```

## 13. GET /v1/conversations/{id}

```text
#13 GET http://localhost:7070/v1/conversations/cnv_91d2e025-cd13-4860-98b6-63664da4afa7
correlation: qa-e897b2a3-0ac5-4cf8-8134-0a3d62d07e9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e897b2a3-0ac5-4cf8-8134-0a3d62d07e9d
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-e897b2a3-0ac5-4cf8-8134-0a3d62d07e9d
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

{"id":"cnv_91d2e025-cd13-4860-98b6-63664da4afa7","subject":"Project kickoff","status":"open","region":"us","participants":["qa-176cccfb4078","qa-fbe3a818df7e"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-29T09:44:19.803418925Z"}
```

## 14. GET /v1/conversations/{id}/messages

```text
#14 GET http://localhost:7070/v1/conversations/cnv_91d2e025-cd13-4860-98b6-63664da4afa7/messages
correlation: qa-8e98efe6-565c-47ce-963e-f652882957df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e98efe6-565c-47ce-963e-f652882957df
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e98efe6-565c-47ce-963e-f652882957df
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

{"items":[{"id":"msg_a6c8970b-90d2-4c89-a8f2-b6c37827ff8b","conversationId":"cnv_91d2e025-cd13-4860-98b6-63664da4afa7","sender":"qa-176cccfb4078","body":"Hi Ben, got a minute?","createdAt":"2026-12-29T09:44:19.803454754Z"},{"id":"msg_56bf2817-10eb-41d9-a996-e2277a86d5fb","conversationId":"cnv_91d2e025-cd13-4860-98b6-63664da4afa7","sender":"qa-fbe3a818df7e","body":"Sure, now works","createdAt":"2026-12-29T09:44:19.989518092Z"},{"id":"msg_6fe013a2-346f-4b51-8d28-f037a0a10fc8","conversationId":"cnv_91d2e025-cd13-4860-98b6-63664da4afa7","sender":"qa-fbe3a818df7e","body":"Calling you","createdAt":"2026-12-29T09:44:20.006147481Z"}],"total":3}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-d2f0f766-a89d-48bd-b8d4-41eb4bdf14e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2f0f766-a89d-48bd-b8d4-41eb4bdf14e0
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-d2f0f766-a89d-48bd-b8d4-41eb4bdf14e0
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

{"balance":4,"currency":"credits","accountId":"acc_1cb10c29-797f-4a0e-8254-f7f80a52500a"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-7bd258d1-a41f-4fb4-8f4c-99377c2ccb58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7bd258d1-a41f-4fb4-8f4c-99377c2ccb58
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-7bd258d1-a41f-4fb4-8f4c-99377c2ccb58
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

{"balance":3,"currency":"credits","accountId":"acc_4062df38-18e6-4b76-868b-2f939249fde5"}
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-2d2af3e1-c543-47ec-8e18-6df4da81b530

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d2af3e1-c543-47ec-8e18-6df4da81b530
Content-Type: application/json

--- request body ---
{"handle":"qa-dfc0de4aa479","password":"****"}

--- response: 200 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d2af3e1-c543-47ec-8e18-6df4da81b530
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d34a07b4-ce88-4609-9bea-39c133583f7f"}
```

## 18. GET /v1/conversations/{id}

```text
#18 GET http://localhost:7070/v1/conversations/cnv_91d2e025-cd13-4860-98b6-63664da4afa7
correlation: qa-cc13d8bc-e168-49ac-9f62-c5cb2a242eb7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc13d8bc-e168-49ac-9f62-c5cb2a242eb7
Content-Type: application/json

--- response: 403 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cc13d8bc-e168-49ac-9f62-c5cb2a242eb7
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_91d2e025-cd13-4860-98b6-63664da4afa7","correlationId":"qa-cc13d8bc-e168-49ac-9f62-c5cb2a242eb7"}
```

## 19. GET /v1/conversations/{id}/messages

```text
#19 GET http://localhost:7070/v1/conversations/cnv_91d2e025-cd13-4860-98b6-63664da4afa7/messages
correlation: qa-e47ea765-5dd9-419e-8b7c-27bcf090fb60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e47ea765-5dd9-419e-8b7c-27bcf090fb60
Content-Type: application/json

--- response: 403 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e47ea765-5dd9-419e-8b7c-27bcf090fb60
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_91d2e025-cd13-4860-98b6-63664da4afa7/messages","correlationId":"qa-e47ea765-5dd9-419e-8b7c-27bcf090fb60"}
```

## 20. POST /v1/conversations/{id}/messages

```text
#20 POST http://localhost:7070/v1/conversations/cnv_91d2e025-cd13-4860-98b6-63664da4afa7/messages
correlation: qa-e1fda982-fe1c-4850-b020-8a240f9d3ecf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1fda982-fe1c-4850-b020-8a240f9d3ecf
Content-Type: application/json

--- request body ---
{"body":"Hello?"}

--- response: 403 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e1fda982-fe1c-4850-b020-8a240f9d3ecf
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_91d2e025-cd13-4860-98b6-63664da4afa7/messages","correlationId":"qa-e1fda982-fe1c-4850-b020-8a240f9d3ecf"}
```

## 21. GET /v1/conversations

```text
#21 GET http://localhost:7070/v1/conversations
correlation: qa-cdab34bd-4941-4760-9755-3000ac727098

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cdab34bd-4941-4760-9755-3000ac727098
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-cdab34bd-4941-4760-9755-3000ac727098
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
correlation: qa-9489284d-94ec-4270-a487-4e9f942909b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9489284d-94ec-4270-a487-4e9f942909b1
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-9489284d-94ec-4270-a487-4e9f942909b1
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

{"balance":5,"currency":"credits","accountId":"acc_d34a07b4-ce88-4609-9bea-39c133583f7f"}
```

## 23. POST /v1/conversations/{id}/close

```text
#23 POST http://localhost:7070/v1/conversations/cnv_91d2e025-cd13-4860-98b6-63664da4afa7/close
correlation: qa-db0b68bb-e7a6-47b0-b56d-16ff37c2b4be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db0b68bb-e7a6-47b0-b56d-16ff37c2b4be
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-db0b68bb-e7a6-47b0-b56d-16ff37c2b4be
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

{"id":"cnv_91d2e025-cd13-4860-98b6-63664da4afa7","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-176cccfb4078","qa-fbe3a818df7e"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-29T09:44:19.803418925Z","closedAt":"2026-12-29T09:44:20.740488204Z"}
```

## 24. POST /v1/conversations/{id}/close

```text
#24 POST http://localhost:7070/v1/conversations/cnv_91d2e025-cd13-4860-98b6-63664da4afa7/close
correlation: qa-0125a95e-b554-4f3b-b4ec-c260849d1d85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0125a95e-b554-4f3b-b4ec-c260849d1d85
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-0125a95e-b554-4f3b-b4ec-c260849d1d85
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

{"id":"cnv_91d2e025-cd13-4860-98b6-63664da4afa7","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-176cccfb4078","qa-fbe3a818df7e"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-29T09:44:19.803418925Z","closedAt":"2026-12-29T09:44:20.740488204Z"}
```

## 25. GET /v1/conversations/{id}/messages

```text
#25 GET http://localhost:7070/v1/conversations/cnv_91d2e025-cd13-4860-98b6-63664da4afa7/messages
correlation: qa-bc27a27a-d7a9-4efb-861b-9e2f6be645d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc27a27a-d7a9-4efb-861b-9e2f6be645d9
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc27a27a-d7a9-4efb-861b-9e2f6be645d9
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

{"items":[{"id":"msg_a6c8970b-90d2-4c89-a8f2-b6c37827ff8b","conversationId":"cnv_91d2e025-cd13-4860-98b6-63664da4afa7","sender":"qa-176cccfb4078","body":"Hi Ben, got a minute?","createdAt":"2026-12-29T09:44:19.803454754Z"},{"id":"msg_56bf2817-10eb-41d9-a996-e2277a86d5fb","conversationId":"cnv_91d2e025-cd13-4860-98b6-63664da4afa7","sender":"qa-fbe3a818df7e","body":"Sure, now works","createdAt":"2026-12-29T09:44:19.989518092Z"},{"id":"msg_6fe013a2-346f-4b51-8d28-f037a0a10fc8","conversationId":"cnv_91d2e025-cd13-4860-98b6-63664da4afa7","sender":"qa-fbe3a818df7e","body":"Calling you","createdAt":"2026-12-29T09:44:20.006147481Z"}],"total":3}
```

## 26. POST /v1/conversations/{id}/messages

```text
#26 POST http://localhost:7070/v1/conversations/cnv_91d2e025-cd13-4860-98b6-63664da4afa7/messages
correlation: qa-b96f22ea-3c62-4e6f-a4eb-61ef541bbe12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b96f22ea-3c62-4e6f-a4eb-61ef541bbe12
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b96f22ea-3c62-4e6f-a4eb-61ef541bbe12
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_91d2e025-cd13-4860-98b6-63664da4afa7/messages","correlationId":"qa-b96f22ea-3c62-4e6f-a4eb-61ef541bbe12"}
```

## 27. GET /v1/credits/balance

```text
#27 GET http://localhost:7070/v1/credits/balance
correlation: qa-9a58b9bb-537e-48ea-9f73-8aed8325a9b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a58b9bb-537e-48ea-9f73-8aed8325a9b4
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-9a58b9bb-537e-48ea-9f73-8aed8325a9b4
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

{"balance":3,"currency":"credits","accountId":"acc_4062df38-18e6-4b76-868b-2f939249fde5"}
```

## 28. DELETE /v1/accounts/me

```text
#28 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-281544d8-016c-41f0-a99c-dd7484c8b82f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-281544d8-016c-41f0-a99c-dd7484c8b82f
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-281544d8-016c-41f0-a99c-dd7484c8b82f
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
correlation: qa-fc6a2046-4648-4fd4-99c6-de20d2d6a452

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc6a2046-4648-4fd4-99c6-de20d2d6a452
Content-Type: application/json

--- request body ---
{"handle":"qa-dfc0de4aa479","password":"****"}

--- response: 401 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fc6a2046-4648-4fd4-99c6-de20d2d6a452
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fc6a2046-4648-4fd4-99c6-de20d2d6a452"}
```

## 30. DELETE /v1/accounts/me

```text
#30 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f4d638c7-137f-4b18-b4c4-66dd02b499dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4d638c7-137f-4b18-b4c4-66dd02b499dd
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f4d638c7-137f-4b18-b4c4-66dd02b499dd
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
correlation: qa-f713f613-5377-4a15-9929-023729184bcf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f713f613-5377-4a15-9929-023729184bcf
Content-Type: application/json

--- request body ---
{"handle":"qa-fbe3a818df7e","password":"****"}

--- response: 401 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f713f613-5377-4a15-9929-023729184bcf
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f713f613-5377-4a15-9929-023729184bcf"}
```

## 32. DELETE /v1/accounts/me

```text
#32 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-299ebdd0-2dbb-4873-bdd4-8cee3afb4c02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-299ebdd0-2dbb-4873-bdd4-8cee3afb4c02
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-299ebdd0-2dbb-4873-bdd4-8cee3afb4c02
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
correlation: qa-a3e4df1a-7930-444b-a1c3-82f3b221fc23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3e4df1a-7930-444b-a1c3-82f3b221fc23
Content-Type: application/json

--- request body ---
{"handle":"qa-176cccfb4078","password":"****"}

--- response: 401 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a3e4df1a-7930-444b-a1c3-82f3b221fc23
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a3e4df1a-7930-444b-a1c3-82f3b221fc23"}
```
