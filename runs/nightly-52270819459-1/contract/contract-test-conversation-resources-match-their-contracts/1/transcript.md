# Transcript: Conversation, message, page and read-state match their schemas

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#conversationResourcesMatchTheirContracts` |
| Features | FEAT-CONTRACT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 14 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-27a6a38b-01f5-42ce-8646-3dd807cb3778` |
| 2 | `POST /v1/accounts` | 201 | 17 | `qa-c5b49009-eca6-4333-b062-f45b86a60f06` |
| 3 | `POST /v1/auth/token` | 200 | 13 | `qa-a4cf3470-2a7a-4757-a9e8-0af3e82a53a0` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-cf0e3745-7ef1-4446-ad5c-3f464d24f341` |
| 5 | `GET /v1/conversations` | 200 | 21 | `qa-bf2d94aa-9b91-4c70-9371-325c2d385bd0` |
| 6 | `GET /v1/conversations/{id}` | 200 | 8 | `qa-03f4d494-8a4e-443f-a4b1-4f76daf6f961` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 15 | `qa-23cb5a0b-1b54-4232-8250-cdfa1ae83efe` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 7 | `qa-d226f941-515b-48a0-8233-dd5b3b38f1ff` |
| 9 | `POST /v1/auth/token` | 200 | 11 | `qa-453bbe49-38e3-4cbd-9112-2f9c73e3062e` |
| 10 | `POST /v1/conversations/{id}/read` | 200 | 12 | `qa-05d6278a-a3d9-49bd-9cc2-47336869aaee` |
| 11 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-bfa83100-dc67-4793-99f0-dbe0628f71f3` |
| 12 | `POST /v1/auth/token` | 401 | 11 | `qa-2bde2bff-848a-4a76-8bb4-c39ad39ea58c` |
| 13 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-5e434dbd-73a9-4bf5-9a62-84a1ae458d54` |
| 14 | `POST /v1/auth/token` | 401 | 5 | `qa-3fe547fd-43dd-4ee1-86b0-f719cb9c97d1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-27a6a38b-01f5-42ce-8646-3dd807cb3778

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27a6a38b-01f5-42ce-8646-3dd807cb3778
Content-Type: application/json

--- request body ---
{"handle":"qa-e8423a7a2132","displayName":"QA e8423a7a2132","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-27a6a38b-01f5-42ce-8646-3dd807cb3778
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 286
RateLimit-Reset: 7
Location: /v1/accounts/qa-e8423a7a2132
X-Served-Region: eu
Content-Length: 181

{"id":"acc_75ae6966-8dfc-4c4d-b1f7-30e9a71a04c3","handle":"qa-e8423a7a2132","displayName":"QA e8423a7a2132","region":"eu","role":"user","createdAt":"2026-12-28T09:57:26.842853786Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c5b49009-eca6-4333-b062-f45b86a60f06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5b49009-eca6-4333-b062-f45b86a60f06
Content-Type: application/json

--- request body ---
{"handle":"qa-a6331e884894","displayName":"QA a6331e884894","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5b49009-eca6-4333-b062-f45b86a60f06
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 284
RateLimit-Reset: 7
Location: /v1/accounts/qa-a6331e884894
X-Served-Region: eu
Content-Length: 181

{"id":"acc_16d04f21-4b84-4010-922a-ae6e2d0bc14f","handle":"qa-a6331e884894","displayName":"QA a6331e884894","region":"eu","role":"user","createdAt":"2026-12-28T09:57:26.866293321Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a4cf3470-2a7a-4757-a9e8-0af3e82a53a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4cf3470-2a7a-4757-a9e8-0af3e82a53a0
Content-Type: application/json

--- request body ---
{"handle":"qa-e8423a7a2132","password":"****"}

--- response: 200 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4cf3470-2a7a-4757-a9e8-0af3e82a53a0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 283
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_75ae6966-8dfc-4c4d-b1f7-30e9a71a04c3"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-cf0e3745-7ef1-4446-ad5c-3f464d24f341

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf0e3745-7ef1-4446-ad5c-3f464d24f341
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a6331e884894","subject":"Contract check","message":"Hello"}

--- response: 201 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf0e3745-7ef1-4446-ad5c-3f464d24f341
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
Location: /v1/conversations/cnv_36efb777-49b4-49e8-ab54-deaea1092fd9
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_36efb777-49b4-49e8-ab54-deaea1092fd9","subject":"Contract check","status":"open","region":"eu","participants":["qa-e8423a7a2132","qa-a6331e884894"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:26.902740336Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-bf2d94aa-9b91-4c70-9371-325c2d385bd0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf2d94aa-9b91-4c70-9371-325c2d385bd0
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf2d94aa-9b91-4c70-9371-325c2d385bd0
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
Content-Length: 259

{"items":[{"id":"cnv_36efb777-49b4-49e8-ab54-deaea1092fd9","subject":"Contract check","status":"open","region":"eu","participants":["qa-e8423a7a2132","qa-a6331e884894"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:26.902740336Z"}],"total":1}
```

## 6. GET /v1/conversations/{id}

```text
#6 GET http://localhost:7070/v1/conversations/cnv_36efb777-49b4-49e8-ab54-deaea1092fd9
correlation: qa-03f4d494-8a4e-443f-a4b1-4f76daf6f961

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03f4d494-8a4e-443f-a4b1-4f76daf6f961
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-03f4d494-8a4e-443f-a4b1-4f76daf6f961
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
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_36efb777-49b4-49e8-ab54-deaea1092fd9","subject":"Contract check","status":"open","region":"eu","participants":["qa-e8423a7a2132","qa-a6331e884894"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:26.902740336Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_36efb777-49b4-49e8-ab54-deaea1092fd9/messages
correlation: qa-23cb5a0b-1b54-4232-8250-cdfa1ae83efe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23cb5a0b-1b54-4232-8250-cdfa1ae83efe
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-23cb5a0b-1b54-4232-8250-cdfa1ae83efe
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
Content-Length: 197

{"id":"msg_ba578e5d-9b06-4a90-a881-bbb44e20f99c","conversationId":"cnv_36efb777-49b4-49e8-ab54-deaea1092fd9","sender":"qa-e8423a7a2132","body":"Second","createdAt":"2026-12-28T09:57:26.991629947Z"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_36efb777-49b4-49e8-ab54-deaea1092fd9/messages
correlation: qa-d226f941-515b-48a0-8233-dd5b3b38f1ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d226f941-515b-48a0-8233-dd5b3b38f1ff
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-d226f941-515b-48a0-8233-dd5b3b38f1ff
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
Content-Length: 416

{"items":[{"id":"msg_79cf3b65-c286-4dd9-ba07-f2b5cc1e5b94","conversationId":"cnv_36efb777-49b4-49e8-ab54-deaea1092fd9","sender":"qa-e8423a7a2132","body":"Hello","createdAt":"2026-12-28T09:57:26.902745945Z"},{"id":"msg_ba578e5d-9b06-4a90-a881-bbb44e20f99c","conversationId":"cnv_36efb777-49b4-49e8-ab54-deaea1092fd9","sender":"qa-e8423a7a2132","body":"Second","createdAt":"2026-12-28T09:57:26.991629947Z"}],"total":2}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-453bbe49-38e3-4cbd-9112-2f9c73e3062e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-453bbe49-38e3-4cbd-9112-2f9c73e3062e
Content-Type: application/json

--- request body ---
{"handle":"qa-a6331e884894","password":"****"}

--- response: 200 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-453bbe49-38e3-4cbd-9112-2f9c73e3062e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 276
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_16d04f21-4b84-4010-922a-ae6e2d0bc14f"}
```

## 10. POST /v1/conversations/{id}/read

```text
#10 POST http://localhost:7070/v1/conversations/cnv_36efb777-49b4-49e8-ab54-deaea1092fd9/read
correlation: qa-05d6278a-a3d9-49bd-9cc2-47336869aaee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05d6278a-a3d9-49bd-9cc2-47336869aaee
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-05d6278a-a3d9-49bd-9cc2-47336869aaee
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
Content-Length: 77

{"conversationId":"cnv_36efb777-49b4-49e8-ab54-deaea1092fd9","unreadCount":0}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bfa83100-dc67-4793-99f0-dbe0628f71f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfa83100-dc67-4793-99f0-dbe0628f71f3
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bfa83100-dc67-4793-99f0-dbe0628f71f3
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
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-2bde2bff-848a-4a76-8bb4-c39ad39ea58c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2bde2bff-848a-4a76-8bb4-c39ad39ea58c
Content-Type: application/json

--- request body ---
{"handle":"qa-a6331e884894","password":"****"}

--- response: 401 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2bde2bff-848a-4a76-8bb4-c39ad39ea58c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 274
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2bde2bff-848a-4a76-8bb4-c39ad39ea58c"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5e434dbd-73a9-4bf5-9a62-84a1ae458d54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e434dbd-73a9-4bf5-9a62-84a1ae458d54
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5e434dbd-73a9-4bf5-9a62-84a1ae458d54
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
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-3fe547fd-43dd-4ee1-86b0-f719cb9c97d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3fe547fd-43dd-4ee1-86b0-f719cb9c97d1
Content-Type: application/json

--- request body ---
{"handle":"qa-e8423a7a2132","password":"****"}

--- response: 401 in 5 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3fe547fd-43dd-4ee1-86b0-f719cb9c97d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 273
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3fe547fd-43dd-4ee1-86b0-f719cb9c97d1"}
```
