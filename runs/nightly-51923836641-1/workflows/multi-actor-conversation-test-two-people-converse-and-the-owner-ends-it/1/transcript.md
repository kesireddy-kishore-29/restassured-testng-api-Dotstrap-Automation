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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-f45b8fdb-6395-4001-a314-939963ef221a` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-fed3f806-d2a4-41d8-bac4-7845a8d57f43` |
| 3 | `POST /v1/accounts` | 201 | 21 | `qa-67826cb5-ae63-44be-af5a-ac3093095302` |
| 4 | `POST /v1/auth/token` | 200 | 19 | `qa-f5351a9d-dc23-458f-a1f4-81991bcee0cd` |
| 5 | `POST /v1/conversations` | 201 | 16 | `qa-dcf54c1f-9864-4abb-9c02-996ade8a145e` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-cacbf9b2-3cf9-4b33-9869-06e8ad7063e5` |
| 7 | `GET /v1/conversations` | 200 | 18 | `qa-ed2a69dc-045e-414d-9043-94b712487f83` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 25 | `qa-82386679-b41b-4d26-8239-6af2781be5fd` |
| 9 | `POST /v1/conversations/{id}/read` | 200 | 14 | `qa-b600136c-e1ab-475c-a24b-e909fe5318f0` |
| 10 | `GET /v1/conversations/{id}` | 200 | 10 | `qa-c5c7d3d4-6658-4a57-9457-d77e191df9f1` |
| 11 | `POST /v1/conversations/{id}/messages` | 201 | 22 | `qa-a1f4c9ed-c80a-444f-b2b2-de0d009e07de` |
| 12 | `POST /v1/conversations/{id}/messages` | 201 | 16 | `qa-9f354e94-5e0e-4b81-93fd-d849e6918baf` |
| 13 | `GET /v1/conversations/{id}` | 200 | 12 | `qa-e0d60c65-3474-42f0-b637-a99e18238eba` |
| 14 | `GET /v1/conversations/{id}/messages` | 200 | 10 | `qa-5c8939ec-b58e-4a5b-b709-459b26ad833c` |
| 15 | `GET /v1/credits/balance` | 200 | 10 | `qa-2b767659-928b-44cf-a15e-0909ffd7a701` |
| 16 | `GET /v1/credits/balance` | 200 | 9 | `qa-336aaa2b-8423-4e5e-bdca-998140190acb` |
| 17 | `POST /v1/auth/token` | 200 | 9 | `qa-7f117c89-7dcd-4dcc-9a4a-f1289b9ae245` |
| 18 | `GET /v1/conversations/{id}` | 403 | 7 | `qa-371f4030-fbe0-4f86-becf-a818b0471bfa` |
| 19 | `GET /v1/conversations/{id}/messages` | 403 | 14 | `qa-0c8dec45-e02b-4da2-a05d-00c304a33ec8` |
| 20 | `POST /v1/conversations/{id}/messages` | 403 | 7 | `qa-d967f4dd-8866-4aaf-a507-4393edfe1a57` |
| 21 | `GET /v1/conversations` | 200 | 6 | `qa-b8423a15-35cc-4db4-8225-d33b70a50bf4` |
| 22 | `GET /v1/credits/balance` | 200 | 8 | `qa-bb57455e-9b16-4c72-a40a-8dcf9ef91f5d` |
| 23 | `POST /v1/conversations/{id}/close` | 200 | 6 | `qa-1f21a248-eeab-46ff-9704-e72b9f7b5fb3` |
| 24 | `POST /v1/conversations/{id}/close` | 200 | 7 | `qa-d7244cc1-d1a6-4bc5-966c-b5ca9f9892e4` |
| 25 | `GET /v1/conversations/{id}/messages` | 200 | 5 | `qa-481f5ed9-ebf0-4fca-9dfe-9d81c36a39b0` |
| 26 | `POST /v1/conversations/{id}/messages` | 409 | 7 | `qa-d7ca50bd-a2b8-48b2-afdd-fe204fc77838` |
| 27 | `GET /v1/credits/balance` | 200 | 5 | `qa-c353abe4-78ef-45c8-afb5-ea8a97aa3eb2` |
| 28 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-7491c357-786e-48d0-aa5b-1d6fbc774054` |
| 29 | `POST /v1/auth/token` | 401 | 5 | `qa-4c449306-d30b-44e1-9fb9-dc6d314c9c17` |
| 30 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-7e63233b-3101-43ec-aac5-3052cb042090` |
| 31 | `POST /v1/auth/token` | 401 | 5 | `qa-f2d4ce65-33c4-458e-98e3-9624e3f8c21d` |
| 32 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-a52f6ab0-1af5-4a10-9db8-c63e4b1d1952` |
| 33 | `POST /v1/auth/token` | 401 | 5 | `qa-d4d3aa92-ba84-47fd-b9f8-23a4c1824380` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f45b8fdb-6395-4001-a314-939963ef221a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f45b8fdb-6395-4001-a314-939963ef221a
Content-Type: application/json

--- request body ---
{"handle":"qa-def42811d0b9","displayName":"QA def42811d0b9","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-f45b8fdb-6395-4001-a314-939963ef221a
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
Location: /v1/accounts/qa-def42811d0b9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0b01c5e7-bcce-4c21-968a-5187e67d316f","handle":"qa-def42811d0b9","displayName":"QA def42811d0b9","region":"eu","role":"user","createdAt":"2026-12-26T08:47:54.088091157Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-fed3f806-d2a4-41d8-bac4-7845a8d57f43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fed3f806-d2a4-41d8-bac4-7845a8d57f43
Content-Type: application/json

--- request body ---
{"handle":"qa-9196ed00b565","displayName":"QA 9196ed00b565","password":"****","region":"us"}

--- response: 201 in 25 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-fed3f806-d2a4-41d8-bac4-7845a8d57f43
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
Location: /v1/accounts/qa-9196ed00b565
X-Served-Region: us
Content-Length: 181

{"id":"acc_77439283-45d8-4588-938e-6667298d5634","handle":"qa-9196ed00b565","displayName":"QA 9196ed00b565","region":"us","role":"user","createdAt":"2026-12-26T08:47:54.116681433Z"}
```

## 3. POST /v1/accounts

```text
#3 POST http://localhost:7070/v1/accounts
correlation: qa-67826cb5-ae63-44be-af5a-ac3093095302

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67826cb5-ae63-44be-af5a-ac3093095302
Content-Type: application/json

--- request body ---
{"handle":"qa-3f956d915202","displayName":"QA 3f956d915202","password":"****","region":"in"}

--- response: 201 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-67826cb5-ae63-44be-af5a-ac3093095302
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
Location: /v1/accounts/qa-3f956d915202
X-Served-Region: in
Content-Length: 181

{"id":"acc_fc3d6c22-82e9-44ab-9450-4df414cbd183","handle":"qa-3f956d915202","displayName":"QA 3f956d915202","region":"in","role":"user","createdAt":"2026-12-26T08:47:54.156386382Z"}
```

## 4. POST /v1/auth/token

```text
#4 POST http://localhost:7070/v1/auth/token
correlation: qa-f5351a9d-dc23-458f-a1f4-81991bcee0cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5351a9d-dc23-458f-a1f4-81991bcee0cd
Content-Type: application/json

--- request body ---
{"handle":"qa-def42811d0b9","password":"****"}

--- response: 200 in 19 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-f5351a9d-dc23-458f-a1f4-81991bcee0cd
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0b01c5e7-bcce-4c21-968a-5187e67d316f"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-dcf54c1f-9864-4abb-9c02-996ade8a145e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcf54c1f-9864-4abb-9c02-996ade8a145e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9196ed00b565","subject":"Project kickoff","message":"Hi Ben, got a minute?"}

--- response: 201 in 16 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-dcf54c1f-9864-4abb-9c02-996ade8a145e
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
Location: /v1/conversations/cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3
X-Data-Region: us
Content-Length: 238

{"id":"cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3","subject":"Project kickoff","status":"open","region":"us","participants":["qa-def42811d0b9","qa-9196ed00b565"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:54.226781880Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-cacbf9b2-3cf9-4b33-9869-06e8ad7063e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cacbf9b2-3cf9-4b33-9869-06e8ad7063e5
Content-Type: application/json

--- request body ---
{"handle":"qa-9196ed00b565","password":"****"}

--- response: 200 in 16 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-cacbf9b2-3cf9-4b33-9869-06e8ad7063e5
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_77439283-45d8-4588-938e-6667298d5634"}
```

## 7. GET /v1/conversations

```text
#7 GET http://localhost:7070/v1/conversations
correlation: qa-ed2a69dc-045e-414d-9043-94b712487f83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed2a69dc-045e-414d-9043-94b712487f83
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed2a69dc-045e-414d-9043-94b712487f83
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

{"items":[{"id":"cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3","subject":"Project kickoff","status":"open","region":"us","participants":["qa-def42811d0b9","qa-9196ed00b565"],"messageCount":1,"unreadCount":1,"createdAt":"2026-12-26T08:47:54.226781880Z"}],"total":1}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3/messages
correlation: qa-82386679-b41b-4d26-8239-6af2781be5fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82386679-b41b-4d26-8239-6af2781be5fd
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-82386679-b41b-4d26-8239-6af2781be5fd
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

{"items":[{"id":"msg_20d545f6-e236-40aa-99de-7c8313bfc581","conversationId":"cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3","sender":"qa-def42811d0b9","body":"Hi Ben, got a minute?","createdAt":"2026-12-26T08:47:54.226808710Z"}],"total":1}
```

## 9. POST /v1/conversations/{id}/read

```text
#9 POST http://localhost:7070/v1/conversations/cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3/read
correlation: qa-b600136c-e1ab-475c-a24b-e909fe5318f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b600136c-e1ab-475c-a24b-e909fe5318f0
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-b600136c-e1ab-475c-a24b-e909fe5318f0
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

{"conversationId":"cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3","unreadCount":0}
```

## 10. GET /v1/conversations/{id}

```text
#10 GET http://localhost:7070/v1/conversations/cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3
correlation: qa-c5c7d3d4-6658-4a57-9457-d77e191df9f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5c7d3d4-6658-4a57-9457-d77e191df9f1
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5c7d3d4-6658-4a57-9457-d77e191df9f1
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

{"id":"cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3","subject":"Project kickoff","status":"open","region":"us","participants":["qa-def42811d0b9","qa-9196ed00b565"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:54.226781880Z"}
```

## 11. POST /v1/conversations/{id}/messages

```text
#11 POST http://localhost:7070/v1/conversations/cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3/messages
correlation: qa-a1f4c9ed-c80a-444f-b2b2-de0d009e07de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1f4c9ed-c80a-444f-b2b2-de0d009e07de
Content-Type: application/json

--- request body ---
{"body":"Sure, now works"}

--- response: 201 in 22 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-a1f4c9ed-c80a-444f-b2b2-de0d009e07de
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

{"id":"msg_5e4daf93-25d5-4417-86ee-9e87b8510b23","conversationId":"cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3","sender":"qa-9196ed00b565","body":"Sure, now works","createdAt":"2026-12-26T08:47:54.470027757Z"}
```

## 12. POST /v1/conversations/{id}/messages

```text
#12 POST http://localhost:7070/v1/conversations/cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3/messages
correlation: qa-9f354e94-5e0e-4b81-93fd-d849e6918baf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f354e94-5e0e-4b81-93fd-d849e6918baf
Content-Type: application/json

--- request body ---
{"body":"Calling you"}

--- response: 201 in 16 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f354e94-5e0e-4b81-93fd-d849e6918baf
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

{"id":"msg_74885899-656b-48bb-892d-b50be86174e8","conversationId":"cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3","sender":"qa-9196ed00b565","body":"Calling you","createdAt":"2026-12-26T08:47:54.513039446Z"}
```

## 13. GET /v1/conversations/{id}

```text
#13 GET http://localhost:7070/v1/conversations/cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3
correlation: qa-e0d60c65-3474-42f0-b637-a99e18238eba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0d60c65-3474-42f0-b637-a99e18238eba
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0d60c65-3474-42f0-b637-a99e18238eba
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

{"id":"cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3","subject":"Project kickoff","status":"open","region":"us","participants":["qa-def42811d0b9","qa-9196ed00b565"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-26T08:47:54.226781880Z"}
```

## 14. GET /v1/conversations/{id}/messages

```text
#14 GET http://localhost:7070/v1/conversations/cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3/messages
correlation: qa-5c8939ec-b58e-4a5b-b709-459b26ad833c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c8939ec-b58e-4a5b-b709-459b26ad833c
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c8939ec-b58e-4a5b-b709-459b26ad833c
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

{"items":[{"id":"msg_20d545f6-e236-40aa-99de-7c8313bfc581","conversationId":"cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3","sender":"qa-def42811d0b9","body":"Hi Ben, got a minute?","createdAt":"2026-12-26T08:47:54.226808710Z"},{"id":"msg_5e4daf93-25d5-4417-86ee-9e87b8510b23","conversationId":"cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3","sender":"qa-9196ed00b565","body":"Sure, now works","createdAt":"2026-12-26T08:47:54.470027757Z"},{"id":"msg_74885899-656b-48bb-892d-b50be86174e8","conversationId":"cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3","sender":"qa-9196ed00b565","body":"Calling you","createdAt":"2026-12-26T08:47:54.513039446Z"}],"total":3}
```

## 15. GET /v1/credits/balance

```text
#15 GET http://localhost:7070/v1/credits/balance
correlation: qa-2b767659-928b-44cf-a15e-0909ffd7a701

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2b767659-928b-44cf-a15e-0909ffd7a701
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-2b767659-928b-44cf-a15e-0909ffd7a701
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

{"balance":4,"currency":"credits","accountId":"acc_0b01c5e7-bcce-4c21-968a-5187e67d316f"}
```

## 16. GET /v1/credits/balance

```text
#16 GET http://localhost:7070/v1/credits/balance
correlation: qa-336aaa2b-8423-4e5e-bdca-998140190acb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-336aaa2b-8423-4e5e-bdca-998140190acb
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-336aaa2b-8423-4e5e-bdca-998140190acb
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

{"balance":3,"currency":"credits","accountId":"acc_77439283-45d8-4588-938e-6667298d5634"}
```

## 17. POST /v1/auth/token

```text
#17 POST http://localhost:7070/v1/auth/token
correlation: qa-7f117c89-7dcd-4dcc-9a4a-f1289b9ae245

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f117c89-7dcd-4dcc-9a4a-f1289b9ae245
Content-Type: application/json

--- request body ---
{"handle":"qa-3f956d915202","password":"****"}

--- response: 200 in 9 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-7f117c89-7dcd-4dcc-9a4a-f1289b9ae245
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fc3d6c22-82e9-44ab-9450-4df414cbd183"}
```

## 18. GET /v1/conversations/{id}

```text
#18 GET http://localhost:7070/v1/conversations/cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3
correlation: qa-371f4030-fbe0-4f86-becf-a818b0471bfa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-371f4030-fbe0-4f86-becf-a818b0471bfa
Content-Type: application/json

--- response: 403 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-371f4030-fbe0-4f86-becf-a818b0471bfa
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3","correlationId":"qa-371f4030-fbe0-4f86-becf-a818b0471bfa"}
```

## 19. GET /v1/conversations/{id}/messages

```text
#19 GET http://localhost:7070/v1/conversations/cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3/messages
correlation: qa-0c8dec45-e02b-4da2-a05d-00c304a33ec8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c8dec45-e02b-4da2-a05d-00c304a33ec8
Content-Type: application/json

--- response: 403 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0c8dec45-e02b-4da2-a05d-00c304a33ec8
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3/messages","correlationId":"qa-0c8dec45-e02b-4da2-a05d-00c304a33ec8"}
```

## 20. POST /v1/conversations/{id}/messages

```text
#20 POST http://localhost:7070/v1/conversations/cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3/messages
correlation: qa-d967f4dd-8866-4aaf-a507-4393edfe1a57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d967f4dd-8866-4aaf-a507-4393edfe1a57
Content-Type: application/json

--- request body ---
{"body":"Hello?"}

--- response: 403 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d967f4dd-8866-4aaf-a507-4393edfe1a57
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

{"type":"https://reference-service.example/problems/forbidden","title":"Forbidden","status":403,"detail":"You are not a participant in this conversation.","instance":"/v1/conversations/cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3/messages","correlationId":"qa-d967f4dd-8866-4aaf-a507-4393edfe1a57"}
```

## 21. GET /v1/conversations

```text
#21 GET http://localhost:7070/v1/conversations
correlation: qa-b8423a15-35cc-4db4-8225-d33b70a50bf4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8423a15-35cc-4db4-8225-d33b70a50bf4
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-b8423a15-35cc-4db4-8225-d33b70a50bf4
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
correlation: qa-bb57455e-9b16-4c72-a40a-8dcf9ef91f5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb57455e-9b16-4c72-a40a-8dcf9ef91f5d
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb57455e-9b16-4c72-a40a-8dcf9ef91f5d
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

{"balance":5,"currency":"credits","accountId":"acc_fc3d6c22-82e9-44ab-9450-4df414cbd183"}
```

## 23. POST /v1/conversations/{id}/close

```text
#23 POST http://localhost:7070/v1/conversations/cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3/close
correlation: qa-1f21a248-eeab-46ff-9704-e72b9f7b5fb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f21a248-eeab-46ff-9704-e72b9f7b5fb3
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f21a248-eeab-46ff-9704-e72b9f7b5fb3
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

{"id":"cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-def42811d0b9","qa-9196ed00b565"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-26T08:47:54.226781880Z","closedAt":"2026-12-26T08:47:55.178240384Z"}
```

## 24. POST /v1/conversations/{id}/close

```text
#24 POST http://localhost:7070/v1/conversations/cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3/close
correlation: qa-d7244cc1-d1a6-4bc5-966c-b5ca9f9892e4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7244cc1-d1a6-4bc5-966c-b5ca9f9892e4
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-d7244cc1-d1a6-4bc5-966c-b5ca9f9892e4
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

{"id":"cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3","subject":"Project kickoff","status":"closed","region":"us","participants":["qa-def42811d0b9","qa-9196ed00b565"],"messageCount":3,"unreadCount":2,"createdAt":"2026-12-26T08:47:54.226781880Z","closedAt":"2026-12-26T08:47:55.178240384Z"}
```

## 25. GET /v1/conversations/{id}/messages

```text
#25 GET http://localhost:7070/v1/conversations/cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3/messages
correlation: qa-481f5ed9-ebf0-4fca-9dfe-9d81c36a39b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-481f5ed9-ebf0-4fca-9dfe-9d81c36a39b0
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-481f5ed9-ebf0-4fca-9dfe-9d81c36a39b0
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

{"items":[{"id":"msg_20d545f6-e236-40aa-99de-7c8313bfc581","conversationId":"cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3","sender":"qa-def42811d0b9","body":"Hi Ben, got a minute?","createdAt":"2026-12-26T08:47:54.226808710Z"},{"id":"msg_5e4daf93-25d5-4417-86ee-9e87b8510b23","conversationId":"cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3","sender":"qa-9196ed00b565","body":"Sure, now works","createdAt":"2026-12-26T08:47:54.470027757Z"},{"id":"msg_74885899-656b-48bb-892d-b50be86174e8","conversationId":"cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3","sender":"qa-9196ed00b565","body":"Calling you","createdAt":"2026-12-26T08:47:54.513039446Z"}],"total":3}
```

## 26. POST /v1/conversations/{id}/messages

```text
#26 POST http://localhost:7070/v1/conversations/cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3/messages
correlation: qa-d7ca50bd-a2b8-48b2-afdd-fe204fc77838

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d7ca50bd-a2b8-48b2-afdd-fe204fc77838
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d7ca50bd-a2b8-48b2-afdd-fe204fc77838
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_c1c5556b-da74-4d43-b1cd-d86ba23583e3/messages","correlationId":"qa-d7ca50bd-a2b8-48b2-afdd-fe204fc77838"}
```

## 27. GET /v1/credits/balance

```text
#27 GET http://localhost:7070/v1/credits/balance
correlation: qa-c353abe4-78ef-45c8-afb5-ea8a97aa3eb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c353abe4-78ef-45c8-afb5-ea8a97aa3eb2
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-c353abe4-78ef-45c8-afb5-ea8a97aa3eb2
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

{"balance":3,"currency":"credits","accountId":"acc_77439283-45d8-4588-938e-6667298d5634"}
```

## 28. DELETE /v1/accounts/me

```text
#28 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7491c357-786e-48d0-aa5b-1d6fbc774054

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7491c357-786e-48d0-aa5b-1d6fbc774054
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7491c357-786e-48d0-aa5b-1d6fbc774054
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
correlation: qa-4c449306-d30b-44e1-9fb9-dc6d314c9c17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c449306-d30b-44e1-9fb9-dc6d314c9c17
Content-Type: application/json

--- request body ---
{"handle":"qa-3f956d915202","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4c449306-d30b-44e1-9fb9-dc6d314c9c17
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4c449306-d30b-44e1-9fb9-dc6d314c9c17"}
```

## 30. DELETE /v1/accounts/me

```text
#30 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7e63233b-3101-43ec-aac5-3052cb042090

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e63233b-3101-43ec-aac5-3052cb042090
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7e63233b-3101-43ec-aac5-3052cb042090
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
correlation: qa-f2d4ce65-33c4-458e-98e3-9624e3f8c21d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2d4ce65-33c4-458e-98e3-9624e3f8c21d
Content-Type: application/json

--- request body ---
{"handle":"qa-9196ed00b565","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f2d4ce65-33c4-458e-98e3-9624e3f8c21d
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f2d4ce65-33c4-458e-98e3-9624e3f8c21d"}
```

## 32. DELETE /v1/accounts/me

```text
#32 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a52f6ab0-1af5-4a10-9db8-c63e4b1d1952

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a52f6ab0-1af5-4a10-9db8-c63e4b1d1952
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a52f6ab0-1af5-4a10-9db8-c63e4b1d1952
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
correlation: qa-d4d3aa92-ba84-47fd-b9f8-23a4c1824380

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4d3aa92-ba84-47fd-b9f8-23a4c1824380
Content-Type: application/json

--- request body ---
{"handle":"qa-def42811d0b9","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d4d3aa92-ba84-47fd-b9f8-23a4c1824380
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d4d3aa92-ba84-47fd-b9f8-23a4c1824380"}
```
