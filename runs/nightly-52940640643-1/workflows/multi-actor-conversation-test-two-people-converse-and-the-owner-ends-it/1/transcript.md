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
| 1 | `POST /v1/accounts` | 201 | 16 | `qa-c9199569-a4f0-4df8-9b7a-909291380997` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-f6f1ba43-5d21-4c3b-8b1a-bb4cb665531d` |
| 3 | `POST /v1/accounts` | 201 | 17 | `qa-6a18c03b-95e5-4d35-bb9d-944a7b0b0814` |
| 4 | `POST /v1/auth/token` | 200 | 10 | `qa-40cd7ec2-d1f7-4b28-9065-6cfc26295381` |
| 5 | `POST /v1/conversations` | 201 | 6 | `qa-86c6e663-fc0b-4b81-ae61-762a7e8051ad` |
| 6 | `POST /v1/auth/token` | 200 | 11 | `qa-95c87a12-d2dd-4ada-aa1a-43193e282d1e` |
| 7 | `GET /v1/conversations` | 200 | 14 | `qa-645ef156-b1cf-4088-946c-a0116f7a77ef` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 11 | `qa-b9b0519e-890e-402e-b99d-bfa4b7ec78ef` |
| 9 | `POST /v1/conversations/{id}/read` | 200 | 14 | `qa-c226fce8-dc5b-4641-81ef-5413b6e41aa8` |
| 10 | `GET /v1/conversations/{id}` | 200 | 10 | `qa-5a79fd58-dab2-47be-8414-0d3a62bb19bb` |
| 11 | `POST /v1/conversations/{id}/messages` | 201 | 9 | `qa-916c9736-bbf9-480a-963f-81ba66757861` |
| 12 | `POST /v1/conversations/{id}/messages` | 201 | 7 | `qa-63acbbe4-796e-45ca-9412-8c2da516e247` |
| 13 | `GET /v1/conversations/{id}` | 200 | 12 | `qa-cc27c7eb-115f-49a0-a818-ea2befe2cd21` |
| 14 | `GET /v1/conversations/{id}/messages` | 200 | 7 | `qa-2a568602-d60a-4a41-aafd-8d111c02ec68` |
| 15 | `GET /v1/credits/balance` | 200 | 16 | `qa-58cb54fc-2019-4a28-b6a2-b12ac30ffa4f` |
| 16 | `GET /v1/credits/balance` | 200 | 6 | `qa-99df6cce-c97e-4be4-b2ca-7e0cbf5c7de6` |
| 17 | `POST /v1/auth/token` | 200 | 10 | `qa-c53191d2-7d1a-4e43-a19a-11d36e11e41d` |
| 18 | `GET /v1/conversations/{id}` | 403 | 6 | `qa-95a1729c-1a23-41d3-a97a-dcb18171dd29` |
| 19 | `GET /v1/conversations/{id}/messages` | 403 | 8 | `qa-5d4b7ce6-54d2-4819-b45e-6893ca21f006` |
| 20 | `POST /v1/conversations/{id}/messages` | 403 | 14 | `qa-4e11b10e-2b78-4b32-9275-0b479892e610` |
| 21 | `GET /v1/conversations` | 200 | 6 | `qa-b60c60f7-fdcc-48f9-bf69-1892f7a32fc5` |
| 22 | `GET /v1/credits/balance` | 200 | 4 | `qa-127f70dd-416b-457e-8b8a-077e39a50573` |
| 23 | `POST /v1/conversations/{id}/close` | 200 | 7 | `qa-1bc8d69c-6801-43ac-a061-c304f0296290` |
| 24 | `POST /v1/conversations/{id}/close` | 200 | 10 | `qa-28852741-87c8-423f-a700-e980c5adf701` |
| 25 | `GET /v1/conversations/{id}/messages` | 200 | 8 | `qa-80a801ad-a062-4ac5-8b7c-d6bb9c1b43bd` |
| 26 | `POST /v1/conversations/{id}/messages` | 409 | 12 | `qa-8e9ca646-3583-4fa0-8bb4-689c0f758bb0` |
| 27 | `GET /v1/credits/balance` | 200 | 6 | `qa-d8014958-92da-474f-a45f-eae5f2de6fd4` |
| 28 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-e2526250-33a7-43fc-9a52-862d682dc362` |
| 29 | `POST /v1/auth/token` | 401 | 6 | `qa-ae2a4958-ef9f-430f-8f85-e647068f1400` |
| 30 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-769229e9-a91b-48a5-9ff3-65150b2a73e6` |
| 31 | `POST /v1/auth/token` | 401 | 7 | `qa-30965a74-df07-4c4d-b129-4f6e07436cf0` |
| 32 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-8300fefc-5391-43c7-be5d-7a91d4f04b81` |
| 33 | `POST /v1/auth/token` | 401 | 6 | `qa-86e27e7f-edd0-4b66-bf61-49d1d1d05c52` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c9199569-a4f0-4df8-9b7a-909291380997

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9199569-a4f0-4df8-9b7a-909291380997
Content-Type: application/json

--- request body ---
{"handle":"qa-3964f701d58a","displayName":"QA 3964f701d58a","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9199569-a4f0-4df8-9b7a-909291380997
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
Location: /v1/accounts/qa-3964f701d58a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_511007e6-bec2-4531-a56d-c76c6760674a","handle":"qa-3964f701d58a","displayName":"QA 3964f701d58a","region":"eu","role":"user","createdAt":"2026-12-31T09:35:32.081918455Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f6f1ba43-5d21-4c3b-8b1a-bb4cb665531d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6f1ba43-5d21-4c3b-8b1a-bb4cb665531d
Content-Type: application/json

--- request body ---
{"handle":"qa-11ac7b4fc661","displayName":"QA 11ac7b4fc661","password":"****","region":"us"}

--- response: 201 in 22 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6f1ba43-5d21-4c3b-8b1a-bb4cb665531d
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
Location: /v1/accounts/qa-11ac7b4fc661
X-Served-Region: us
Content-Length: 181

{"id":"acc_a74027e9-143b-4e89-b048-dc678b697589","handle":"qa-11ac7b4fc661","displayName":"QA 11ac7b4fc661","region":"us","role":"user","createdAt":"2026-12-31T09:35:32.107599877Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-6a18c03b-95e5-4d35-bb9d-944a7b0b0814

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a18c03b-95e5-4d35-bb9d-944a7b0b0814
Content-Type: application/json

--- request body ---
{"handle":"qa-a8aaa7d959ed","displayName":"QA a8aaa7d959ed","password":"****","region":"in"}

--- response: 201 in 17 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a18c03b-95e5-4d35-bb9d-944a7b0b0814
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 9
Location: /v1/accounts/qa-a8aaa7d959ed
X-Served-Region: in
Content-Length: 181

{"id":"acc_88a39f8c-1114-48a2-9943-bcc25534493a","handle":"qa-a8aaa7d959ed","displayName":"QA a8aaa7d959ed","region":"in","role":"user","createdAt":"2026-12-31T09:35:32.141224161Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-40cd7ec2-d1f7-4b28-9065-6cfc26295381

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40cd7ec2-d1f7-4b28-9065-6cfc26295381
Content-Type: application/json

--- request body ---
{"handle":"qa-3964f701d58a","password":"****"}

--- response: 200 in 10 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-40cd7ec2-d1f7-4b28-9065-6cfc26295381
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_511007e6-bec2-4531-a56d-c76c6760674a"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-86c6e663-fc0b-4b81-ae61-762a7e8051ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86c6e663-fc0b-4b81-ae61-762a7e8051ad
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-11ac7b4fc661","subject":"Project kickoff","message":"Hi Ben, got a minute?"}

--- response: 201 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-86c6e663-fc0b-4b81-ae61-762a7e8051ad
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
Location: /v1/conversations/cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd
X-Data-Region: us
Content-Length: 238

{"id":"cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd","subject":"Project kickoff","status":"open","region":"us","participants":["qa-3964f701d58a","qa-11ac7b4fc661"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:32.174035257Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-95c87a12-d2dd-4ada-aa1a-43193e282d1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95c87a12-d2dd-4ada-aa1a-43193e282d1e
Content-Type: application/json

--- request body ---
{"handle":"qa-11ac7b4fc661","password":"****"}

--- response: 200 in 11 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-95c87a12-d2dd-4ada-aa1a-43193e282d1e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a74027e9-143b-4e89-b048-dc678b697589"}
```

## 7. GET /v1/conversations

```text
#7 GET http://localhost:7070/v1/conversations
correlation: qa-645ef156-b1cf-4088-946c-a0116f7a77ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-645ef156-b1cf-4088-946c-a0116f7a77ef
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-645ef156-b1cf-4088-946c-a0116f7a77ef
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

{"items":[{"id":"cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd","subject":"Project kickoff","status":"open","region":"us","participants":["qa-3964f701d58a","qa-11ac7b4fc661"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-31T09:35:32.174035257Z"}],"total":1}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd/messages
correlation: qa-b9b0519e-890e-402e-b99d-bfa4b7ec78ef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9b0519e-890e-402e-b99d-bfa4b7ec78ef
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9b0519e-890e-402e-b99d-bfa4b7ec78ef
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

{"items":[{"id":"msg_44a600b5-775f-49e9-85b4-8c41f5cfa2ba","conversationId":"cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd","sender":"qa-3964f701d58a","body":"Hi Ben, got a minute?","createdAt":"2026-12-31T09:35:32.174065134Z"}],"total":1}
```

## 9. POST /v1/conversations/{id}/read

```text
#9 POST http://localhost:7070/v1/conversations/cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd/read
correlation: qa-c226fce8-dc5b-4641-81ef-5413b6e41aa8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c226fce8-dc5b-4641-81ef-5413b6e41aa8
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-c226fce8-dc5b-4641-81ef-5413b6e41aa8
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

{"conversationId":"cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd","unreadCount":0}
```

## 10. GET /v1/conversations/{id}

```text
#10 GET http://localhost:7070/v1/conversations/cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd
correlation: qa-5a79fd58-dab2-47be-8414-0d3a62bb19bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a79fd58-dab2-47be-8414-0d3a62bb19bb
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a79fd58-dab2-47be-8414-0d3a62bb19bb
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

{"id":"cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd","subject":"Project kickoff","status":"open","region":"us","participants":["qa-3964f701d58a","qa-11ac7b4fc661"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:32.174035257Z"}
```

## 11. POST /v1/conversations/{id}/messages

```text
#11 POST http://localhost:7070/v1/conversations/cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd/messages
correlation: qa-916c9736-bbf9-480a-963f-81ba66757861

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-916c9736-bbf9-480a-963f-81ba66757861
Content-Type: application/json

--- request body ---
{"body":"Sure, now works"}

--- response: 201 in 9 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-916c9736-bbf9-480a-963f-81ba66757861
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

{"id":"msg_443e34da-6c9b-43e1-b5bb-6d43c5a14e46","conversationId":"cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd","sender":"qa-11ac7b4fc661","body":"Sure, now works","createdAt":"2026-12-31T09:35:32.314207805Z"}
```

## 12. POST /v1/conversations/{id}/messages

```text
#12 POST http://localhost:7070/v1/conversations/cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd/messages
correlation: qa-63acbbe4-796e-45ca-9412-8c2da516e247

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63acbbe4-796e-45ca-9412-8c2da516e247
Content-Type: application/json

--- request body ---
{"body":"Calling you"}

--- response: 201 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-63acbbe4-796e-45ca-9412-8c2da516e247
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

{"id":"msg_bb4d7b6c-6da8-454f-95ab-a737272ff3e6","conversationId":"cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd","sender":"qa-11ac7b4fc661","body":"Calling you","createdAt":"2026-12-31T09:35:32.332658193Z"}
```

## 13. GET /v1/conversations/{id}

```text
#13 GET http://localhost:7070/v1/conversations/cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd
correlation: qa-cc27c7eb-115f-49a0-a818-ea2befe2cd21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc27c7eb-115f-49a0-a818-ea2befe2cd21
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc27c7eb-115f-49a0-a818-ea2befe2cd21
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

{"id":"cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd","subject":"Project kickoff","status":"open","region":"us","participants":["qa-3964f701d58a","qa-11ac7b4fc661"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-31T09:35:32.174035257Z"}
```

## 14. GET /v1/conversations/{id}/messages

```text
#14 GET http://localhost:7070/v1/conversations/cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd/messages
correlation: qa-2a568602-d60a-4a41-aafd-8d111c02ec68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a568602-d60a-4a41-aafd-8d111c02ec68
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a568602-d60a-4a41-aafd-8d111c02ec68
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

{"items":[{"id":"msg_44a600b5-775f-49e9-85b4-8c41f5cfa2ba","conversationId":"cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd","sender":"qa-3964f701d58a","body":"Hi Ben, got a minute?","createdAt":"2026-12-31T09:35:32.174065134Z"},{"id":"msg_443e34da-6c9b-43e1-b5bb-6d43c5a14e46","conversationId":"cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd","sender":"qa-11ac7b4fc661","body":"Sure, now works","createdAt":"2026-12-31T09:35:32.314207805Z"},{"id":"msg_bb4d7b6c-6da8-454f-95ab-a737272ff3e6","conversationId":"cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd","sender":"qa-11ac7b4fc661","body":"Calling you","createdAt":"2026-12-31T09:35:32.332658193Z"}],"total":3}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-58cb54fc-2019-4a28-b6a2-b12ac30ffa4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58cb54fc-2019-4a28-b6a2-b12ac30ffa4f
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-58cb54fc-2019-4a28-b6a2-b12ac30ffa4f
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

{"balance":4,"currency":"credits","accountId":"acc_511007e6-bec2-4531-a56d-c76c6760674a"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-99df6cce-c97e-4be4-b2ca-7e0cbf5c7de6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99df6cce-c97e-4be4-b2ca-7e0cbf5c7de6
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-99df6cce-c97e-4be4-b2ca-7e0cbf5c7de6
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

{"balance":3,"currency":"credits","accountId":"acc_a74027e9-143b-4e89-b048-dc678b697589"}
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-c53191d2-7d1a-4e43-a19a-11d36e11e41d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c53191d2-7d1a-4e43-a19a-11d36e11e41d
Content-Type: application/json

--- request body ---
{"handle":"qa-a8aaa7d959ed","password":"****"}

--- response: 200 in 10 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-c53191d2-7d1a-4e43-a19a-11d36e11e41d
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_88a39f8c-1114-48a2-9943-bcc25534493a"}
```

## 18. GET /v1/conversations/{id}

```text
#18 GET http://localhost:7070/v1/conversations/cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd
correlation: qa-95a1729c-1a23-41d3-a97a-dcb18171dd29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95a1729c-1a23-41d3-a97a-dcb18171dd29
Content-Type: application/json

--- response: 403 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-95a1729c-1a23-41d3-a97a-dcb18171dd29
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd","correlationId":"qa-95a1729c-1a23-41d3-a97a-dcb18171dd29"}
```

## 19. GET /v1/conversations/{id}/messages

```text
#19 GET http://localhost:7070/v1/conversations/cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd/messages
correlation: qa-5d4b7ce6-54d2-4819-b45e-6893ca21f006

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5d4b7ce6-54d2-4819-b45e-6893ca21f006
Content-Type: application/json

--- response: 403 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5d4b7ce6-54d2-4819-b45e-6893ca21f006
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd/messages","correlationId":"qa-5d4b7ce6-54d2-4819-b45e-6893ca21f006"}
```

## 20. POST /v1/conversations/{id}/messages

```text
#20 POST http://localhost:7070/v1/conversations/cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd/messages
correlation: qa-4e11b10e-2b78-4b32-9275-0b479892e610

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e11b10e-2b78-4b32-9275-0b479892e610
Content-Type: application/json

--- request body ---
{"body":"Hello?"}

--- response: 403 in 14 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4e11b10e-2b78-4b32-9275-0b479892e610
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd/messages","correlationId":"qa-4e11b10e-2b78-4b32-9275-0b479892e610"}
```

## 21. GET /v1/conversations

```text
#21 GET http://localhost:7070/v1/conversations
correlation: qa-b60c60f7-fdcc-48f9-bf69-1892f7a32fc5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b60c60f7-fdcc-48f9-bf69-1892f7a32fc5
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-b60c60f7-fdcc-48f9-bf69-1892f7a32fc5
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
correlation: qa-127f70dd-416b-457e-8b8a-077e39a50573

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-127f70dd-416b-457e-8b8a-077e39a50573
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-127f70dd-416b-457e-8b8a-077e39a50573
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

{"balance":5,"currency":"credits","accountId":"acc_88a39f8c-1114-48a2-9943-bcc25534493a"}
```

## 23. POST /v1/conversations/{id}/close

```text
#23 POST http://localhost:7070/v1/conversations/cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd/close
correlation: qa-1bc8d69c-6801-43ac-a061-c304f0296290

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1bc8d69c-6801-43ac-a061-c304f0296290
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-1bc8d69c-6801-43ac-a061-c304f0296290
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

{"id":"cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-3964f701d58a","qa-11ac7b4fc661"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-31T09:35:32.174035257Z","closedAt":"2026-12-31T09:35:32.977637762Z"}
```

## 24. POST /v1/conversations/{id}/close

```text
#24 POST http://localhost:7070/v1/conversations/cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd/close
correlation: qa-28852741-87c8-423f-a700-e980c5adf701

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28852741-87c8-423f-a700-e980c5adf701
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-28852741-87c8-423f-a700-e980c5adf701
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

{"id":"cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-3964f701d58a","qa-11ac7b4fc661"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-31T09:35:32.174035257Z","closedAt":"2026-12-31T09:35:32.977637762Z"}
```

## 25. GET /v1/conversations/{id}/messages

```text
#25 GET http://localhost:7070/v1/conversations/cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd/messages
correlation: qa-80a801ad-a062-4ac5-8b7c-d6bb9c1b43bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-80a801ad-a062-4ac5-8b7c-d6bb9c1b43bd
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-80a801ad-a062-4ac5-8b7c-d6bb9c1b43bd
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

{"items":[{"id":"msg_44a600b5-775f-49e9-85b4-8c41f5cfa2ba","conversationId":"cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd","sender":"qa-3964f701d58a","body":"Hi Ben, got a minute?","createdAt":"2026-12-31T09:35:32.174065134Z"},{"id":"msg_443e34da-6c9b-43e1-b5bb-6d43c5a14e46","conversationId":"cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd","sender":"qa-11ac7b4fc661","body":"Sure, now works","createdAt":"2026-12-31T09:35:32.314207805Z"},{"id":"msg_bb4d7b6c-6da8-454f-95ab-a737272ff3e6","conversationId":"cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd","sender":"qa-11ac7b4fc661","body":"Calling you","createdAt":"2026-12-31T09:35:32.332658193Z"}],"total":3}
```

## 26. POST /v1/conversations/{id}/messages

```text
#26 POST http://localhost:7070/v1/conversations/cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd/messages
correlation: qa-8e9ca646-3583-4fa0-8bb4-689c0f758bb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e9ca646-3583-4fa0-8bb4-689c0f758bb0
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 12 ms ---
Date: Thu, 31 Dec 2026 09:35:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8e9ca646-3583-4fa0-8bb4-689c0f758bb0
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_3366f9b3-24f6-42e9-8b38-08856449f7fd/messages","correlationId":"qa-8e9ca646-3583-4fa0-8bb4-689c0f758bb0"}
```

## 27. GET /v1/credits/balance

```text
#27 GET http://localhost:7070/v1/credits/balance
correlation: qa-d8014958-92da-474f-a45f-eae5f2de6fd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8014958-92da-474f-a45f-eae5f2de6fd4
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-d8014958-92da-474f-a45f-eae5f2de6fd4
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

{"balance":3,"currency":"credits","accountId":"acc_a74027e9-143b-4e89-b048-dc678b697589"}
```

## 28. DELETE /v1/accounts/me

```text
#28 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e2526250-33a7-43fc-9a52-862d682dc362

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e2526250-33a7-43fc-9a52-862d682dc362
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e2526250-33a7-43fc-9a52-862d682dc362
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
correlation: qa-ae2a4958-ef9f-430f-8f85-e647068f1400

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae2a4958-ef9f-430f-8f85-e647068f1400
Content-Type: application/json

--- request body ---
{"handle":"qa-a8aaa7d959ed","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ae2a4958-ef9f-430f-8f85-e647068f1400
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ae2a4958-ef9f-430f-8f85-e647068f1400"}
```

## 30. DELETE /v1/accounts/me

```text
#30 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-769229e9-a91b-48a5-9ff3-65150b2a73e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-769229e9-a91b-48a5-9ff3-65150b2a73e6
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-769229e9-a91b-48a5-9ff3-65150b2a73e6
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
correlation: qa-30965a74-df07-4c4d-b129-4f6e07436cf0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30965a74-df07-4c4d-b129-4f6e07436cf0
Content-Type: application/json

--- request body ---
{"handle":"qa-11ac7b4fc661","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 31 Dec 2026 09:35:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-30965a74-df07-4c4d-b129-4f6e07436cf0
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-30965a74-df07-4c4d-b129-4f6e07436cf0"}
```

## 32. DELETE /v1/accounts/me

```text
#32 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8300fefc-5391-43c7-be5d-7a91d4f04b81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8300fefc-5391-43c7-be5d-7a91d4f04b81
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8300fefc-5391-43c7-be5d-7a91d4f04b81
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
correlation: qa-86e27e7f-edd0-4b66-bf61-49d1d1d05c52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86e27e7f-edd0-4b66-bf61-49d1d1d05c52
Content-Type: application/json

--- request body ---
{"handle":"qa-3964f701d58a","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 31 Dec 2026 09:35:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-86e27e7f-edd0-4b66-bf61-49d1d1d05c52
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-86e27e7f-edd0-4b66-bf61-49d1d1d05c52"}
```
