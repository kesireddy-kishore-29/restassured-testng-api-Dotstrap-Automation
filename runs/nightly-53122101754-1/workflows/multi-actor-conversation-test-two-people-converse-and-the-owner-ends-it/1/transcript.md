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
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-63ba63f5-ad49-4778-9d17-eee69e27b94d` |
| 2 | `POST /v1/accounts` | 201 | 18 | `qa-5e767295-bb2f-4288-9e3a-2d18caa14578` |
| 3 | `POST /v1/accounts` | 201 | 25 | `qa-e24a6ab7-0fe4-4eea-9838-ba5a0c743f52` |
| 4 | `POST /v1/auth/token` | 200 | 25 | `qa-a5342989-5587-44cb-b705-3de7ec885bcf` |
| 5 | `POST /v1/conversations` | 201 | 12 | `qa-69c3ea43-9d10-44d5-a556-9a89b69eb987` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-57bbd079-f0aa-4680-b968-5c8154e4ad0e` |
| 7 | `GET /v1/conversations` | 200 | 9 | `qa-fa6de288-0db2-43c3-8996-2fb8d0f73f98` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 19 | `qa-49fc4004-dd71-40bc-b99c-6098c40790b0` |
| 9 | `POST /v1/conversations/{id}/read` | 200 | 17 | `qa-79849c5f-f1fd-43d3-84b0-10731c585aab` |
| 10 | `GET /v1/conversations/{id}` | 200 | 10 | `qa-18752521-4433-4506-8e54-d1919a0ca170` |
| 11 | `POST /v1/conversations/{id}/messages` | 201 | 10 | `qa-7fbf7413-b4df-49b3-8989-ca0be6b360b4` |
| 12 | `POST /v1/conversations/{id}/messages` | 201 | 10 | `qa-a570287e-9a26-429f-8a38-8fd24689b05e` |
| 13 | `GET /v1/conversations/{id}` | 200 | 6 | `qa-41f77bf1-e6af-4440-b63f-3ac4eb24243a` |
| 14 | `GET /v1/conversations/{id}/messages` | 200 | 7 | `qa-7166e305-359a-4525-a887-51ba612657dd` |
| 15 | `GET /v1/credits/balance` | 200 | 4 | `qa-faa8a1ca-37a1-41b7-b2c4-94cb1962667d` |
| 16 | `GET /v1/credits/balance` | 200 | 7 | `qa-533418e4-36e4-4979-9c47-2b95203de127` |
| 17 | `POST /v1/auth/token` | 200 | 9 | `qa-489972e3-112d-48a9-9b93-e098c3279c19` |
| 18 | `GET /v1/conversations/{id}` | 403 | 7 | `qa-55bf4146-240b-45f5-bef8-1a07bf02b211` |
| 19 | `GET /v1/conversations/{id}/messages` | 403 | 12 | `qa-dc87a7cc-2913-4e74-b788-39caa82ab2e1` |
| 20 | `POST /v1/conversations/{id}/messages` | 403 | 7 | `qa-a3cb45c5-7dd9-480e-a284-39a7a1485ad1` |
| 21 | `GET /v1/conversations` | 200 | 5 | `qa-ee59347b-0e51-4e12-aed3-3d508c0e236f` |
| 22 | `GET /v1/credits/balance` | 200 | 4 | `qa-859eab11-b9db-4dcd-8069-5eaeadb29b6f` |
| 23 | `POST /v1/conversations/{id}/close` | 200 | 8 | `qa-e0f57e62-9302-47ed-9ffe-c880596ca744` |
| 24 | `POST /v1/conversations/{id}/close` | 200 | 6 | `qa-eeea0542-3f4f-4276-9f01-d514f2b939e7` |
| 25 | `GET /v1/conversations/{id}/messages` | 200 | 6 | `qa-fec53f61-ee9e-4d78-ab87-32b017bdf02a` |
| 26 | `POST /v1/conversations/{id}/messages` | 409 | 5 | `qa-c27918df-d786-493c-a27d-37abda6fce40` |
| 27 | `GET /v1/credits/balance` | 200 | 5 | `qa-7adcb6c4-d495-4baf-b974-3c8a84ba08e8` |
| 28 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-4bc20596-167f-4481-a85c-7b78fc8ae84d` |
| 29 | `POST /v1/auth/token` | 401 | 6 | `qa-405843e7-3c38-48e1-9234-387ff1363425` |
| 30 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-327e68a7-5e81-48c2-889e-7a2d0010e6d1` |
| 31 | `POST /v1/auth/token` | 401 | 4 | `qa-9f81e4e6-95dd-4953-a8be-0f26fd2b74e6` |
| 32 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-0f0d7c49-f951-4067-8493-043241fd3923` |
| 33 | `POST /v1/auth/token` | 401 | 14 | `qa-e544f921-e718-4706-ae63-3d6ba44253a2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-63ba63f5-ad49-4778-9d17-eee69e27b94d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63ba63f5-ad49-4778-9d17-eee69e27b94d
Content-Type: application/json

--- request body ---
{"handle":"qa-486d54a7b014","displayName":"QA 486d54a7b014","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-63ba63f5-ad49-4778-9d17-eee69e27b94d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 9
Location: /v1/accounts/qa-486d54a7b014
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a9bc8e7c-496c-48ec-a8d9-0b983e55cc57","handle":"qa-486d54a7b014","displayName":"QA 486d54a7b014","region":"eu","role":"user","createdAt":"2027-01-01T09:55:09.735096379Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5e767295-bb2f-4288-9e3a-2d18caa14578

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e767295-bb2f-4288-9e3a-2d18caa14578
Content-Type: application/json

--- request body ---
{"handle":"qa-f55ecd91bc10","displayName":"QA f55ecd91bc10","password":"****","region":"us"}

--- response: 201 in 18 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-5e767295-bb2f-4288-9e3a-2d18caa14578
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
Location: /v1/accounts/qa-f55ecd91bc10
X-Served-Region: us
Content-Length: 181

{"id":"acc_8157b84a-45d3-4a79-b86d-405c2dd2280a","handle":"qa-f55ecd91bc10","displayName":"QA f55ecd91bc10","region":"us","role":"user","createdAt":"2027-01-01T09:55:09.765450145Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-e24a6ab7-0fe4-4eea-9838-ba5a0c743f52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e24a6ab7-0fe4-4eea-9838-ba5a0c743f52
Content-Type: application/json

--- request body ---
{"handle":"qa-9fd06e491d41","displayName":"QA 9fd06e491d41","password":"****","region":"in"}

--- response: 201 in 25 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-e24a6ab7-0fe4-4eea-9838-ba5a0c743f52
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
Location: /v1/accounts/qa-9fd06e491d41
X-Served-Region: in
Content-Length: 181

{"id":"acc_f33aec96-d8cd-4cd0-9f35-9e6bc456b055","handle":"qa-9fd06e491d41","displayName":"QA 9fd06e491d41","region":"in","role":"user","createdAt":"2027-01-01T09:55:09.810037674Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-a5342989-5587-44cb-b705-3de7ec885bcf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5342989-5587-44cb-b705-3de7ec885bcf
Content-Type: application/json

--- request body ---
{"handle":"qa-486d54a7b014","password":"****"}

--- response: 200 in 25 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-a5342989-5587-44cb-b705-3de7ec885bcf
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a9bc8e7c-496c-48ec-a8d9-0b983e55cc57"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-69c3ea43-9d10-44d5-a556-9a89b69eb987

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69c3ea43-9d10-44d5-a556-9a89b69eb987
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f55ecd91bc10","subject":"Project kickoff","message":"Hi Ben, got a minute?"}

--- response: 201 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-69c3ea43-9d10-44d5-a556-9a89b69eb987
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
Location: /v1/conversations/cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc
X-Data-Region: us
Content-Length: 238

{"id":"cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc","subject":"Project kickoff","status":"open","region":"us","participants":["qa-486d54a7b014","qa-f55ecd91bc10"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:09.895612450Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-57bbd079-f0aa-4680-b968-5c8154e4ad0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57bbd079-f0aa-4680-b968-5c8154e4ad0e
Content-Type: application/json

--- request body ---
{"handle":"qa-f55ecd91bc10","password":"****"}

--- response: 200 in 22 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-57bbd079-f0aa-4680-b968-5c8154e4ad0e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8157b84a-45d3-4a79-b86d-405c2dd2280a"}
```

## 7. GET /v1/conversations

```text
#7 GET http://localhost:7070/v1/conversations
correlation: qa-fa6de288-0db2-43c3-8996-2fb8d0f73f98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa6de288-0db2-43c3-8996-2fb8d0f73f98
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa6de288-0db2-43c3-8996-2fb8d0f73f98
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

{"items":[{"id":"cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc","subject":"Project kickoff","status":"open","region":"us","participants":["qa-486d54a7b014","qa-f55ecd91bc10"],"messageCount":1,"unreadCount":1,"createdAt":"2027-01-01T09:55:09.895612450Z"}],"total":1}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc/messages
correlation: qa-49fc4004-dd71-40bc-b99c-6098c40790b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49fc4004-dd71-40bc-b99c-6098c40790b0
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-49fc4004-dd71-40bc-b99c-6098c40790b0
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

{"items":[{"id":"msg_aa8678ff-d3ee-43a2-a56c-1fd05a761b63","conversationId":"cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc","sender":"qa-486d54a7b014","body":"Hi Ben, got a minute?","createdAt":"2027-01-01T09:55:09.895644570Z"}],"total":1}
```

## 9. POST /v1/conversations/{id}/read

```text
#9 POST http://localhost:7070/v1/conversations/cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc/read
correlation: qa-79849c5f-f1fd-43d3-84b0-10731c585aab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79849c5f-f1fd-43d3-84b0-10731c585aab
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-79849c5f-f1fd-43d3-84b0-10731c585aab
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

{"conversationId":"cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc","unreadCount":0}
```

## 10. GET /v1/conversations/{id}

```text
#10 GET http://localhost:7070/v1/conversations/cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc
correlation: qa-18752521-4433-4506-8e54-d1919a0ca170

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18752521-4433-4506-8e54-d1919a0ca170
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-18752521-4433-4506-8e54-d1919a0ca170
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

{"id":"cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc","subject":"Project kickoff","status":"open","region":"us","participants":["qa-486d54a7b014","qa-f55ecd91bc10"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-01T09:55:09.895612450Z"}
```

## 11. POST /v1/conversations/{id}/messages

```text
#11 POST http://localhost:7070/v1/conversations/cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc/messages
correlation: qa-7fbf7413-b4df-49b3-8989-ca0be6b360b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7fbf7413-b4df-49b3-8989-ca0be6b360b4
Content-Type: application/json

--- request body ---
{"body":"Sure, now works"}

--- response: 201 in 10 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-7fbf7413-b4df-49b3-8989-ca0be6b360b4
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

{"id":"msg_89285e87-66d5-4539-a1d7-47e9f6acbecb","conversationId":"cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc","sender":"qa-f55ecd91bc10","body":"Sure, now works","createdAt":"2027-01-01T09:55:10.065031815Z"}
```

## 12. POST /v1/conversations/{id}/messages

```text
#12 POST http://localhost:7070/v1/conversations/cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc/messages
correlation: qa-a570287e-9a26-429f-8a38-8fd24689b05e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a570287e-9a26-429f-8a38-8fd24689b05e
Content-Type: application/json

--- request body ---
{"body":"Calling you"}

--- response: 201 in 10 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-a570287e-9a26-429f-8a38-8fd24689b05e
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

{"id":"msg_103a1f55-7163-428a-b80f-90d339008277","conversationId":"cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc","sender":"qa-f55ecd91bc10","body":"Calling you","createdAt":"2027-01-01T09:55:10.092553644Z"}
```

## 13. GET /v1/conversations/{id}

```text
#13 GET http://localhost:7070/v1/conversations/cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc
correlation: qa-41f77bf1-e6af-4440-b63f-3ac4eb24243a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41f77bf1-e6af-4440-b63f-3ac4eb24243a
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-41f77bf1-e6af-4440-b63f-3ac4eb24243a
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

{"id":"cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc","subject":"Project kickoff","status":"open","region":"us","participants":["qa-486d54a7b014","qa-f55ecd91bc10"],"messageCount":3,"unreadCount":2,"createdAt":"2027-01-01T09:55:09.895612450Z"}
```

## 14. GET /v1/conversations/{id}/messages

```text
#14 GET http://localhost:7070/v1/conversations/cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc/messages
correlation: qa-7166e305-359a-4525-a887-51ba612657dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7166e305-359a-4525-a887-51ba612657dd
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-7166e305-359a-4525-a887-51ba612657dd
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

{"items":[{"id":"msg_aa8678ff-d3ee-43a2-a56c-1fd05a761b63","conversationId":"cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc","sender":"qa-486d54a7b014","body":"Hi Ben, got a minute?","createdAt":"2027-01-01T09:55:09.895644570Z"},{"id":"msg_89285e87-66d5-4539-a1d7-47e9f6acbecb","conversationId":"cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc","sender":"qa-f55ecd91bc10","body":"Sure, now works","createdAt":"2027-01-01T09:55:10.065031815Z"},{"id":"msg_103a1f55-7163-428a-b80f-90d339008277","conversationId":"cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc","sender":"qa-f55ecd91bc10","body":"Calling you","createdAt":"2027-01-01T09:55:10.092553644Z"}],"total":3}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-faa8a1ca-37a1-41b7-b2c4-94cb1962667d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-faa8a1ca-37a1-41b7-b2c4-94cb1962667d
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-faa8a1ca-37a1-41b7-b2c4-94cb1962667d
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

{"balance":4,"currency":"credits","accountId":"acc_a9bc8e7c-496c-48ec-a8d9-0b983e55cc57"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-533418e4-36e4-4979-9c47-2b95203de127

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-533418e4-36e4-4979-9c47-2b95203de127
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-533418e4-36e4-4979-9c47-2b95203de127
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

{"balance":3,"currency":"credits","accountId":"acc_8157b84a-45d3-4a79-b86d-405c2dd2280a"}
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-489972e3-112d-48a9-9b93-e098c3279c19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-489972e3-112d-48a9-9b93-e098c3279c19
Content-Type: application/json

--- request body ---
{"handle":"qa-9fd06e491d41","password":"****"}

--- response: 200 in 9 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-489972e3-112d-48a9-9b93-e098c3279c19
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f33aec96-d8cd-4cd0-9f35-9e6bc456b055"}
```

## 18. GET /v1/conversations/{id}

```text
#18 GET http://localhost:7070/v1/conversations/cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc
correlation: qa-55bf4146-240b-45f5-bef8-1a07bf02b211

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55bf4146-240b-45f5-bef8-1a07bf02b211
Content-Type: application/json

--- response: 403 in 7 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-55bf4146-240b-45f5-bef8-1a07bf02b211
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc","correlationId":"qa-55bf4146-240b-45f5-bef8-1a07bf02b211"}
```

## 19. GET /v1/conversations/{id}/messages

```text
#19 GET http://localhost:7070/v1/conversations/cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc/messages
correlation: qa-dc87a7cc-2913-4e74-b788-39caa82ab2e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc87a7cc-2913-4e74-b788-39caa82ab2e1
Content-Type: application/json

--- response: 403 in 12 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dc87a7cc-2913-4e74-b788-39caa82ab2e1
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc/messages","correlationId":"qa-dc87a7cc-2913-4e74-b788-39caa82ab2e1"}
```

## 20. POST /v1/conversations/{id}/messages

```text
#20 POST http://localhost:7070/v1/conversations/cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc/messages
correlation: qa-a3cb45c5-7dd9-480e-a284-39a7a1485ad1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3cb45c5-7dd9-480e-a284-39a7a1485ad1
Content-Type: application/json

--- request body ---
{"body":"Hello?"}

--- response: 403 in 7 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a3cb45c5-7dd9-480e-a284-39a7a1485ad1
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc/messages","correlationId":"qa-a3cb45c5-7dd9-480e-a284-39a7a1485ad1"}
```

## 21. GET /v1/conversations

```text
#21 GET http://localhost:7070/v1/conversations
correlation: qa-ee59347b-0e51-4e12-aed3-3d508c0e236f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee59347b-0e51-4e12-aed3-3d508c0e236f
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee59347b-0e51-4e12-aed3-3d508c0e236f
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
correlation: qa-859eab11-b9db-4dcd-8069-5eaeadb29b6f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-859eab11-b9db-4dcd-8069-5eaeadb29b6f
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-859eab11-b9db-4dcd-8069-5eaeadb29b6f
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

{"balance":5,"currency":"credits","accountId":"acc_f33aec96-d8cd-4cd0-9f35-9e6bc456b055"}
```

## 23. POST /v1/conversations/{id}/close

```text
#23 POST http://localhost:7070/v1/conversations/cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc/close
correlation: qa-e0f57e62-9302-47ed-9ffe-c880596ca744

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0f57e62-9302-47ed-9ffe-c880596ca744
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0f57e62-9302-47ed-9ffe-c880596ca744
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

{"id":"cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-486d54a7b014","qa-f55ecd91bc10"],"messageCount":3,"unreadCount":2,"createdAt":"2027-01-01T09:55:09.895612450Z","closedAt":"2027-01-01T09:55:10.383632868Z"}
```

## 24. POST /v1/conversations/{id}/close

```text
#24 POST http://localhost:7070/v1/conversations/cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc/close
correlation: qa-eeea0542-3f4f-4276-9f01-d514f2b939e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eeea0542-3f4f-4276-9f01-d514f2b939e7
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-eeea0542-3f4f-4276-9f01-d514f2b939e7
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

{"id":"cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-486d54a7b014","qa-f55ecd91bc10"],"messageCount":3,"unreadCount":2,"createdAt":"2027-01-01T09:55:09.895612450Z","closedAt":"2027-01-01T09:55:10.383632868Z"}
```

## 25. GET /v1/conversations/{id}/messages

```text
#25 GET http://localhost:7070/v1/conversations/cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc/messages
correlation: qa-fec53f61-ee9e-4d78-ab87-32b017bdf02a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fec53f61-ee9e-4d78-ab87-32b017bdf02a
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-fec53f61-ee9e-4d78-ab87-32b017bdf02a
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

{"items":[{"id":"msg_aa8678ff-d3ee-43a2-a56c-1fd05a761b63","conversationId":"cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc","sender":"qa-486d54a7b014","body":"Hi Ben, got a minute?","createdAt":"2027-01-01T09:55:09.895644570Z"},{"id":"msg_89285e87-66d5-4539-a1d7-47e9f6acbecb","conversationId":"cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc","sender":"qa-f55ecd91bc10","body":"Sure, now works","createdAt":"2027-01-01T09:55:10.065031815Z"},{"id":"msg_103a1f55-7163-428a-b80f-90d339008277","conversationId":"cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc","sender":"qa-f55ecd91bc10","body":"Calling you","createdAt":"2027-01-01T09:55:10.092553644Z"}],"total":3}
```

## 26. POST /v1/conversations/{id}/messages

```text
#26 POST http://localhost:7070/v1/conversations/cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc/messages
correlation: qa-c27918df-d786-493c-a27d-37abda6fce40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c27918df-d786-493c-a27d-37abda6fce40
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c27918df-d786-493c-a27d-37abda6fce40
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_22eb5e4b-29bf-464e-9494-88f8a5d56bdc/messages","correlationId":"qa-c27918df-d786-493c-a27d-37abda6fce40"}
```

## 27. GET /v1/credits/balance

```text
#27 GET http://localhost:7070/v1/credits/balance
correlation: qa-7adcb6c4-d495-4baf-b974-3c8a84ba08e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7adcb6c4-d495-4baf-b974-3c8a84ba08e8
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-7adcb6c4-d495-4baf-b974-3c8a84ba08e8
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

{"balance":3,"currency":"credits","accountId":"acc_8157b84a-45d3-4a79-b86d-405c2dd2280a"}
```

## 28. DELETE /v1/accounts/me

```text
#28 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4bc20596-167f-4481-a85c-7b78fc8ae84d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4bc20596-167f-4481-a85c-7b78fc8ae84d
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4bc20596-167f-4481-a85c-7b78fc8ae84d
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
correlation: qa-405843e7-3c38-48e1-9234-387ff1363425

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-405843e7-3c38-48e1-9234-387ff1363425
Content-Type: application/json

--- request body ---
{"handle":"qa-9fd06e491d41","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-405843e7-3c38-48e1-9234-387ff1363425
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-405843e7-3c38-48e1-9234-387ff1363425"}
```

## 30. DELETE /v1/accounts/me

```text
#30 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-327e68a7-5e81-48c2-889e-7a2d0010e6d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-327e68a7-5e81-48c2-889e-7a2d0010e6d1
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-327e68a7-5e81-48c2-889e-7a2d0010e6d1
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
correlation: qa-9f81e4e6-95dd-4953-a8be-0f26fd2b74e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f81e4e6-95dd-4953-a8be-0f26fd2b74e6
Content-Type: application/json

--- request body ---
{"handle":"qa-f55ecd91bc10","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9f81e4e6-95dd-4953-a8be-0f26fd2b74e6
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9f81e4e6-95dd-4953-a8be-0f26fd2b74e6"}
```

## 32. DELETE /v1/accounts/me

```text
#32 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0f0d7c49-f951-4067-8493-043241fd3923

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f0d7c49-f951-4067-8493-043241fd3923
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0f0d7c49-f951-4067-8493-043241fd3923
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
correlation: qa-e544f921-e718-4706-ae63-3d6ba44253a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e544f921-e718-4706-ae63-3d6ba44253a2
Content-Type: application/json

--- request body ---
{"handle":"qa-486d54a7b014","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 01 Jan 2027 09:55:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e544f921-e718-4706-ae63-3d6ba44253a2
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e544f921-e718-4706-ae63-3d6ba44253a2"}
```
