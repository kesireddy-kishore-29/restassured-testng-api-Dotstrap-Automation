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
| 1 | `POST /v1/accounts` | 201 | 460 | `qa-30a49898-6b64-4cbf-81b2-0e3950b67a69` |
| 2 | `POST /v1/accounts` | 201 | 51 | `qa-73fcdf28-3965-4ee8-a456-405c8dfa5cb0` |
| 3 | `POST /v1/accounts` | 201 | 19 | `qa-3a72447b-d387-42b8-9905-fca82af0430a` |
| 4 | `POST /v1/auth/token` | 200 | 37 | `qa-7d18255c-9768-4281-a7b4-1b93ee8d07df` |
| 5 | `POST /v1/conversations` | 201 | 56 | `qa-d3d66d8a-0efa-4dfd-97cf-cb046c54fb41` |
| 6 | `POST /v1/auth/token` | 200 | 18 | `qa-4b90c0e2-5089-43f4-97dc-36028aa814d6` |
| 7 | `GET /v1/conversations` | 200 | 10 | `qa-3d696cfb-d38f-47eb-82e1-94a1492eff4b` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 25 | `qa-36d73e18-c6b9-4775-9527-055a1fa1f3ed` |
| 9 | `POST /v1/conversations/{id}/read` | 200 | 24 | `qa-572d8ef6-0c36-4aed-8533-60ab71a05d27` |
| 10 | `GET /v1/conversations/{id}` | 200 | 13 | `qa-fb698847-e94b-497c-9447-80c43e48b2ea` |
| 11 | `POST /v1/conversations/{id}/messages` | 201 | 24 | `qa-3a15e666-c3cd-4565-9ab3-31280589476d` |
| 12 | `POST /v1/conversations/{id}/messages` | 201 | 37 | `qa-ea973c15-3ece-4edf-a1a8-ff0cd1f72cc9` |
| 13 | `GET /v1/conversations/{id}` | 200 | 27 | `qa-d7c95ee8-0e0f-484d-8c2d-b07303a57e2f` |
| 14 | `GET /v1/conversations/{id}/messages` | 200 | 11 | `qa-816fa7cd-22b7-4fad-9fbf-6fe9bb39201c` |
| 15 | `GET /v1/credits/balance` | 200 | 21 | `qa-789eaeda-9f8c-4560-846c-6795ab415e46` |
| 16 | `GET /v1/credits/balance` | 200 | 14 | `qa-f6f117d6-8c47-435e-bfba-e5d8b4e28ad5` |
| 17 | `POST /v1/auth/token` | 200 | 28 | `qa-fb69d98e-5408-4ae8-bdb5-af1da8b71648` |
| 18 | `GET /v1/conversations/{id}` | 403 | 16 | `qa-c6439675-6018-4c05-8b39-9398ef3d6270` |
| 19 | `GET /v1/conversations/{id}/messages` | 403 | 13 | `qa-1d8329a7-6777-49ee-86b8-f83e88b0487d` |
| 20 | `POST /v1/conversations/{id}/messages` | 403 | 10 | `qa-0204b065-e3bd-4218-b66e-091aef2262f7` |
| 21 | `GET /v1/conversations` | 200 | 8 | `qa-f64ffdda-73a3-4645-b444-ed76d3b4c0b0` |
| 22 | `GET /v1/credits/balance` | 200 | 5 | `qa-36555518-f9e5-40d5-8112-63c62e90628b` |
| 23 | `POST /v1/conversations/{id}/close` | 200 | 8 | `qa-c64bb0a0-41aa-4165-bdb1-47e8a0cb41de` |
| 24 | `POST /v1/conversations/{id}/close` | 200 | 7 | `qa-cc768c2c-3758-4207-a39c-fc5938fd821b` |
| 25 | `GET /v1/conversations/{id}/messages` | 200 | 9 | `qa-1305064b-442e-454e-965c-f417aa716983` |
| 26 | `POST /v1/conversations/{id}/messages` | 409 | 6 | `qa-87d958a2-84f7-45b1-b868-cb06dc4d9023` |
| 27 | `GET /v1/credits/balance` | 200 | 7 | `qa-9b5d8f61-2ac1-48d4-a8f3-8dba4dcbcca1` |
| 28 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-e4154352-6191-4606-b15a-4fb0bae6767c` |
| 29 | `POST /v1/auth/token` | 401 | 6 | `qa-2b41523f-be3d-4116-88cc-6f3ac1c3b57d` |
| 30 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-d81f74d2-e5f0-4dea-a571-33a581e8ed64` |
| 31 | `POST /v1/auth/token` | 401 | 5 | `qa-2dda55ee-df9c-47b5-aab5-e694313ea68d` |
| 32 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-4914b879-5eeb-43d5-9978-5bea70b712e8` |
| 33 | `POST /v1/auth/token` | 401 | 6 | `qa-5c3da5ae-afeb-4e6e-8334-0cc34e4e4d1f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-30a49898-6b64-4cbf-81b2-0e3950b67a69

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30a49898-6b64-4cbf-81b2-0e3950b67a69
Content-Type: application/json

--- request body ---
{"handle":"qa-7c44f4575c84","displayName":"QA 7c44f4575c84","password":"****","region":"eu"}

--- response: 201 in 460 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-30a49898-6b64-4cbf-81b2-0e3950b67a69
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-7c44f4575c84
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1f2f8919-f15a-437d-928f-91b17252e8b3","handle":"qa-7c44f4575c84","displayName":"QA 7c44f4575c84","region":"eu","role":"user","createdAt":"2026-12-12T17:00:11.867481474Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-73fcdf28-3965-4ee8-a456-405c8dfa5cb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73fcdf28-3965-4ee8-a456-405c8dfa5cb0
Content-Type: application/json

--- request body ---
{"handle":"qa-35a382b8da89","displayName":"QA 35a382b8da89","password":"****","region":"us"}

--- response: 201 in 51 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-73fcdf28-3965-4ee8-a456-405c8dfa5cb0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Location: /v1/accounts/qa-35a382b8da89
X-Served-Region: us
Content-Length: 181

{"id":"acc_e17d3a51-12a8-435c-9c61-b37e9e53e4cd","handle":"qa-35a382b8da89","displayName":"QA 35a382b8da89","region":"us","role":"user","createdAt":"2026-12-12T17:00:12.375033268Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-3a72447b-d387-42b8-9905-fca82af0430a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a72447b-d387-42b8-9905-fca82af0430a
Content-Type: application/json

--- request body ---
{"handle":"qa-b7a56e9eef5e","displayName":"QA b7a56e9eef5e","password":"****","region":"in"}

--- response: 201 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a72447b-d387-42b8-9905-fca82af0430a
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
Location: /v1/accounts/qa-b7a56e9eef5e
X-Served-Region: in
Content-Length: 181

{"id":"acc_4a772192-060d-45fe-ac68-72f53deaf465","handle":"qa-b7a56e9eef5e","displayName":"QA b7a56e9eef5e","region":"in","role":"user","createdAt":"2026-12-12T17:00:12.421861709Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-7d18255c-9768-4281-a7b4-1b93ee8d07df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d18255c-9768-4281-a7b4-1b93ee8d07df
Content-Type: application/json

--- request body ---
{"handle":"qa-7c44f4575c84","password":"****"}

--- response: 200 in 37 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d18255c-9768-4281-a7b4-1b93ee8d07df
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1f2f8919-f15a-437d-928f-91b17252e8b3"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-d3d66d8a-0efa-4dfd-97cf-cb046c54fb41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3d66d8a-0efa-4dfd-97cf-cb046c54fb41
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-35a382b8da89","subject":"Project kickoff","message":"Hi Ben, got a minute?"}

--- response: 201 in 56 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3d66d8a-0efa-4dfd-97cf-cb046c54fb41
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
Location: /v1/conversations/cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44
X-Data-Region: us
Content-Length: 238

{"id":"cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44","subject":"Project kickoff","status":"open","region":"us","participants":["qa-7c44f4575c84","qa-35a382b8da89"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:12.534277611Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4b90c0e2-5089-43f4-97dc-36028aa814d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b90c0e2-5089-43f4-97dc-36028aa814d6
Content-Type: application/json

--- request body ---
{"handle":"qa-35a382b8da89","password":"****"}

--- response: 200 in 18 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b90c0e2-5089-43f4-97dc-36028aa814d6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e17d3a51-12a8-435c-9c61-b37e9e53e4cd"}
```

## 7. GET /v1/conversations

```text
#7 GET http://localhost:7070/v1/conversations
correlation: qa-3d696cfb-d38f-47eb-82e1-94a1492eff4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d696cfb-d38f-47eb-82e1-94a1492eff4b
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-3d696cfb-d38f-47eb-82e1-94a1492eff4b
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

{"items":[{"id":"cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44","subject":"Project kickoff","status":"open","region":"us","participants":["qa-7c44f4575c84","qa-35a382b8da89"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-12T17:00:12.534277611Z"}],"total":1}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44/messages
correlation: qa-36d73e18-c6b9-4775-9527-055a1fa1f3ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36d73e18-c6b9-4775-9527-055a1fa1f3ed
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-36d73e18-c6b9-4775-9527-055a1fa1f3ed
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

{"items":[{"id":"msg_7e2c9b11-633a-474f-ad50-94a654dd22d4","conversationId":"cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44","sender":"qa-7c44f4575c84","body":"Hi Ben, got a minute?","createdAt":"2026-12-12T17:00:12.534296836Z"}],"total":1}
```

## 9. POST /v1/conversations/{id}/read

```text
#9 POST http://localhost:7070/v1/conversations/cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44/read
correlation: qa-572d8ef6-0c36-4aed-8533-60ab71a05d27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-572d8ef6-0c36-4aed-8533-60ab71a05d27
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-572d8ef6-0c36-4aed-8533-60ab71a05d27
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

{"conversationId":"cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44","unreadCount":0}
```

## 10. GET /v1/conversations/{id}

```text
#10 GET http://localhost:7070/v1/conversations/cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44
correlation: qa-fb698847-e94b-497c-9447-80c43e48b2ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb698847-e94b-497c-9447-80c43e48b2ea
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb698847-e94b-497c-9447-80c43e48b2ea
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

{"id":"cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44","subject":"Project kickoff","status":"open","region":"us","participants":["qa-7c44f4575c84","qa-35a382b8da89"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:12.534277611Z"}
```

## 11. POST /v1/conversations/{id}/messages

```text
#11 POST http://localhost:7070/v1/conversations/cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44/messages
correlation: qa-3a15e666-c3cd-4565-9ab3-31280589476d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a15e666-c3cd-4565-9ab3-31280589476d
Content-Type: application/json

--- request body ---
{"body":"Sure, now works"}

--- response: 201 in 24 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a15e666-c3cd-4565-9ab3-31280589476d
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

{"id":"msg_4ba0a1cb-83bd-4e57-a0d2-bb3ff9c3c3bb","conversationId":"cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44","sender":"qa-35a382b8da89","body":"Sure, now works","createdAt":"2026-12-12T17:00:13.039538211Z"}
```

## 12. POST /v1/conversations/{id}/messages

```text
#12 POST http://localhost:7070/v1/conversations/cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44/messages
correlation: qa-ea973c15-3ece-4edf-a1a8-ff0cd1f72cc9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea973c15-3ece-4edf-a1a8-ff0cd1f72cc9
Content-Type: application/json

--- request body ---
{"body":"Calling you"}

--- response: 201 in 37 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea973c15-3ece-4edf-a1a8-ff0cd1f72cc9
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

{"id":"msg_c073bb5f-0f81-4390-aac2-09dc7d5acf42","conversationId":"cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44","sender":"qa-35a382b8da89","body":"Calling you","createdAt":"2026-12-12T17:00:13.130992888Z"}
```

## 13. GET /v1/conversations/{id}

```text
#13 GET http://localhost:7070/v1/conversations/cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44
correlation: qa-d7c95ee8-0e0f-484d-8c2d-b07303a57e2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7c95ee8-0e0f-484d-8c2d-b07303a57e2f
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7c95ee8-0e0f-484d-8c2d-b07303a57e2f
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

{"id":"cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44","subject":"Project kickoff","status":"open","region":"us","participants":["qa-7c44f4575c84","qa-35a382b8da89"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-12T17:00:12.534277611Z"}
```

## 14. GET /v1/conversations/{id}/messages

```text
#14 GET http://localhost:7070/v1/conversations/cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44/messages
correlation: qa-816fa7cd-22b7-4fad-9fbf-6fe9bb39201c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-816fa7cd-22b7-4fad-9fbf-6fe9bb39201c
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-816fa7cd-22b7-4fad-9fbf-6fe9bb39201c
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

{"items":[{"id":"msg_7e2c9b11-633a-474f-ad50-94a654dd22d4","conversationId":"cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44","sender":"qa-7c44f4575c84","body":"Hi Ben, got a minute?","createdAt":"2026-12-12T17:00:12.534296836Z"},{"id":"msg_4ba0a1cb-83bd-4e57-a0d2-bb3ff9c3c3bb","conversationId":"cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44","sender":"qa-35a382b8da89","body":"Sure, now works","createdAt":"2026-12-12T17:00:13.039538211Z"},{"id":"msg_c073bb5f-0f81-4390-aac2-09dc7d5acf42","conversationId":"cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44","sender":"qa-35a382b8da89","body":"Calling you","createdAt":"2026-12-12T17:00:13.130992888Z"}],"total":3}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-789eaeda-9f8c-4560-846c-6795ab415e46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-789eaeda-9f8c-4560-846c-6795ab415e46
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-789eaeda-9f8c-4560-846c-6795ab415e46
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

{"balance":4,"currency":"credits","accountId":"acc_1f2f8919-f15a-437d-928f-91b17252e8b3"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-f6f117d6-8c47-435e-bfba-e5d8b4e28ad5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6f117d6-8c47-435e-bfba-e5d8b4e28ad5
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6f117d6-8c47-435e-bfba-e5d8b4e28ad5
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

{"balance":3,"currency":"credits","accountId":"acc_e17d3a51-12a8-435c-9c61-b37e9e53e4cd"}
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-fb69d98e-5408-4ae8-bdb5-af1da8b71648

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb69d98e-5408-4ae8-bdb5-af1da8b71648
Content-Type: application/json

--- request body ---
{"handle":"qa-b7a56e9eef5e","password":"****"}

--- response: 200 in 28 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb69d98e-5408-4ae8-bdb5-af1da8b71648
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4a772192-060d-45fe-ac68-72f53deaf465"}
```

## 18. GET /v1/conversations/{id}

```text
#18 GET http://localhost:7070/v1/conversations/cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44
correlation: qa-c6439675-6018-4c05-8b39-9398ef3d6270

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6439675-6018-4c05-8b39-9398ef3d6270
Content-Type: application/json

--- response: 403 in 16 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c6439675-6018-4c05-8b39-9398ef3d6270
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44","correlationId":"qa-c6439675-6018-4c05-8b39-9398ef3d6270"}
```

## 19. GET /v1/conversations/{id}/messages

```text
#19 GET http://localhost:7070/v1/conversations/cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44/messages
correlation: qa-1d8329a7-6777-49ee-86b8-f83e88b0487d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d8329a7-6777-49ee-86b8-f83e88b0487d
Content-Type: application/json

--- response: 403 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1d8329a7-6777-49ee-86b8-f83e88b0487d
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44/messages","correlationId":"qa-1d8329a7-6777-49ee-86b8-f83e88b0487d"}
```

## 20. POST /v1/conversations/{id}/messages

```text
#20 POST http://localhost:7070/v1/conversations/cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44/messages
correlation: qa-0204b065-e3bd-4218-b66e-091aef2262f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0204b065-e3bd-4218-b66e-091aef2262f7
Content-Type: application/json

--- request body ---
{"body":"Hello?"}

--- response: 403 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0204b065-e3bd-4218-b66e-091aef2262f7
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44/messages","correlationId":"qa-0204b065-e3bd-4218-b66e-091aef2262f7"}
```

## 21. GET /v1/conversations

```text
#21 GET http://localhost:7070/v1/conversations
correlation: qa-f64ffdda-73a3-4645-b444-ed76d3b4c0b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f64ffdda-73a3-4645-b444-ed76d3b4c0b0
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-f64ffdda-73a3-4645-b444-ed76d3b4c0b0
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
correlation: qa-36555518-f9e5-40d5-8112-63c62e90628b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36555518-f9e5-40d5-8112-63c62e90628b
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-36555518-f9e5-40d5-8112-63c62e90628b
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

{"balance":5,"currency":"credits","accountId":"acc_4a772192-060d-45fe-ac68-72f53deaf465"}
```

## 23. POST /v1/conversations/{id}/close

```text
#23 POST http://localhost:7070/v1/conversations/cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44/close
correlation: qa-c64bb0a0-41aa-4165-bdb1-47e8a0cb41de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c64bb0a0-41aa-4165-bdb1-47e8a0cb41de
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-c64bb0a0-41aa-4165-bdb1-47e8a0cb41de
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

{"id":"cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-7c44f4575c84","qa-35a382b8da89"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-12T17:00:12.534277611Z","closedAt":"2026-12-12T17:00:13.811750843Z"}
```

## 24. POST /v1/conversations/{id}/close

```text
#24 POST http://localhost:7070/v1/conversations/cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44/close
correlation: qa-cc768c2c-3758-4207-a39c-fc5938fd821b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc768c2c-3758-4207-a39c-fc5938fd821b
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc768c2c-3758-4207-a39c-fc5938fd821b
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

{"id":"cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-7c44f4575c84","qa-35a382b8da89"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-12T17:00:12.534277611Z","closedAt":"2026-12-12T17:00:13.811750843Z"}
```

## 25. GET /v1/conversations/{id}/messages

```text
#25 GET http://localhost:7070/v1/conversations/cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44/messages
correlation: qa-1305064b-442e-454e-965c-f417aa716983

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1305064b-442e-454e-965c-f417aa716983
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-1305064b-442e-454e-965c-f417aa716983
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

{"items":[{"id":"msg_7e2c9b11-633a-474f-ad50-94a654dd22d4","conversationId":"cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44","sender":"qa-7c44f4575c84","body":"Hi Ben, got a minute?","createdAt":"2026-12-12T17:00:12.534296836Z"},{"id":"msg_4ba0a1cb-83bd-4e57-a0d2-bb3ff9c3c3bb","conversationId":"cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44","sender":"qa-35a382b8da89","body":"Sure, now works","createdAt":"2026-12-12T17:00:13.039538211Z"},{"id":"msg_c073bb5f-0f81-4390-aac2-09dc7d5acf42","conversationId":"cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44","sender":"qa-35a382b8da89","body":"Calling you","createdAt":"2026-12-12T17:00:13.130992888Z"}],"total":3}
```

## 26. POST /v1/conversations/{id}/messages

```text
#26 POST http://localhost:7070/v1/conversations/cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44/messages
correlation: qa-87d958a2-84f7-45b1-b868-cb06dc4d9023

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87d958a2-84f7-45b1-b868-cb06dc4d9023
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-87d958a2-84f7-45b1-b868-cb06dc4d9023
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_a531270d-32e3-4323-a8a5-6d3b3eea5f44/messages","correlationId":"qa-87d958a2-84f7-45b1-b868-cb06dc4d9023"}
```

## 27. GET /v1/credits/balance

```text
#27 GET http://localhost:7070/v1/credits/balance
correlation: qa-9b5d8f61-2ac1-48d4-a8f3-8dba4dcbcca1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b5d8f61-2ac1-48d4-a8f3-8dba4dcbcca1
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b5d8f61-2ac1-48d4-a8f3-8dba4dcbcca1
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

{"balance":3,"currency":"credits","accountId":"acc_e17d3a51-12a8-435c-9c61-b37e9e53e4cd"}
```

## 28. DELETE /v1/accounts/me

```text
#28 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e4154352-6191-4606-b15a-4fb0bae6767c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4154352-6191-4606-b15a-4fb0bae6767c
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e4154352-6191-4606-b15a-4fb0bae6767c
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
correlation: qa-2b41523f-be3d-4116-88cc-6f3ac1c3b57d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b41523f-be3d-4116-88cc-6f3ac1c3b57d
Content-Type: application/json

--- request body ---
{"handle":"qa-b7a56e9eef5e","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2b41523f-be3d-4116-88cc-6f3ac1c3b57d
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2b41523f-be3d-4116-88cc-6f3ac1c3b57d"}
```

## 30. DELETE /v1/accounts/me

```text
#30 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d81f74d2-e5f0-4dea-a571-33a581e8ed64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d81f74d2-e5f0-4dea-a571-33a581e8ed64
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d81f74d2-e5f0-4dea-a571-33a581e8ed64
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
correlation: qa-2dda55ee-df9c-47b5-aab5-e694313ea68d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2dda55ee-df9c-47b5-aab5-e694313ea68d
Content-Type: application/json

--- request body ---
{"handle":"qa-35a382b8da89","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2dda55ee-df9c-47b5-aab5-e694313ea68d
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2dda55ee-df9c-47b5-aab5-e694313ea68d"}
```

## 32. DELETE /v1/accounts/me

```text
#32 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4914b879-5eeb-43d5-9978-5bea70b712e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4914b879-5eeb-43d5-9978-5bea70b712e8
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4914b879-5eeb-43d5-9978-5bea70b712e8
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
correlation: qa-5c3da5ae-afeb-4e6e-8334-0cc34e4e4d1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c3da5ae-afeb-4e6e-8334-0cc34e4e4d1f
Content-Type: application/json

--- request body ---
{"handle":"qa-7c44f4575c84","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5c3da5ae-afeb-4e6e-8334-0cc34e4e4d1f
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5c3da5ae-afeb-4e6e-8334-0cc34e4e4d1f"}
```
