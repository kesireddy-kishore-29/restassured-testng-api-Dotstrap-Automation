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
| 1 | `POST /v1/accounts` | 201 | 14 | `qa-84f56fef-01fe-45b8-8b4c-df77524e338c` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-11ae513c-119f-4574-816f-b894c8dc2701` |
| 3 | `POST /v1/accounts` | 201 | 15 | `qa-a9d48515-6d31-4a4e-9b81-78e632da218e` |
| 4 | `POST /v1/auth/token` | 200 | 12 | `qa-1598bea5-6392-4a33-bdec-c5392b3ba92a` |
| 5 | `POST /v1/conversations` | 201 | 6 | `qa-9611aa97-4d54-4e41-a2af-d21bfa3dc8e9` |
| 6 | `POST /v1/auth/token` | 200 | 8 | `qa-c141709b-7f91-4327-be8c-cfcaf2cc1c40` |
| 7 | `GET /v1/conversations` | 200 | 17 | `qa-0e2a295c-1258-4f45-b13d-6ee42b5a17fb` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 9 | `qa-06952f49-4ccf-4784-9b1b-5206f385a8aa` |
| 9 | `POST /v1/conversations/{id}/read` | 200 | 16 | `qa-3474076a-5a5c-47d6-ae73-97c916c2c231` |
| 10 | `GET /v1/conversations/{id}` | 200 | 12 | `qa-0f726a78-902c-46c5-99b1-458c2f3c3441` |
| 11 | `POST /v1/conversations/{id}/messages` | 201 | 12 | `qa-27388c20-1f5d-4908-a645-87f71355accd` |
| 12 | `POST /v1/conversations/{id}/messages` | 201 | 13 | `qa-a9625ed2-bb97-44db-b93a-0d0906faaf60` |
| 13 | `GET /v1/conversations/{id}` | 200 | 9 | `qa-c5578b42-a59a-4c0b-92a7-5776da2a7825` |
| 14 | `GET /v1/conversations/{id}/messages` | 200 | 13 | `qa-525ed8d2-f3a6-423f-8560-07e8f548cfa6` |
| 15 | `GET /v1/credits/balance` | 200 | 15 | `qa-687c7a86-2e0b-4c2d-870d-aaa3fe550716` |
| 16 | `GET /v1/credits/balance` | 200 | 9 | `qa-da68d91a-c0af-4750-bdba-8c8f9c5909f6` |
| 17 | `POST /v1/auth/token` | 200 | 12 | `qa-1f664831-ff3a-44e9-93ee-a4ce9d24160a` |
| 18 | `GET /v1/conversations/{id}` | 403 | 10 | `qa-8b6f5b37-37e1-4218-8da2-b72156d592ae` |
| 19 | `GET /v1/conversations/{id}/messages` | 403 | 9 | `qa-c962e5dd-00e7-4ca5-87d6-3ba126743de9` |
| 20 | `POST /v1/conversations/{id}/messages` | 403 | 7 | `qa-c155274e-b8a7-4111-acab-03211367e541` |
| 21 | `GET /v1/conversations` | 200 | 5 | `qa-a9c88fde-19a6-4f76-9ed7-18b50dea3bf2` |
| 22 | `GET /v1/credits/balance` | 200 | 4 | `qa-5cd9bd9e-793f-44cb-8a25-ee75b66aff76` |
| 23 | `POST /v1/conversations/{id}/close` | 200 | 8 | `qa-bdad1a11-e32e-4026-88c9-745c4e996124` |
| 24 | `POST /v1/conversations/{id}/close` | 200 | 5 | `qa-4215bdeb-e69d-44a4-83e8-c378c06e8c23` |
| 25 | `GET /v1/conversations/{id}/messages` | 200 | 7 | `qa-7a2b5889-159a-4139-9b55-97c2a5f338af` |
| 26 | `POST /v1/conversations/{id}/messages` | 409 | 4 | `qa-39e32344-b3fd-474f-b44b-ee4149be59b0` |
| 27 | `GET /v1/credits/balance` | 200 | 6 | `qa-aef09441-1c4d-484c-98f2-62779ec062cd` |
| 28 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-5b8d4305-6d86-448f-a2d1-8c17ca9f7a5d` |
| 29 | `POST /v1/auth/token` | 401 | 5 | `qa-b2141418-ddc7-4822-aa67-ab8cd9d5349d` |
| 30 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-b7de292a-d936-48a5-a355-9c80d46a41db` |
| 31 | `POST /v1/auth/token` | 401 | 4 | `qa-8a09c81c-fd32-439e-b617-872721e398ac` |
| 32 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-4870df0b-79f3-40b1-a240-83e566c40d78` |
| 33 | `POST /v1/auth/token` | 401 | 4 | `qa-9e25c6bc-b2a0-46c2-b081-602c98f8954b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-84f56fef-01fe-45b8-8b4c-df77524e338c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84f56fef-01fe-45b8-8b4c-df77524e338c
Content-Type: application/json

--- request body ---
{"handle":"qa-932ffd90b196","displayName":"QA 932ffd90b196","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-84f56fef-01fe-45b8-8b4c-df77524e338c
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
Location: /v1/accounts/qa-932ffd90b196
X-Served-Region: eu
Content-Length: 181

{"id":"acc_956602f5-79a6-4b67-a0f6-cc19e26fbfe1","handle":"qa-932ffd90b196","displayName":"QA 932ffd90b196","region":"eu","role":"user","createdAt":"2026-12-30T09:31:15.763969261Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-11ae513c-119f-4574-816f-b894c8dc2701

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11ae513c-119f-4574-816f-b894c8dc2701
Content-Type: application/json

--- request body ---
{"handle":"qa-69cc0a09b874","displayName":"QA 69cc0a09b874","password":"****","region":"us"}

--- response: 201 in 28 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-11ae513c-119f-4574-816f-b894c8dc2701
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
Location: /v1/accounts/qa-69cc0a09b874
X-Served-Region: us
Content-Length: 181

{"id":"acc_889833c5-3684-4f21-900a-4df30e849c42","handle":"qa-69cc0a09b874","displayName":"QA 69cc0a09b874","region":"us","role":"user","createdAt":"2026-12-30T09:31:15.806106074Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-a9d48515-6d31-4a4e-9b81-78e632da218e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9d48515-6d31-4a4e-9b81-78e632da218e
Content-Type: application/json

--- request body ---
{"handle":"qa-72869fdbbfd5","displayName":"QA 72869fdbbfd5","password":"****","region":"in"}

--- response: 201 in 15 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9d48515-6d31-4a4e-9b81-78e632da218e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 10
Location: /v1/accounts/qa-72869fdbbfd5
X-Served-Region: in
Content-Length: 181

{"id":"acc_5eba5183-c2c7-42b1-a908-f1cb9b9ae5f8","handle":"qa-72869fdbbfd5","displayName":"QA 72869fdbbfd5","region":"in","role":"user","createdAt":"2026-12-30T09:31:15.827328381Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-1598bea5-6392-4a33-bdec-c5392b3ba92a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1598bea5-6392-4a33-bdec-c5392b3ba92a
Content-Type: application/json

--- request body ---
{"handle":"qa-932ffd90b196","password":"****"}

--- response: 200 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-1598bea5-6392-4a33-bdec-c5392b3ba92a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_956602f5-79a6-4b67-a0f6-cc19e26fbfe1"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-9611aa97-4d54-4e41-a2af-d21bfa3dc8e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9611aa97-4d54-4e41-a2af-d21bfa3dc8e9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-69cc0a09b874","subject":"Project kickoff","message":"Hi Ben, got a minute?"}

--- response: 201 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-9611aa97-4d54-4e41-a2af-d21bfa3dc8e9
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
Location: /v1/conversations/cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190
X-Data-Region: us
Content-Length: 238

{"id":"cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190","subject":"Project kickoff","status":"open","region":"us","participants":["qa-932ffd90b196","qa-69cc0a09b874"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:15.868420448Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c141709b-7f91-4327-be8c-cfcaf2cc1c40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c141709b-7f91-4327-be8c-cfcaf2cc1c40
Content-Type: application/json

--- request body ---
{"handle":"qa-69cc0a09b874","password":"****"}

--- response: 200 in 8 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-c141709b-7f91-4327-be8c-cfcaf2cc1c40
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_889833c5-3684-4f21-900a-4df30e849c42"}
```

## 7. GET /v1/conversations

```text
#7 GET http://localhost:7070/v1/conversations
correlation: qa-0e2a295c-1258-4f45-b13d-6ee42b5a17fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e2a295c-1258-4f45-b13d-6ee42b5a17fb
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e2a295c-1258-4f45-b13d-6ee42b5a17fb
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

{"items":[{"id":"cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190","subject":"Project kickoff","status":"open","region":"us","participants":["qa-932ffd90b196","qa-69cc0a09b874"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-30T09:31:15.868420448Z"}],"total":1}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190/messages
correlation: qa-06952f49-4ccf-4784-9b1b-5206f385a8aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06952f49-4ccf-4784-9b1b-5206f385a8aa
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-06952f49-4ccf-4784-9b1b-5206f385a8aa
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

{"items":[{"id":"msg_98bb1cbd-8837-42fd-9649-184c7cf0d4a2","conversationId":"cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190","sender":"qa-932ffd90b196","body":"Hi Ben, got a minute?","createdAt":"2026-12-30T09:31:15.868439397Z"}],"total":1}
```

## 9. POST /v1/conversations/{id}/read

```text
#9 POST http://localhost:7070/v1/conversations/cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190/read
correlation: qa-3474076a-5a5c-47d6-ae73-97c916c2c231

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3474076a-5a5c-47d6-ae73-97c916c2c231
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-3474076a-5a5c-47d6-ae73-97c916c2c231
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

{"conversationId":"cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190","unreadCount":0}
```

## 10. GET /v1/conversations/{id}

```text
#10 GET http://localhost:7070/v1/conversations/cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190
correlation: qa-0f726a78-902c-46c5-99b1-458c2f3c3441

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f726a78-902c-46c5-99b1-458c2f3c3441
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f726a78-902c-46c5-99b1-458c2f3c3441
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

{"id":"cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190","subject":"Project kickoff","status":"open","region":"us","participants":["qa-932ffd90b196","qa-69cc0a09b874"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:15.868420448Z"}
```

## 11. POST /v1/conversations/{id}/messages

```text
#11 POST http://localhost:7070/v1/conversations/cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190/messages
correlation: qa-27388c20-1f5d-4908-a645-87f71355accd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27388c20-1f5d-4908-a645-87f71355accd
Content-Type: application/json

--- request body ---
{"body":"Sure, now works"}

--- response: 201 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-27388c20-1f5d-4908-a645-87f71355accd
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

{"id":"msg_508c9983-1f09-40b5-95a9-8ac72ee94697","conversationId":"cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190","sender":"qa-69cc0a09b874","body":"Sure, now works","createdAt":"2026-12-30T09:31:16.016566032Z"}
```

## 12. POST /v1/conversations/{id}/messages

```text
#12 POST http://localhost:7070/v1/conversations/cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190/messages
correlation: qa-a9625ed2-bb97-44db-b93a-0d0906faaf60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9625ed2-bb97-44db-b93a-0d0906faaf60
Content-Type: application/json

--- request body ---
{"body":"Calling you"}

--- response: 201 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9625ed2-bb97-44db-b93a-0d0906faaf60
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

{"id":"msg_6206dc68-c80f-49a9-af99-912f7f59ad9c","conversationId":"cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190","sender":"qa-69cc0a09b874","body":"Calling you","createdAt":"2026-12-30T09:31:16.049272152Z"}
```

## 13. GET /v1/conversations/{id}

```text
#13 GET http://localhost:7070/v1/conversations/cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190
correlation: qa-c5578b42-a59a-4c0b-92a7-5776da2a7825

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5578b42-a59a-4c0b-92a7-5776da2a7825
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5578b42-a59a-4c0b-92a7-5776da2a7825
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

{"id":"cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190","subject":"Project kickoff","status":"open","region":"us","participants":["qa-932ffd90b196","qa-69cc0a09b874"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-30T09:31:15.868420448Z"}
```

## 14. GET /v1/conversations/{id}/messages

```text
#14 GET http://localhost:7070/v1/conversations/cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190/messages
correlation: qa-525ed8d2-f3a6-423f-8560-07e8f548cfa6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-525ed8d2-f3a6-423f-8560-07e8f548cfa6
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-525ed8d2-f3a6-423f-8560-07e8f548cfa6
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

{"items":[{"id":"msg_98bb1cbd-8837-42fd-9649-184c7cf0d4a2","conversationId":"cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190","sender":"qa-932ffd90b196","body":"Hi Ben, got a minute?","createdAt":"2026-12-30T09:31:15.868439397Z"},{"id":"msg_508c9983-1f09-40b5-95a9-8ac72ee94697","conversationId":"cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190","sender":"qa-69cc0a09b874","body":"Sure, now works","createdAt":"2026-12-30T09:31:16.016566032Z"},{"id":"msg_6206dc68-c80f-49a9-af99-912f7f59ad9c","conversationId":"cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190","sender":"qa-69cc0a09b874","body":"Calling you","createdAt":"2026-12-30T09:31:16.049272152Z"}],"total":3}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-687c7a86-2e0b-4c2d-870d-aaa3fe550716

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-687c7a86-2e0b-4c2d-870d-aaa3fe550716
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-687c7a86-2e0b-4c2d-870d-aaa3fe550716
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

{"balance":4,"currency":"credits","accountId":"acc_956602f5-79a6-4b67-a0f6-cc19e26fbfe1"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-da68d91a-c0af-4750-bdba-8c8f9c5909f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da68d91a-c0af-4750-bdba-8c8f9c5909f6
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-da68d91a-c0af-4750-bdba-8c8f9c5909f6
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

{"balance":3,"currency":"credits","accountId":"acc_889833c5-3684-4f21-900a-4df30e849c42"}
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-1f664831-ff3a-44e9-93ee-a4ce9d24160a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f664831-ff3a-44e9-93ee-a4ce9d24160a
Content-Type: application/json

--- request body ---
{"handle":"qa-72869fdbbfd5","password":"****"}

--- response: 200 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f664831-ff3a-44e9-93ee-a4ce9d24160a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5eba5183-c2c7-42b1-a908-f1cb9b9ae5f8"}
```

## 18. GET /v1/conversations/{id}

```text
#18 GET http://localhost:7070/v1/conversations/cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190
correlation: qa-8b6f5b37-37e1-4218-8da2-b72156d592ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b6f5b37-37e1-4218-8da2-b72156d592ae
Content-Type: application/json

--- response: 403 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8b6f5b37-37e1-4218-8da2-b72156d592ae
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190","correlationId":"qa-8b6f5b37-37e1-4218-8da2-b72156d592ae"}
```

## 19. GET /v1/conversations/{id}/messages

```text
#19 GET http://localhost:7070/v1/conversations/cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190/messages
correlation: qa-c962e5dd-00e7-4ca5-87d6-3ba126743de9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c962e5dd-00e7-4ca5-87d6-3ba126743de9
Content-Type: application/json

--- response: 403 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c962e5dd-00e7-4ca5-87d6-3ba126743de9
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190/messages","correlationId":"qa-c962e5dd-00e7-4ca5-87d6-3ba126743de9"}
```

## 20. POST /v1/conversations/{id}/messages

```text
#20 POST http://localhost:7070/v1/conversations/cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190/messages
correlation: qa-c155274e-b8a7-4111-acab-03211367e541

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c155274e-b8a7-4111-acab-03211367e541
Content-Type: application/json

--- request body ---
{"body":"Hello?"}

--- response: 403 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c155274e-b8a7-4111-acab-03211367e541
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190/messages","correlationId":"qa-c155274e-b8a7-4111-acab-03211367e541"}
```

## 21. GET /v1/conversations

```text
#21 GET http://localhost:7070/v1/conversations
correlation: qa-a9c88fde-19a6-4f76-9ed7-18b50dea3bf2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9c88fde-19a6-4f76-9ed7-18b50dea3bf2
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9c88fde-19a6-4f76-9ed7-18b50dea3bf2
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
correlation: qa-5cd9bd9e-793f-44cb-8a25-ee75b66aff76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5cd9bd9e-793f-44cb-8a25-ee75b66aff76
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-5cd9bd9e-793f-44cb-8a25-ee75b66aff76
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

{"balance":5,"currency":"credits","accountId":"acc_5eba5183-c2c7-42b1-a908-f1cb9b9ae5f8"}
```

## 23. POST /v1/conversations/{id}/close

```text
#23 POST http://localhost:7070/v1/conversations/cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190/close
correlation: qa-bdad1a11-e32e-4026-88c9-745c4e996124

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bdad1a11-e32e-4026-88c9-745c4e996124
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-bdad1a11-e32e-4026-88c9-745c4e996124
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

{"id":"cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-932ffd90b196","qa-69cc0a09b874"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-30T09:31:15.868420448Z","closedAt":"2026-12-30T09:31:16.518387475Z"}
```

## 24. POST /v1/conversations/{id}/close

```text
#24 POST http://localhost:7070/v1/conversations/cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190/close
correlation: qa-4215bdeb-e69d-44a4-83e8-c378c06e8c23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4215bdeb-e69d-44a4-83e8-c378c06e8c23
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-4215bdeb-e69d-44a4-83e8-c378c06e8c23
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

{"id":"cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-932ffd90b196","qa-69cc0a09b874"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-30T09:31:15.868420448Z","closedAt":"2026-12-30T09:31:16.518387475Z"}
```

## 25. GET /v1/conversations/{id}/messages

```text
#25 GET http://localhost:7070/v1/conversations/cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190/messages
correlation: qa-7a2b5889-159a-4139-9b55-97c2a5f338af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a2b5889-159a-4139-9b55-97c2a5f338af
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a2b5889-159a-4139-9b55-97c2a5f338af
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

{"items":[{"id":"msg_98bb1cbd-8837-42fd-9649-184c7cf0d4a2","conversationId":"cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190","sender":"qa-932ffd90b196","body":"Hi Ben, got a minute?","createdAt":"2026-12-30T09:31:15.868439397Z"},{"id":"msg_508c9983-1f09-40b5-95a9-8ac72ee94697","conversationId":"cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190","sender":"qa-69cc0a09b874","body":"Sure, now works","createdAt":"2026-12-30T09:31:16.016566032Z"},{"id":"msg_6206dc68-c80f-49a9-af99-912f7f59ad9c","conversationId":"cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190","sender":"qa-69cc0a09b874","body":"Calling you","createdAt":"2026-12-30T09:31:16.049272152Z"}],"total":3}
```

## 26. POST /v1/conversations/{id}/messages

```text
#26 POST http://localhost:7070/v1/conversations/cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190/messages
correlation: qa-39e32344-b3fd-474f-b44b-ee4149be59b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39e32344-b3fd-474f-b44b-ee4149be59b0
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-39e32344-b3fd-474f-b44b-ee4149be59b0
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_ecce325f-a21a-487f-a6e2-c5a10c78e190/messages","correlationId":"qa-39e32344-b3fd-474f-b44b-ee4149be59b0"}
```

## 27. GET /v1/credits/balance

```text
#27 GET http://localhost:7070/v1/credits/balance
correlation: qa-aef09441-1c4d-484c-98f2-62779ec062cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aef09441-1c4d-484c-98f2-62779ec062cd
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-aef09441-1c4d-484c-98f2-62779ec062cd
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

{"balance":3,"currency":"credits","accountId":"acc_889833c5-3684-4f21-900a-4df30e849c42"}
```

## 28. DELETE /v1/accounts/me

```text
#28 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5b8d4305-6d86-448f-a2d1-8c17ca9f7a5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b8d4305-6d86-448f-a2d1-8c17ca9f7a5d
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5b8d4305-6d86-448f-a2d1-8c17ca9f7a5d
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
correlation: qa-b2141418-ddc7-4822-aa67-ab8cd9d5349d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2141418-ddc7-4822-aa67-ab8cd9d5349d
Content-Type: application/json

--- request body ---
{"handle":"qa-72869fdbbfd5","password":"****"}

--- response: 401 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b2141418-ddc7-4822-aa67-ab8cd9d5349d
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b2141418-ddc7-4822-aa67-ab8cd9d5349d"}
```

## 30. DELETE /v1/accounts/me

```text
#30 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b7de292a-d936-48a5-a355-9c80d46a41db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7de292a-d936-48a5-a355-9c80d46a41db
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b7de292a-d936-48a5-a355-9c80d46a41db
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
correlation: qa-8a09c81c-fd32-439e-b617-872721e398ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a09c81c-fd32-439e-b617-872721e398ac
Content-Type: application/json

--- request body ---
{"handle":"qa-69cc0a09b874","password":"****"}

--- response: 401 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8a09c81c-fd32-439e-b617-872721e398ac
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8a09c81c-fd32-439e-b617-872721e398ac"}
```

## 32. DELETE /v1/accounts/me

```text
#32 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4870df0b-79f3-40b1-a240-83e566c40d78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4870df0b-79f3-40b1-a240-83e566c40d78
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4870df0b-79f3-40b1-a240-83e566c40d78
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
correlation: qa-9e25c6bc-b2a0-46c2-b081-602c98f8954b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e25c6bc-b2a0-46c2-b081-602c98f8954b
Content-Type: application/json

--- request body ---
{"handle":"qa-932ffd90b196","password":"****"}

--- response: 401 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9e25c6bc-b2a0-46c2-b081-602c98f8954b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9e25c6bc-b2a0-46c2-b081-602c98f8954b"}
```
