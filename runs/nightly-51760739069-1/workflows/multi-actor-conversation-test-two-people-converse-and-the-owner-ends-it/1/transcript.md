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
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-c58183c5-9e51-4741-884e-047c200bc649` |
| 2 | `POST /v1/accounts` | 201 | 13 | `qa-fba30df7-7a1b-4802-821e-b09fa118a21e` |
| 3 | `POST /v1/accounts` | 201 | 12 | `qa-3b3d88c3-4213-4798-924f-154da3d3c68f` |
| 4 | `POST /v1/auth/token` | 200 | 18 | `qa-04fd98c0-8fb5-4f86-a2c2-472d0244ebcc` |
| 5 | `POST /v1/conversations` | 201 | 16 | `qa-7fef322d-de27-4c33-bab7-5927b0f4d8eb` |
| 6 | `POST /v1/auth/token` | 200 | 13 | `qa-4f783810-ec81-415b-83bf-0aaa523f80fb` |
| 7 | `GET /v1/conversations` | 200 | 17 | `qa-e7014b43-5893-485c-a687-daf2a5e9b381` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 19 | `qa-2c8128f7-3bfe-42f4-a5d2-618e347ce6b0` |
| 9 | `POST /v1/conversations/{id}/read` | 200 | 13 | `qa-47bfd238-3c63-41f1-b87f-5ac7418f22ee` |
| 10 | `GET /v1/conversations/{id}` | 200 | 6 | `qa-ba7394be-323d-4aa0-b193-72e97be21c0c` |
| 11 | `POST /v1/conversations/{id}/messages` | 201 | 5 | `qa-34fb86b9-e887-4176-ab1d-2ca12161436d` |
| 12 | `POST /v1/conversations/{id}/messages` | 201 | 6 | `qa-5c632b0c-541f-4a74-80cb-59757a38220e` |
| 13 | `GET /v1/conversations/{id}` | 200 | 4 | `qa-3f8d2acb-6aac-4d33-a6c1-be17dafc0177` |
| 14 | `GET /v1/conversations/{id}/messages` | 200 | 7 | `qa-d3337b0a-e421-483e-95f6-214066cb66eb` |
| 15 | `GET /v1/credits/balance` | 200 | 4 | `qa-1955c768-9b5c-4cf8-986d-d7173ae06183` |
| 16 | `GET /v1/credits/balance` | 200 | 4 | `qa-5766f414-f87d-4627-872b-9e171cc0c3c6` |
| 17 | `POST /v1/auth/token` | 200 | 9 | `qa-396ec648-1908-43d7-8cc5-7cfb85c181d5` |
| 18 | `GET /v1/conversations/{id}` | 403 | 7 | `qa-79e42dcf-d7b7-4671-b98a-d3cf9dc2cf45` |
| 19 | `GET /v1/conversations/{id}/messages` | 403 | 8 | `qa-a3546a90-d23c-4963-8263-6608c7450d16` |
| 20 | `POST /v1/conversations/{id}/messages` | 403 | 6 | `qa-91f65363-8c9a-40e9-b04a-a4981aab37f8` |
| 21 | `GET /v1/conversations` | 200 | 6 | `qa-0e6654f3-c781-41ae-8781-2e469cb0775b` |
| 22 | `GET /v1/credits/balance` | 200 | 4 | `qa-1a20d3d0-9b26-41ae-bd18-96eff1a7f89b` |
| 23 | `POST /v1/conversations/{id}/close` | 200 | 5 | `qa-21ca8e2a-0be1-45b8-937e-a61e97d8654b` |
| 24 | `POST /v1/conversations/{id}/close` | 200 | 6 | `qa-d6e66d17-262d-46e8-bb28-89f94b77a98d` |
| 25 | `GET /v1/conversations/{id}/messages` | 200 | 4 | `qa-2ea757d0-41a2-4285-ba20-ee090db8364a` |
| 26 | `POST /v1/conversations/{id}/messages` | 409 | 4 | `qa-96a1eef9-7319-4921-9a6a-a67f975acd3b` |
| 27 | `GET /v1/credits/balance` | 200 | 5 | `qa-d488acdd-3cdd-4eb2-b902-dd68cbb41407` |
| 28 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-5297ab75-26b5-4a15-a1df-8663c8c197e1` |
| 29 | `POST /v1/auth/token` | 401 | 5 | `qa-b73ce49c-0992-484b-99b4-cc5afdd305f8` |
| 30 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-42bb07e3-bcc2-4458-af1c-ecbc714d17c9` |
| 31 | `POST /v1/auth/token` | 401 | 4 | `qa-7aa7c806-fbe5-4d00-b63b-6908c4eda2dc` |
| 32 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-6b0204e1-3767-4c07-8715-0e7f17174ff6` |
| 33 | `POST /v1/auth/token` | 401 | 4 | `qa-b34f54fe-1464-481e-a8ee-46d6fd12fe95` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c58183c5-9e51-4741-884e-047c200bc649

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c58183c5-9e51-4741-884e-047c200bc649
Content-Type: application/json

--- request body ---
{"handle":"qa-204d92997351","displayName":"QA 204d92997351","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-c58183c5-9e51-4741-884e-047c200bc649
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 10
Location: /v1/accounts/qa-204d92997351
X-Served-Region: eu
Content-Length: 181

{"id":"acc_85cd4b4e-a4f1-4184-846a-8cf1df68beb5","handle":"qa-204d92997351","displayName":"QA 204d92997351","region":"eu","role":"user","createdAt":"2026-12-25T09:11:25.195176486Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-fba30df7-7a1b-4802-821e-b09fa118a21e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fba30df7-7a1b-4802-821e-b09fa118a21e
Content-Type: application/json

--- request body ---
{"handle":"qa-a1ec00aa31de","displayName":"QA a1ec00aa31de","password":"****","region":"us"}

--- response: 201 in 13 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-fba30df7-7a1b-4802-821e-b09fa118a21e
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
Location: /v1/accounts/qa-a1ec00aa31de
X-Served-Region: us
Content-Length: 181

{"id":"acc_d1fa36aa-20af-43cb-93ab-d2002e9770ad","handle":"qa-a1ec00aa31de","displayName":"QA a1ec00aa31de","region":"us","role":"user","createdAt":"2026-12-25T09:11:25.218285680Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-3b3d88c3-4213-4798-924f-154da3d3c68f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b3d88c3-4213-4798-924f-154da3d3c68f
Content-Type: application/json

--- request body ---
{"handle":"qa-db3bc5744bc4","displayName":"QA db3bc5744bc4","password":"****","region":"in"}

--- response: 201 in 12 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b3d88c3-4213-4798-924f-154da3d3c68f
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
Location: /v1/accounts/qa-db3bc5744bc4
X-Served-Region: in
Content-Length: 181

{"id":"acc_b12c4ca5-5426-43b0-8461-36affe9e0e28","handle":"qa-db3bc5744bc4","displayName":"QA db3bc5744bc4","region":"in","role":"user","createdAt":"2026-12-25T09:11:25.241701067Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-04fd98c0-8fb5-4f86-a2c2-472d0244ebcc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04fd98c0-8fb5-4f86-a2c2-472d0244ebcc
Content-Type: application/json

--- request body ---
{"handle":"qa-204d92997351","password":"****"}

--- response: 200 in 18 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-04fd98c0-8fb5-4f86-a2c2-472d0244ebcc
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_85cd4b4e-a4f1-4184-846a-8cf1df68beb5"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-7fef322d-de27-4c33-bab7-5927b0f4d8eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7fef322d-de27-4c33-bab7-5927b0f4d8eb
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a1ec00aa31de","subject":"Project kickoff","message":"Hi Ben, got a minute?"}

--- response: 201 in 16 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-7fef322d-de27-4c33-bab7-5927b0f4d8eb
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
Location: /v1/conversations/cnv_a61181e1-2d10-4513-9df5-5429d11956b8
X-Data-Region: us
Content-Length: 238

{"id":"cnv_a61181e1-2d10-4513-9df5-5429d11956b8","subject":"Project kickoff","status":"open","region":"us","participants":["qa-204d92997351","qa-a1ec00aa31de"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:25.310174270Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4f783810-ec81-415b-83bf-0aaa523f80fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f783810-ec81-415b-83bf-0aaa523f80fb
Content-Type: application/json

--- request body ---
{"handle":"qa-a1ec00aa31de","password":"****"}

--- response: 200 in 13 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f783810-ec81-415b-83bf-0aaa523f80fb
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d1fa36aa-20af-43cb-93ab-d2002e9770ad"}
```

## 7. GET /v1/conversations

```text
#7 GET http://localhost:7070/v1/conversations
correlation: qa-e7014b43-5893-485c-a687-daf2a5e9b381

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7014b43-5893-485c-a687-daf2a5e9b381
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7014b43-5893-485c-a687-daf2a5e9b381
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

{"items":[{"id":"cnv_a61181e1-2d10-4513-9df5-5429d11956b8","subject":"Project kickoff","status":"open","region":"us","participants":["qa-204d92997351","qa-a1ec00aa31de"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-25T09:11:25.310174270Z"}],"total":1}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_a61181e1-2d10-4513-9df5-5429d11956b8/messages
correlation: qa-2c8128f7-3bfe-42f4-a5d2-618e347ce6b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c8128f7-3bfe-42f4-a5d2-618e347ce6b0
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c8128f7-3bfe-42f4-a5d2-618e347ce6b0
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

{"items":[{"id":"msg_423419b7-c256-4f53-8986-ac2aae213181","conversationId":"cnv_a61181e1-2d10-4513-9df5-5429d11956b8","sender":"qa-204d92997351","body":"Hi Ben, got a minute?","createdAt":"2026-12-25T09:11:25.310192988Z"}],"total":1}
```

## 9. POST /v1/conversations/{id}/read

```text
#9 POST http://localhost:7070/v1/conversations/cnv_a61181e1-2d10-4513-9df5-5429d11956b8/read
correlation: qa-47bfd238-3c63-41f1-b87f-5ac7418f22ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47bfd238-3c63-41f1-b87f-5ac7418f22ee
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-47bfd238-3c63-41f1-b87f-5ac7418f22ee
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

{"conversationId":"cnv_a61181e1-2d10-4513-9df5-5429d11956b8","unreadCount":0}
```

## 10. GET /v1/conversations/{id}

```text
#10 GET http://localhost:7070/v1/conversations/cnv_a61181e1-2d10-4513-9df5-5429d11956b8
correlation: qa-ba7394be-323d-4aa0-b193-72e97be21c0c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba7394be-323d-4aa0-b193-72e97be21c0c
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-ba7394be-323d-4aa0-b193-72e97be21c0c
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

{"id":"cnv_a61181e1-2d10-4513-9df5-5429d11956b8","subject":"Project kickoff","status":"open","region":"us","participants":["qa-204d92997351","qa-a1ec00aa31de"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:25.310174270Z"}
```

## 11. POST /v1/conversations/{id}/messages

```text
#11 POST http://localhost:7070/v1/conversations/cnv_a61181e1-2d10-4513-9df5-5429d11956b8/messages
correlation: qa-34fb86b9-e887-4176-ab1d-2ca12161436d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34fb86b9-e887-4176-ab1d-2ca12161436d
Content-Type: application/json

--- request body ---
{"body":"Sure, now works"}

--- response: 201 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-34fb86b9-e887-4176-ab1d-2ca12161436d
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

{"id":"msg_7bea6221-4887-4310-b9e4-b9b41cc070d3","conversationId":"cnv_a61181e1-2d10-4513-9df5-5429d11956b8","sender":"qa-a1ec00aa31de","body":"Sure, now works","createdAt":"2026-12-25T09:11:25.465239037Z"}
```

## 12. POST /v1/conversations/{id}/messages

```text
#12 POST http://localhost:7070/v1/conversations/cnv_a61181e1-2d10-4513-9df5-5429d11956b8/messages
correlation: qa-5c632b0c-541f-4a74-80cb-59757a38220e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c632b0c-541f-4a74-80cb-59757a38220e
Content-Type: application/json

--- request body ---
{"body":"Calling you"}

--- response: 201 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c632b0c-541f-4a74-80cb-59757a38220e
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

{"id":"msg_0b51c36e-a569-4842-8d69-14c12a0edb67","conversationId":"cnv_a61181e1-2d10-4513-9df5-5429d11956b8","sender":"qa-a1ec00aa31de","body":"Calling you","createdAt":"2026-12-25T09:11:25.478277743Z"}
```

## 13. GET /v1/conversations/{id}

```text
#13 GET http://localhost:7070/v1/conversations/cnv_a61181e1-2d10-4513-9df5-5429d11956b8
correlation: qa-3f8d2acb-6aac-4d33-a6c1-be17dafc0177

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f8d2acb-6aac-4d33-a6c1-be17dafc0177
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f8d2acb-6aac-4d33-a6c1-be17dafc0177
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

{"id":"cnv_a61181e1-2d10-4513-9df5-5429d11956b8","subject":"Project kickoff","status":"open","region":"us","participants":["qa-204d92997351","qa-a1ec00aa31de"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-25T09:11:25.310174270Z"}
```

## 14. GET /v1/conversations/{id}/messages

```text
#14 GET http://localhost:7070/v1/conversations/cnv_a61181e1-2d10-4513-9df5-5429d11956b8/messages
correlation: qa-d3337b0a-e421-483e-95f6-214066cb66eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3337b0a-e421-483e-95f6-214066cb66eb
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3337b0a-e421-483e-95f6-214066cb66eb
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

{"items":[{"id":"msg_423419b7-c256-4f53-8986-ac2aae213181","conversationId":"cnv_a61181e1-2d10-4513-9df5-5429d11956b8","sender":"qa-204d92997351","body":"Hi Ben, got a minute?","createdAt":"2026-12-25T09:11:25.310192988Z"},{"id":"msg_7bea6221-4887-4310-b9e4-b9b41cc070d3","conversationId":"cnv_a61181e1-2d10-4513-9df5-5429d11956b8","sender":"qa-a1ec00aa31de","body":"Sure, now works","createdAt":"2026-12-25T09:11:25.465239037Z"},{"id":"msg_0b51c36e-a569-4842-8d69-14c12a0edb67","conversationId":"cnv_a61181e1-2d10-4513-9df5-5429d11956b8","sender":"qa-a1ec00aa31de","body":"Calling you","createdAt":"2026-12-25T09:11:25.478277743Z"}],"total":3}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-1955c768-9b5c-4cf8-986d-d7173ae06183

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1955c768-9b5c-4cf8-986d-d7173ae06183
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-1955c768-9b5c-4cf8-986d-d7173ae06183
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

{"balance":4,"currency":"credits","accountId":"acc_85cd4b4e-a4f1-4184-846a-8cf1df68beb5"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-5766f414-f87d-4627-872b-9e171cc0c3c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5766f414-f87d-4627-872b-9e171cc0c3c6
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-5766f414-f87d-4627-872b-9e171cc0c3c6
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

{"balance":3,"currency":"credits","accountId":"acc_d1fa36aa-20af-43cb-93ab-d2002e9770ad"}
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-396ec648-1908-43d7-8cc5-7cfb85c181d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-396ec648-1908-43d7-8cc5-7cfb85c181d5
Content-Type: application/json

--- request body ---
{"handle":"qa-db3bc5744bc4","password":"****"}

--- response: 200 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-396ec648-1908-43d7-8cc5-7cfb85c181d5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b12c4ca5-5426-43b0-8461-36affe9e0e28"}
```

## 18. GET /v1/conversations/{id}

```text
#18 GET http://localhost:7070/v1/conversations/cnv_a61181e1-2d10-4513-9df5-5429d11956b8
correlation: qa-79e42dcf-d7b7-4671-b98a-d3cf9dc2cf45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79e42dcf-d7b7-4671-b98a-d3cf9dc2cf45
Content-Type: application/json

--- response: 403 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-79e42dcf-d7b7-4671-b98a-d3cf9dc2cf45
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_a61181e1-2d10-4513-9df5-5429d11956b8","correlationId":"qa-79e42dcf-d7b7-4671-b98a-d3cf9dc2cf45"}
```

## 19. GET /v1/conversations/{id}/messages

```text
#19 GET http://localhost:7070/v1/conversations/cnv_a61181e1-2d10-4513-9df5-5429d11956b8/messages
correlation: qa-a3546a90-d23c-4963-8263-6608c7450d16

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3546a90-d23c-4963-8263-6608c7450d16
Content-Type: application/json

--- response: 403 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a3546a90-d23c-4963-8263-6608c7450d16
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_a61181e1-2d10-4513-9df5-5429d11956b8/messages","correlationId":"qa-a3546a90-d23c-4963-8263-6608c7450d16"}
```

## 20. POST /v1/conversations/{id}/messages

```text
#20 POST http://localhost:7070/v1/conversations/cnv_a61181e1-2d10-4513-9df5-5429d11956b8/messages
correlation: qa-91f65363-8c9a-40e9-b04a-a4981aab37f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91f65363-8c9a-40e9-b04a-a4981aab37f8
Content-Type: application/json

--- request body ---
{"body":"Hello?"}

--- response: 403 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-91f65363-8c9a-40e9-b04a-a4981aab37f8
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_a61181e1-2d10-4513-9df5-5429d11956b8/messages","correlationId":"qa-91f65363-8c9a-40e9-b04a-a4981aab37f8"}
```

## 21. GET /v1/conversations

```text
#21 GET http://localhost:7070/v1/conversations
correlation: qa-0e6654f3-c781-41ae-8781-2e469cb0775b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e6654f3-c781-41ae-8781-2e469cb0775b
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e6654f3-c781-41ae-8781-2e469cb0775b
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
correlation: qa-1a20d3d0-9b26-41ae-bd18-96eff1a7f89b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a20d3d0-9b26-41ae-bd18-96eff1a7f89b
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-1a20d3d0-9b26-41ae-bd18-96eff1a7f89b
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

{"balance":5,"currency":"credits","accountId":"acc_b12c4ca5-5426-43b0-8461-36affe9e0e28"}
```

## 23. POST /v1/conversations/{id}/close

```text
#23 POST http://localhost:7070/v1/conversations/cnv_a61181e1-2d10-4513-9df5-5429d11956b8/close
correlation: qa-21ca8e2a-0be1-45b8-937e-a61e97d8654b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21ca8e2a-0be1-45b8-937e-a61e97d8654b
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-21ca8e2a-0be1-45b8-937e-a61e97d8654b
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

{"id":"cnv_a61181e1-2d10-4513-9df5-5429d11956b8","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-204d92997351","qa-a1ec00aa31de"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-25T09:11:25.310174270Z","closedAt":"2026-12-25T09:11:25.812262348Z"}
```

## 24. POST /v1/conversations/{id}/close

```text
#24 POST http://localhost:7070/v1/conversations/cnv_a61181e1-2d10-4513-9df5-5429d11956b8/close
correlation: qa-d6e66d17-262d-46e8-bb28-89f94b77a98d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6e66d17-262d-46e8-bb28-89f94b77a98d
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6e66d17-262d-46e8-bb28-89f94b77a98d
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

{"id":"cnv_a61181e1-2d10-4513-9df5-5429d11956b8","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-204d92997351","qa-a1ec00aa31de"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-25T09:11:25.310174270Z","closedAt":"2026-12-25T09:11:25.812262348Z"}
```

## 25. GET /v1/conversations/{id}/messages

```text
#25 GET http://localhost:7070/v1/conversations/cnv_a61181e1-2d10-4513-9df5-5429d11956b8/messages
correlation: qa-2ea757d0-41a2-4285-ba20-ee090db8364a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ea757d0-41a2-4285-ba20-ee090db8364a
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ea757d0-41a2-4285-ba20-ee090db8364a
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

{"items":[{"id":"msg_423419b7-c256-4f53-8986-ac2aae213181","conversationId":"cnv_a61181e1-2d10-4513-9df5-5429d11956b8","sender":"qa-204d92997351","body":"Hi Ben, got a minute?","createdAt":"2026-12-25T09:11:25.310192988Z"},{"id":"msg_7bea6221-4887-4310-b9e4-b9b41cc070d3","conversationId":"cnv_a61181e1-2d10-4513-9df5-5429d11956b8","sender":"qa-a1ec00aa31de","body":"Sure, now works","createdAt":"2026-12-25T09:11:25.465239037Z"},{"id":"msg_0b51c36e-a569-4842-8d69-14c12a0edb67","conversationId":"cnv_a61181e1-2d10-4513-9df5-5429d11956b8","sender":"qa-a1ec00aa31de","body":"Calling you","createdAt":"2026-12-25T09:11:25.478277743Z"}],"total":3}
```

## 26. POST /v1/conversations/{id}/messages

```text
#26 POST http://localhost:7070/v1/conversations/cnv_a61181e1-2d10-4513-9df5-5429d11956b8/messages
correlation: qa-96a1eef9-7319-4921-9a6a-a67f975acd3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96a1eef9-7319-4921-9a6a-a67f975acd3b
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-96a1eef9-7319-4921-9a6a-a67f975acd3b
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_a61181e1-2d10-4513-9df5-5429d11956b8/messages","correlationId":"qa-96a1eef9-7319-4921-9a6a-a67f975acd3b"}
```

## 27. GET /v1/credits/balance

```text
#27 GET http://localhost:7070/v1/credits/balance
correlation: qa-d488acdd-3cdd-4eb2-b902-dd68cbb41407

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d488acdd-3cdd-4eb2-b902-dd68cbb41407
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-d488acdd-3cdd-4eb2-b902-dd68cbb41407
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

{"balance":3,"currency":"credits","accountId":"acc_d1fa36aa-20af-43cb-93ab-d2002e9770ad"}
```

## 28. DELETE /v1/accounts/me

```text
#28 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5297ab75-26b5-4a15-a1df-8663c8c197e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5297ab75-26b5-4a15-a1df-8663c8c197e1
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5297ab75-26b5-4a15-a1df-8663c8c197e1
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
correlation: qa-b73ce49c-0992-484b-99b4-cc5afdd305f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b73ce49c-0992-484b-99b4-cc5afdd305f8
Content-Type: application/json

--- request body ---
{"handle":"qa-db3bc5744bc4","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b73ce49c-0992-484b-99b4-cc5afdd305f8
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b73ce49c-0992-484b-99b4-cc5afdd305f8"}
```

## 30. DELETE /v1/accounts/me

```text
#30 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-42bb07e3-bcc2-4458-af1c-ecbc714d17c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42bb07e3-bcc2-4458-af1c-ecbc714d17c9
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-42bb07e3-bcc2-4458-af1c-ecbc714d17c9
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
correlation: qa-7aa7c806-fbe5-4d00-b63b-6908c4eda2dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7aa7c806-fbe5-4d00-b63b-6908c4eda2dc
Content-Type: application/json

--- request body ---
{"handle":"qa-a1ec00aa31de","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7aa7c806-fbe5-4d00-b63b-6908c4eda2dc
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7aa7c806-fbe5-4d00-b63b-6908c4eda2dc"}
```

## 32. DELETE /v1/accounts/me

```text
#32 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6b0204e1-3767-4c07-8715-0e7f17174ff6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b0204e1-3767-4c07-8715-0e7f17174ff6
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6b0204e1-3767-4c07-8715-0e7f17174ff6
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
correlation: qa-b34f54fe-1464-481e-a8ee-46d6fd12fe95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b34f54fe-1464-481e-a8ee-46d6fd12fe95
Content-Type: application/json

--- request body ---
{"handle":"qa-204d92997351","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b34f54fe-1464-481e-a8ee-46d6fd12fe95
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b34f54fe-1464-481e-a8ee-46d6fd12fe95"}
```
