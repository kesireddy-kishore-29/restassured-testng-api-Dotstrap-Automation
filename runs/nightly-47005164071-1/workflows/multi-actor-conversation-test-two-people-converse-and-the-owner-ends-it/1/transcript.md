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
| 1 | `POST /v1/accounts` | 201 | 351 | `qa-7cd8f75e-cf4e-462a-be1c-eba0ada7897e` |
| 2 | `POST /v1/accounts` | 201 | 34 | `qa-9b5c1760-b8fb-4c0f-93ef-985c4ad6dae7` |
| 3 | `POST /v1/accounts` | 201 | 32 | `qa-38943a39-08a5-43d4-b09b-14d951c8a39c` |
| 4 | `POST /v1/auth/token` | 200 | 35 | `qa-5679376d-03f3-435b-9f67-4d5930867783` |
| 5 | `POST /v1/conversations` | 201 | 23 | `qa-de54a21c-69bf-45cf-8f1f-5aa9171bc290` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-8692ea1c-67c0-438c-b56d-c3b61c8a3d69` |
| 7 | `GET /v1/conversations` | 200 | 38 | `qa-20773318-e9f0-486b-b101-2cca814efb39` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 25 | `qa-7b565e07-c500-4012-93af-244100b63e42` |
| 9 | `POST /v1/conversations/{id}/read` | 200 | 36 | `qa-cb50178f-fbba-402e-b07a-767a597a089f` |
| 10 | `GET /v1/conversations/{id}` | 200 | 11 | `qa-8de0fa32-6a1b-4cd2-a854-4a3be0236b02` |
| 11 | `POST /v1/conversations/{id}/messages` | 201 | 42 | `qa-c4d6a7d1-812a-4e90-a0cc-9e5c8aad1b50` |
| 12 | `POST /v1/conversations/{id}/messages` | 201 | 15 | `qa-a2f28764-7866-408b-a401-5831ce733e6f` |
| 13 | `GET /v1/conversations/{id}` | 200 | 14 | `qa-4ce7adae-7cdf-4228-92a8-6ad4d1f9ae7f` |
| 14 | `GET /v1/conversations/{id}/messages` | 200 | 15 | `qa-4db4becf-0577-4cfb-8ece-be502852e75f` |
| 15 | `GET /v1/credits/balance` | 200 | 12 | `qa-21d75e59-f118-4e84-8ec5-224a8b3d36b9` |
| 16 | `GET /v1/credits/balance` | 200 | 8 | `qa-50531bd1-d428-407d-a26b-c15dc4db0f83` |
| 17 | `POST /v1/auth/token` | 200 | 12 | `qa-b077a6bf-1b1e-45ac-a882-a84ad7de4897` |
| 18 | `GET /v1/conversations/{id}` | 403 | 11 | `qa-aff6088c-30ed-4c9d-a5a5-247b6555e92b` |
| 19 | `GET /v1/conversations/{id}/messages` | 403 | 7 | `qa-3835809d-29d8-4ad8-930b-9699b4aa5543` |
| 20 | `POST /v1/conversations/{id}/messages` | 403 | 6 | `qa-6354ab85-c72c-4dd0-a1e9-65a0b1bf7f60` |
| 21 | `GET /v1/conversations` | 200 | 5 | `qa-e6058a1f-9d3a-402e-8937-f412bbbcbf52` |
| 22 | `GET /v1/credits/balance` | 200 | 5 | `qa-237fe507-13ff-4695-89a9-a98413edf7d5` |
| 23 | `POST /v1/conversations/{id}/close` | 200 | 7 | `qa-5f6f6236-1e91-49a6-97a7-20e7e7ab6d8f` |
| 24 | `POST /v1/conversations/{id}/close` | 200 | 7 | `qa-1d27e198-ed45-4548-a7ae-29bbf77e3b58` |
| 25 | `GET /v1/conversations/{id}/messages` | 200 | 6 | `qa-159a5073-5f4c-4c88-870c-fb66b84db7bf` |
| 26 | `POST /v1/conversations/{id}/messages` | 409 | 7 | `qa-18857f45-7c71-45f9-8ef4-e3dc7ebf0f90` |
| 27 | `GET /v1/credits/balance` | 200 | 6 | `qa-5bbe447b-42f6-4e73-b623-5b1cb52c29f7` |
| 28 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-22a76dc4-954c-4a4e-8fa3-210e96ca5c70` |
| 29 | `POST /v1/auth/token` | 401 | 7 | `qa-0db7a659-bb78-44da-9370-ea42d2caed29` |
| 30 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-9a4ec0a5-9637-4845-88a0-3843321d9083` |
| 31 | `POST /v1/auth/token` | 401 | 6 | `qa-ad7c81f6-ba5e-4d7e-b973-b7c27548ea79` |
| 32 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-d36b3a16-a005-4e58-a1e3-7143887e0046` |
| 33 | `POST /v1/auth/token` | 401 | 7 | `qa-3d9e06a1-db7d-4285-93d1-2f4c10998a01` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7cd8f75e-cf4e-462a-be1c-eba0ada7897e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7cd8f75e-cf4e-462a-be1c-eba0ada7897e
Content-Type: application/json

--- request body ---
{"handle":"qa-2469ffc17642","displayName":"QA 2469ffc17642","password":"****","region":"eu"}

--- response: 201 in 351 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-7cd8f75e-cf4e-462a-be1c-eba0ada7897e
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
Location: /v1/accounts/qa-2469ffc17642
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e0e6eb22-5c90-4278-ad4a-36e2e1346e47","handle":"qa-2469ffc17642","displayName":"QA 2469ffc17642","region":"eu","role":"user","createdAt":"2026-12-03T00:40:39.043086862Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9b5c1760-b8fb-4c0f-93ef-985c4ad6dae7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b5c1760-b8fb-4c0f-93ef-985c4ad6dae7
Content-Type: application/json

--- request body ---
{"handle":"qa-0c14cf017da7","displayName":"QA 0c14cf017da7","password":"****","region":"us"}

--- response: 201 in 34 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b5c1760-b8fb-4c0f-93ef-985c4ad6dae7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Location: /v1/accounts/qa-0c14cf017da7
X-Served-Region: us
Content-Length: 181

{"id":"acc_1b38b96b-e787-4b4f-93ed-b5029da85624","handle":"qa-0c14cf017da7","displayName":"QA 0c14cf017da7","region":"us","role":"user","createdAt":"2026-12-03T00:40:39.356094033Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-38943a39-08a5-43d4-b09b-14d951c8a39c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38943a39-08a5-43d4-b09b-14d951c8a39c
Content-Type: application/json

--- request body ---
{"handle":"qa-608e2f3e9d70","displayName":"QA 608e2f3e9d70","password":"****","region":"in"}

--- response: 201 in 32 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-38943a39-08a5-43d4-b09b-14d951c8a39c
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
Location: /v1/accounts/qa-608e2f3e9d70
X-Served-Region: in
Content-Length: 181

{"id":"acc_0fbc9830-3c4e-409d-a858-227824a97a05","handle":"qa-608e2f3e9d70","displayName":"QA 608e2f3e9d70","region":"in","role":"user","createdAt":"2026-12-03T00:40:39.422118890Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-5679376d-03f3-435b-9f67-4d5930867783

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5679376d-03f3-435b-9f67-4d5930867783
Content-Type: application/json

--- request body ---
{"handle":"qa-2469ffc17642","password":"****"}

--- response: 200 in 35 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-5679376d-03f3-435b-9f67-4d5930867783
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e0e6eb22-5c90-4278-ad4a-36e2e1346e47"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-de54a21c-69bf-45cf-8f1f-5aa9171bc290

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de54a21c-69bf-45cf-8f1f-5aa9171bc290
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0c14cf017da7","subject":"Project kickoff","message":"Hi Ben, got a minute?"}

--- response: 201 in 23 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-de54a21c-69bf-45cf-8f1f-5aa9171bc290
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
Location: /v1/conversations/cnv_f17f9704-793a-4d8c-b11b-93348dc565ba
X-Data-Region: us
Content-Length: 238

{"id":"cnv_f17f9704-793a-4d8c-b11b-93348dc565ba","subject":"Project kickoff","status":"open","region":"us","participants":["qa-2469ffc17642","qa-0c14cf017da7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:39.534415495Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-8692ea1c-67c0-438c-b56d-c3b61c8a3d69

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8692ea1c-67c0-438c-b56d-c3b61c8a3d69
Content-Type: application/json

--- request body ---
{"handle":"qa-0c14cf017da7","password":"****"}

--- response: 200 in 27 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-8692ea1c-67c0-438c-b56d-c3b61c8a3d69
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1b38b96b-e787-4b4f-93ed-b5029da85624"}
```

## 7. GET /v1/conversations

```text
#7 GET http://localhost:7070/v1/conversations
correlation: qa-20773318-e9f0-486b-b101-2cca814efb39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20773318-e9f0-486b-b101-2cca814efb39
Content-Type: application/json

--- response: 200 in 38 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-20773318-e9f0-486b-b101-2cca814efb39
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

{"items":[{"id":"cnv_f17f9704-793a-4d8c-b11b-93348dc565ba","subject":"Project kickoff","status":"open","region":"us","participants":["qa-2469ffc17642","qa-0c14cf017da7"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-03T00:40:39.534415495Z"}],"total":1}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_f17f9704-793a-4d8c-b11b-93348dc565ba/messages
correlation: qa-7b565e07-c500-4012-93af-244100b63e42

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b565e07-c500-4012-93af-244100b63e42
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b565e07-c500-4012-93af-244100b63e42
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

{"items":[{"id":"msg_2f5b7ee1-cd55-4e01-a8b0-b76a82777168","conversationId":"cnv_f17f9704-793a-4d8c-b11b-93348dc565ba","sender":"qa-2469ffc17642","body":"Hi Ben, got a minute?","createdAt":"2026-12-03T00:40:39.534425349Z"}],"total":1}
```

## 9. POST /v1/conversations/{id}/read

```text
#9 POST http://localhost:7070/v1/conversations/cnv_f17f9704-793a-4d8c-b11b-93348dc565ba/read
correlation: qa-cb50178f-fbba-402e-b07a-767a597a089f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb50178f-fbba-402e-b07a-767a597a089f
Content-Type: application/json

--- response: 200 in 36 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb50178f-fbba-402e-b07a-767a597a089f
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

{"conversationId":"cnv_f17f9704-793a-4d8c-b11b-93348dc565ba","unreadCount":0}
```

## 10. GET /v1/conversations/{id}

```text
#10 GET http://localhost:7070/v1/conversations/cnv_f17f9704-793a-4d8c-b11b-93348dc565ba
correlation: qa-8de0fa32-6a1b-4cd2-a854-4a3be0236b02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8de0fa32-6a1b-4cd2-a854-4a3be0236b02
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-8de0fa32-6a1b-4cd2-a854-4a3be0236b02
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

{"id":"cnv_f17f9704-793a-4d8c-b11b-93348dc565ba","subject":"Project kickoff","status":"open","region":"us","participants":["qa-2469ffc17642","qa-0c14cf017da7"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:39.534415495Z"}
```

## 11. POST /v1/conversations/{id}/messages

```text
#11 POST http://localhost:7070/v1/conversations/cnv_f17f9704-793a-4d8c-b11b-93348dc565ba/messages
correlation: qa-c4d6a7d1-812a-4e90-a0cc-9e5c8aad1b50

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4d6a7d1-812a-4e90-a0cc-9e5c8aad1b50
Content-Type: application/json

--- request body ---
{"body":"Sure, now works"}

--- response: 201 in 42 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-c4d6a7d1-812a-4e90-a0cc-9e5c8aad1b50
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

{"id":"msg_d1c77ea4-dddb-4d6b-b94b-7e8b0e501396","conversationId":"cnv_f17f9704-793a-4d8c-b11b-93348dc565ba","sender":"qa-0c14cf017da7","body":"Sure, now works","createdAt":"2026-12-03T00:40:40.082651922Z"}
```

## 12. POST /v1/conversations/{id}/messages

```text
#12 POST http://localhost:7070/v1/conversations/cnv_f17f9704-793a-4d8c-b11b-93348dc565ba/messages
correlation: qa-a2f28764-7866-408b-a401-5831ce733e6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2f28764-7866-408b-a401-5831ce733e6f
Content-Type: application/json

--- request body ---
{"body":"Calling you"}

--- response: 201 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2f28764-7866-408b-a401-5831ce733e6f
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

{"id":"msg_68b3b9cf-ed10-4fe8-925e-6cba5dc15d79","conversationId":"cnv_f17f9704-793a-4d8c-b11b-93348dc565ba","sender":"qa-0c14cf017da7","body":"Calling you","createdAt":"2026-12-03T00:40:40.141527668Z"}
```

## 13. GET /v1/conversations/{id}

```text
#13 GET http://localhost:7070/v1/conversations/cnv_f17f9704-793a-4d8c-b11b-93348dc565ba
correlation: qa-4ce7adae-7cdf-4228-92a8-6ad4d1f9ae7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ce7adae-7cdf-4228-92a8-6ad4d1f9ae7f
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ce7adae-7cdf-4228-92a8-6ad4d1f9ae7f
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

{"id":"cnv_f17f9704-793a-4d8c-b11b-93348dc565ba","subject":"Project kickoff","status":"open","region":"us","participants":["qa-2469ffc17642","qa-0c14cf017da7"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-03T00:40:39.534415495Z"}
```

## 14. GET /v1/conversations/{id}/messages

```text
#14 GET http://localhost:7070/v1/conversations/cnv_f17f9704-793a-4d8c-b11b-93348dc565ba/messages
correlation: qa-4db4becf-0577-4cfb-8ece-be502852e75f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4db4becf-0577-4cfb-8ece-be502852e75f
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-4db4becf-0577-4cfb-8ece-be502852e75f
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

{"items":[{"id":"msg_2f5b7ee1-cd55-4e01-a8b0-b76a82777168","conversationId":"cnv_f17f9704-793a-4d8c-b11b-93348dc565ba","sender":"qa-2469ffc17642","body":"Hi Ben, got a minute?","createdAt":"2026-12-03T00:40:39.534425349Z"},{"id":"msg_d1c77ea4-dddb-4d6b-b94b-7e8b0e501396","conversationId":"cnv_f17f9704-793a-4d8c-b11b-93348dc565ba","sender":"qa-0c14cf017da7","body":"Sure, now works","createdAt":"2026-12-03T00:40:40.082651922Z"},{"id":"msg_68b3b9cf-ed10-4fe8-925e-6cba5dc15d79","conversationId":"cnv_f17f9704-793a-4d8c-b11b-93348dc565ba","sender":"qa-0c14cf017da7","body":"Calling you","createdAt":"2026-12-03T00:40:40.141527668Z"}],"total":3}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-21d75e59-f118-4e84-8ec5-224a8b3d36b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21d75e59-f118-4e84-8ec5-224a8b3d36b9
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-21d75e59-f118-4e84-8ec5-224a8b3d36b9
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

{"balance":4,"currency":"credits","accountId":"acc_e0e6eb22-5c90-4278-ad4a-36e2e1346e47"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-50531bd1-d428-407d-a26b-c15dc4db0f83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50531bd1-d428-407d-a26b-c15dc4db0f83
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-50531bd1-d428-407d-a26b-c15dc4db0f83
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

{"balance":3,"currency":"credits","accountId":"acc_1b38b96b-e787-4b4f-93ed-b5029da85624"}
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-b077a6bf-1b1e-45ac-a882-a84ad7de4897

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b077a6bf-1b1e-45ac-a882-a84ad7de4897
Content-Type: application/json

--- request body ---
{"handle":"qa-608e2f3e9d70","password":"****"}

--- response: 200 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-b077a6bf-1b1e-45ac-a882-a84ad7de4897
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0fbc9830-3c4e-409d-a858-227824a97a05"}
```

## 18. GET /v1/conversations/{id}

```text
#18 GET http://localhost:7070/v1/conversations/cnv_f17f9704-793a-4d8c-b11b-93348dc565ba
correlation: qa-aff6088c-30ed-4c9d-a5a5-247b6555e92b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aff6088c-30ed-4c9d-a5a5-247b6555e92b
Content-Type: application/json

--- response: 403 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aff6088c-30ed-4c9d-a5a5-247b6555e92b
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_f17f9704-793a-4d8c-b11b-93348dc565ba","correlationId":"qa-aff6088c-30ed-4c9d-a5a5-247b6555e92b"}
```

## 19. GET /v1/conversations/{id}/messages

```text
#19 GET http://localhost:7070/v1/conversations/cnv_f17f9704-793a-4d8c-b11b-93348dc565ba/messages
correlation: qa-3835809d-29d8-4ad8-930b-9699b4aa5543

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3835809d-29d8-4ad8-930b-9699b4aa5543
Content-Type: application/json

--- response: 403 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3835809d-29d8-4ad8-930b-9699b4aa5543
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_f17f9704-793a-4d8c-b11b-93348dc565ba/messages","correlationId":"qa-3835809d-29d8-4ad8-930b-9699b4aa5543"}
```

## 20. POST /v1/conversations/{id}/messages

```text
#20 POST http://localhost:7070/v1/conversations/cnv_f17f9704-793a-4d8c-b11b-93348dc565ba/messages
correlation: qa-6354ab85-c72c-4dd0-a1e9-65a0b1bf7f60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6354ab85-c72c-4dd0-a1e9-65a0b1bf7f60
Content-Type: application/json

--- request body ---
{"body":"Hello?"}

--- response: 403 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6354ab85-c72c-4dd0-a1e9-65a0b1bf7f60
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_f17f9704-793a-4d8c-b11b-93348dc565ba/messages","correlationId":"qa-6354ab85-c72c-4dd0-a1e9-65a0b1bf7f60"}
```

## 21. GET /v1/conversations

```text
#21 GET http://localhost:7070/v1/conversations
correlation: qa-e6058a1f-9d3a-402e-8937-f412bbbcbf52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6058a1f-9d3a-402e-8937-f412bbbcbf52
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6058a1f-9d3a-402e-8937-f412bbbcbf52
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
correlation: qa-237fe507-13ff-4695-89a9-a98413edf7d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-237fe507-13ff-4695-89a9-a98413edf7d5
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-237fe507-13ff-4695-89a9-a98413edf7d5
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

{"balance":5,"currency":"credits","accountId":"acc_0fbc9830-3c4e-409d-a858-227824a97a05"}
```

## 23. POST /v1/conversations/{id}/close

```text
#23 POST http://localhost:7070/v1/conversations/cnv_f17f9704-793a-4d8c-b11b-93348dc565ba/close
correlation: qa-5f6f6236-1e91-49a6-97a7-20e7e7ab6d8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f6f6236-1e91-49a6-97a7-20e7e7ab6d8f
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f6f6236-1e91-49a6-97a7-20e7e7ab6d8f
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

{"id":"cnv_f17f9704-793a-4d8c-b11b-93348dc565ba","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-2469ffc17642","qa-0c14cf017da7"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-03T00:40:39.534415495Z","closedAt":"2026-12-03T00:40:40.603109699Z"}
```

## 24. POST /v1/conversations/{id}/close

```text
#24 POST http://localhost:7070/v1/conversations/cnv_f17f9704-793a-4d8c-b11b-93348dc565ba/close
correlation: qa-1d27e198-ed45-4548-a7ae-29bbf77e3b58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d27e198-ed45-4548-a7ae-29bbf77e3b58
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d27e198-ed45-4548-a7ae-29bbf77e3b58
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

{"id":"cnv_f17f9704-793a-4d8c-b11b-93348dc565ba","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-2469ffc17642","qa-0c14cf017da7"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-03T00:40:39.534415495Z","closedAt":"2026-12-03T00:40:40.603109699Z"}
```

## 25. GET /v1/conversations/{id}/messages

```text
#25 GET http://localhost:7070/v1/conversations/cnv_f17f9704-793a-4d8c-b11b-93348dc565ba/messages
correlation: qa-159a5073-5f4c-4c88-870c-fb66b84db7bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-159a5073-5f4c-4c88-870c-fb66b84db7bf
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-159a5073-5f4c-4c88-870c-fb66b84db7bf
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

{"items":[{"id":"msg_2f5b7ee1-cd55-4e01-a8b0-b76a82777168","conversationId":"cnv_f17f9704-793a-4d8c-b11b-93348dc565ba","sender":"qa-2469ffc17642","body":"Hi Ben, got a minute?","createdAt":"2026-12-03T00:40:39.534425349Z"},{"id":"msg_d1c77ea4-dddb-4d6b-b94b-7e8b0e501396","conversationId":"cnv_f17f9704-793a-4d8c-b11b-93348dc565ba","sender":"qa-0c14cf017da7","body":"Sure, now works","createdAt":"2026-12-03T00:40:40.082651922Z"},{"id":"msg_68b3b9cf-ed10-4fe8-925e-6cba5dc15d79","conversationId":"cnv_f17f9704-793a-4d8c-b11b-93348dc565ba","sender":"qa-0c14cf017da7","body":"Calling you","createdAt":"2026-12-03T00:40:40.141527668Z"}],"total":3}
```

## 26. POST /v1/conversations/{id}/messages

```text
#26 POST http://localhost:7070/v1/conversations/cnv_f17f9704-793a-4d8c-b11b-93348dc565ba/messages
correlation: qa-18857f45-7c71-45f9-8ef4-e3dc7ebf0f90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18857f45-7c71-45f9-8ef4-e3dc7ebf0f90
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-18857f45-7c71-45f9-8ef4-e3dc7ebf0f90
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_f17f9704-793a-4d8c-b11b-93348dc565ba/messages","correlationId":"qa-18857f45-7c71-45f9-8ef4-e3dc7ebf0f90"}
```

## 27. GET /v1/credits/balance

```text
#27 GET http://localhost:7070/v1/credits/balance
correlation: qa-5bbe447b-42f6-4e73-b623-5b1cb52c29f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bbe447b-42f6-4e73-b623-5b1cb52c29f7
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-5bbe447b-42f6-4e73-b623-5b1cb52c29f7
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

{"balance":3,"currency":"credits","accountId":"acc_1b38b96b-e787-4b4f-93ed-b5029da85624"}
```

## 28. DELETE /v1/accounts/me

```text
#28 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-22a76dc4-954c-4a4e-8fa3-210e96ca5c70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22a76dc4-954c-4a4e-8fa3-210e96ca5c70
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-22a76dc4-954c-4a4e-8fa3-210e96ca5c70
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
correlation: qa-0db7a659-bb78-44da-9370-ea42d2caed29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0db7a659-bb78-44da-9370-ea42d2caed29
Content-Type: application/json

--- request body ---
{"handle":"qa-608e2f3e9d70","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0db7a659-bb78-44da-9370-ea42d2caed29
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0db7a659-bb78-44da-9370-ea42d2caed29"}
```

## 30. DELETE /v1/accounts/me

```text
#30 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9a4ec0a5-9637-4845-88a0-3843321d9083

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a4ec0a5-9637-4845-88a0-3843321d9083
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9a4ec0a5-9637-4845-88a0-3843321d9083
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
correlation: qa-ad7c81f6-ba5e-4d7e-b973-b7c27548ea79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad7c81f6-ba5e-4d7e-b973-b7c27548ea79
Content-Type: application/json

--- request body ---
{"handle":"qa-0c14cf017da7","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ad7c81f6-ba5e-4d7e-b973-b7c27548ea79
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ad7c81f6-ba5e-4d7e-b973-b7c27548ea79"}
```

## 32. DELETE /v1/accounts/me

```text
#32 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d36b3a16-a005-4e58-a1e3-7143887e0046

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d36b3a16-a005-4e58-a1e3-7143887e0046
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d36b3a16-a005-4e58-a1e3-7143887e0046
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
correlation: qa-3d9e06a1-db7d-4285-93d1-2f4c10998a01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d9e06a1-db7d-4285-93d1-2f4c10998a01
Content-Type: application/json

--- request body ---
{"handle":"qa-2469ffc17642","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3d9e06a1-db7d-4285-93d1-2f4c10998a01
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3d9e06a1-db7d-4285-93d1-2f4c10998a01"}
```
