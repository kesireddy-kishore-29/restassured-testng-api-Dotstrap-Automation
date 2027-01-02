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
| 1 | `POST /v1/accounts` | 201 | 371 | `qa-7118f74b-84f7-40b9-8754-5fdd28df3ed3` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-3ca51125-a0b2-4ad2-949d-12c7c819eaec` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-7c422447-8e0d-4d69-bfb6-c9707c4c65cc` |
| 4 | `POST /v1/conversations` | 201 | 52 | `qa-c97a6106-2384-46ee-b927-3b92542b0559` |
| 5 | `POST /v1/conversations/{id}/close` | 200 | 42 | `qa-9bc27921-aa45-4fa7-8fe0-04e622e4f633` |
| 6 | `POST /v1/auth/token` | 200 | 25 | `qa-68f50e0f-7b2a-4013-929b-d5d1124f0c1c` |
| 7 | `POST /v1/conversations/{id}/messages` | 409 | 27 | `qa-7ea322ce-58e1-4def-9c56-759a8373866b` |
| 8 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-a0a82e75-4311-4647-9bb6-08047991f640` |
| 9 | `POST /v1/auth/token` | 401 | 6 | `qa-41513ad4-95e0-4f8f-a8e7-835f38c18933` |
| 10 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-eb3a2b04-9e70-47ee-beb8-3e5bc047f4c1` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-a1e54725-7663-428f-aa4d-846040a311a4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7118f74b-84f7-40b9-8754-5fdd28df3ed3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7118f74b-84f7-40b9-8754-5fdd28df3ed3
Content-Type: application/json

--- request body ---
{"handle":"qa-ee48b1349f85","displayName":"QA ee48b1349f85","password":"****","region":"eu"}

--- response: 201 in 371 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-7118f74b-84f7-40b9-8754-5fdd28df3ed3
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
Location: /v1/accounts/qa-ee48b1349f85
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6558a148-172c-4943-aa62-1aeee82447b1","handle":"qa-ee48b1349f85","displayName":"QA ee48b1349f85","region":"eu","role":"user","createdAt":"2026-12-24T08:59:09.194047982Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3ca51125-a0b2-4ad2-949d-12c7c819eaec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ca51125-a0b2-4ad2-949d-12c7c819eaec
Content-Type: application/json

--- request body ---
{"handle":"qa-2534f39f224d","displayName":"QA 2534f39f224d","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ca51125-a0b2-4ad2-949d-12c7c819eaec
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
Location: /v1/accounts/qa-2534f39f224d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6e270366-e667-45ee-aae6-3eb131bb990c","handle":"qa-2534f39f224d","displayName":"QA 2534f39f224d","region":"eu","role":"user","createdAt":"2026-12-24T08:59:09.487040190Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7c422447-8e0d-4d69-bfb6-c9707c4c65cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c422447-8e0d-4d69-bfb6-c9707c4c65cc
Content-Type: application/json

--- request body ---
{"handle":"qa-ee48b1349f85","password":"****"}

--- response: 200 in 29 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c422447-8e0d-4d69-bfb6-c9707c4c65cc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6558a148-172c-4943-aa62-1aeee82447b1"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c97a6106-2384-46ee-b927-3b92542b0559

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c97a6106-2384-46ee-b927-3b92542b0559
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2534f39f224d","subject":"Quick question","message":"Hi"}

--- response: 201 in 52 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-c97a6106-2384-46ee-b927-3b92542b0559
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
Location: /v1/conversations/cnv_d1fb0876-f23f-4029-b18d-08723ef9b70f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d1fb0876-f23f-4029-b18d-08723ef9b70f","subject":"Quick question","status":"open","region":"eu","participants":["qa-ee48b1349f85","qa-2534f39f224d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:09.586709770Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_d1fb0876-f23f-4029-b18d-08723ef9b70f/close
correlation: qa-9bc27921-aa45-4fa7-8fe0-04e622e4f633

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9bc27921-aa45-4fa7-8fe0-04e622e4f633
Content-Type: application/json

--- response: 200 in 42 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-9bc27921-aa45-4fa7-8fe0-04e622e4f633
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

{"id":"cnv_d1fb0876-f23f-4029-b18d-08723ef9b70f","subject":"Quick question","status":"closed","region":"eu","participants":["qa-ee48b1349f85","qa-2534f39f224d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:09.586709770Z","closedAt":"2026-12-24T08:59:09.671867079Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-68f50e0f-7b2a-4013-929b-d5d1124f0c1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68f50e0f-7b2a-4013-929b-d5d1124f0c1c
Content-Type: application/json

--- request body ---
{"handle":"qa-2534f39f224d","password":"****"}

--- response: 200 in 25 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-68f50e0f-7b2a-4013-929b-d5d1124f0c1c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6e270366-e667-45ee-aae6-3eb131bb990c"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_d1fb0876-f23f-4029-b18d-08723ef9b70f/messages
correlation: qa-7ea322ce-58e1-4def-9c56-759a8373866b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ea322ce-58e1-4def-9c56-759a8373866b
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 27 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7ea322ce-58e1-4def-9c56-759a8373866b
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_d1fb0876-f23f-4029-b18d-08723ef9b70f/messages","correlationId":"qa-7ea322ce-58e1-4def-9c56-759a8373866b"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a0a82e75-4311-4647-9bb6-08047991f640

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0a82e75-4311-4647-9bb6-08047991f640
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a0a82e75-4311-4647-9bb6-08047991f640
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
correlation: qa-41513ad4-95e0-4f8f-a8e7-835f38c18933

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41513ad4-95e0-4f8f-a8e7-835f38c18933
Content-Type: application/json

--- request body ---
{"handle":"qa-2534f39f224d","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-41513ad4-95e0-4f8f-a8e7-835f38c18933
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-41513ad4-95e0-4f8f-a8e7-835f38c18933"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-eb3a2b04-9e70-47ee-beb8-3e5bc047f4c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb3a2b04-9e70-47ee-beb8-3e5bc047f4c1
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: text/plain
X-Correlation-Id: qa-eb3a2b04-9e70-47ee-beb8-3e5bc047f4c1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 9
X-Served-Region: eu
```

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-a1e54725-7663-428f-aa4d-846040a311a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1e54725-7663-428f-aa4d-846040a311a4
Content-Type: application/json

--- request body ---
{"handle":"qa-ee48b1349f85","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a1e54725-7663-428f-aa4d-846040a311a4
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a1e54725-7663-428f-aa4d-846040a311a4"}
```
