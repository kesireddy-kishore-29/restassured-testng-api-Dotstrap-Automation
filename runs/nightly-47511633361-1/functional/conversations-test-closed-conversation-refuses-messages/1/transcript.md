# Transcript: A closed conversation refuses new messages with 409

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.ConversationsTest#closedConversationRefusesMessages` |
| Features | FEAT-CONV-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 361 | `qa-14c31b00-09ad-457a-a61b-ae4381251409` |
| 2 | `POST /v1/accounts` | 201 | 23 | `qa-0add2205-cd13-4cca-ae18-1742d6d05185` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-5f271d6b-b243-4b2c-802d-0b346a102f58` |
| 4 | `POST /v1/conversations` | 201 | 36 | `qa-24bfd816-5d58-41aa-8e57-92283fd01d7e` |
| 5 | `POST /v1/conversations/{id}/close` | 200 | 36 | `qa-9af1470d-e43c-4862-946f-01c561e5efbc` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-47c3dcd1-c46f-4b66-b77a-a11f0f47aade` |
| 7 | `POST /v1/conversations/{id}/messages` | 409 | 11 | `qa-d207f112-9982-4695-99c9-05ffd1509904` |
| 8 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-3c9e0132-9aec-4ab7-b58e-55cd6347f679` |
| 9 | `POST /v1/auth/token` | 401 | 4 | `qa-91117f58-c4a4-41ce-92e5-476c5bf7a683` |
| 10 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-f147edb5-e2d5-4246-bdd8-8296424640a2` |
| 11 | `POST /v1/auth/token` | 401 | 4 | `qa-60a1904b-f992-472c-a2a1-5d1c03222653` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-14c31b00-09ad-457a-a61b-ae4381251409

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14c31b00-09ad-457a-a61b-ae4381251409
Content-Type: application/json

--- request body ---
{"handle":"qa-c0e9afaa6064","displayName":"QA c0e9afaa6064","password":"****","region":"eu"}

--- response: 201 in 361 ms ---
Date: Sat, 05 Dec 2026 10:53:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-14c31b00-09ad-457a-a61b-ae4381251409
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-c0e9afaa6064
X-Served-Region: eu
Content-Length: 181

{"id":"acc_59eba61f-ee3f-45a7-ae47-f984fbf76cea","handle":"qa-c0e9afaa6064","displayName":"QA c0e9afaa6064","region":"eu","role":"user","createdAt":"2026-12-05T10:53:43.871933532Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0add2205-cd13-4cca-ae18-1742d6d05185

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0add2205-cd13-4cca-ae18-1742d6d05185
Content-Type: application/json

--- request body ---
{"handle":"qa-e4a4a4ece025","displayName":"QA e4a4a4ece025","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-0add2205-cd13-4cca-ae18-1742d6d05185
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-e4a4a4ece025
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b4851771-9056-4e88-8839-7632aa1de3c8","handle":"qa-e4a4a4ece025","displayName":"QA e4a4a4ece025","region":"eu","role":"user","createdAt":"2026-12-05T10:53:44.158005751Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5f271d6b-b243-4b2c-802d-0b346a102f58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f271d6b-b243-4b2c-802d-0b346a102f58
Content-Type: application/json

--- request body ---
{"handle":"qa-c0e9afaa6064","password":"****"}

--- response: 200 in 27 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f271d6b-b243-4b2c-802d-0b346a102f58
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_59eba61f-ee3f-45a7-ae47-f984fbf76cea"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-24bfd816-5d58-41aa-8e57-92283fd01d7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24bfd816-5d58-41aa-8e57-92283fd01d7e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e4a4a4ece025","subject":"Quick question","message":"Hi"}

--- response: 201 in 36 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-24bfd816-5d58-41aa-8e57-92283fd01d7e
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
Location: /v1/conversations/cnv_419e8a64-7fb3-4d00-bcfe-2cf72d0a0137
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_419e8a64-7fb3-4d00-bcfe-2cf72d0a0137","subject":"Quick question","status":"open","region":"eu","participants":["qa-c0e9afaa6064","qa-e4a4a4ece025"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:44.290733115Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_419e8a64-7fb3-4d00-bcfe-2cf72d0a0137/close
correlation: qa-9af1470d-e43c-4862-946f-01c561e5efbc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9af1470d-e43c-4862-946f-01c561e5efbc
Content-Type: application/json

--- response: 200 in 36 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-9af1470d-e43c-4862-946f-01c561e5efbc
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
Content-Length: 283

{"id":"cnv_419e8a64-7fb3-4d00-bcfe-2cf72d0a0137","subject":"Quick question","status":"closed","region":"eu","participants":["qa-c0e9afaa6064","qa-e4a4a4ece025"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:44.290733115Z","closedAt":"2026-12-05T10:53:44.358021522Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-47c3dcd1-c46f-4b66-b77a-a11f0f47aade

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47c3dcd1-c46f-4b66-b77a-a11f0f47aade
Content-Type: application/json

--- request body ---
{"handle":"qa-e4a4a4ece025","password":"****"}

--- response: 200 in 22 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-47c3dcd1-c46f-4b66-b77a-a11f0f47aade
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b4851771-9056-4e88-8839-7632aa1de3c8"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_419e8a64-7fb3-4d00-bcfe-2cf72d0a0137/messages
correlation: qa-d207f112-9982-4695-99c9-05ffd1509904

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d207f112-9982-4695-99c9-05ffd1509904
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d207f112-9982-4695-99c9-05ffd1509904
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
Content-Length: 329

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_419e8a64-7fb3-4d00-bcfe-2cf72d0a0137/messages","correlationId":"qa-d207f112-9982-4695-99c9-05ffd1509904"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3c9e0132-9aec-4ab7-b58e-55cd6347f679

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c9e0132-9aec-4ab7-b58e-55cd6347f679
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:45 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3c9e0132-9aec-4ab7-b58e-55cd6347f679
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-91117f58-c4a4-41ce-92e5-476c5bf7a683

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91117f58-c4a4-41ce-92e5-476c5bf7a683
Content-Type: application/json

--- request body ---
{"handle":"qa-e4a4a4ece025","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 05 Dec 2026 10:53:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-91117f58-c4a4-41ce-92e5-476c5bf7a683
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-91117f58-c4a4-41ce-92e5-476c5bf7a683"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f147edb5-e2d5-4246-bdd8-8296424640a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f147edb5-e2d5-4246-bdd8-8296424640a2
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:45 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f147edb5-e2d5-4246-bdd8-8296424640a2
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
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-60a1904b-f992-472c-a2a1-5d1c03222653

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60a1904b-f992-472c-a2a1-5d1c03222653
Content-Type: application/json

--- request body ---
{"handle":"qa-c0e9afaa6064","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 05 Dec 2026 10:53:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-60a1904b-f992-472c-a2a1-5d1c03222653
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-60a1904b-f992-472c-a2a1-5d1c03222653"}
```
