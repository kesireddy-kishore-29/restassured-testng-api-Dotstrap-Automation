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
| 1 | `POST /v1/accounts` | 201 | 337 | `qa-e55a8a92-937f-43d9-b30d-51964a27da9c` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-ae3f1b6e-cdec-4c85-bba3-ac507f9a6ebc` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-08ed4f2f-cdfd-4895-9b59-2af8370d4102` |
| 4 | `POST /v1/conversations` | 201 | 38 | `qa-bf064fb8-7683-424d-95f1-8a5bc22cc7ee` |
| 5 | `POST /v1/conversations/{id}/close` | 200 | 31 | `qa-1b3ce8d0-6f8b-4c03-a2f3-b2722665f6e0` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-fb859ffc-ebb9-48f2-b635-f7de32ff6c3f` |
| 7 | `POST /v1/conversations/{id}/messages` | 409 | 28 | `qa-482c6b39-ace5-46b8-ad0f-884b35cb4c1d` |
| 8 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-3348ce1e-955c-44d3-8b13-129036e8ab42` |
| 9 | `POST /v1/auth/token` | 401 | 5 | `qa-fd831f1d-385f-4545-bc7f-77538661b853` |
| 10 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-ef442920-5dbd-414d-8897-4be473866bbd` |
| 11 | `POST /v1/auth/token` | 401 | 4 | `qa-c03d9fa5-bbe1-4387-b6da-70e915ea6249` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e55a8a92-937f-43d9-b30d-51964a27da9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e55a8a92-937f-43d9-b30d-51964a27da9c
Content-Type: application/json

--- request body ---
{"handle":"qa-a1ab0540ebb7","displayName":"QA a1ab0540ebb7","password":"****","region":"eu"}

--- response: 201 in 337 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-e55a8a92-937f-43d9-b30d-51964a27da9c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-a1ab0540ebb7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0565cf57-9252-4a5a-89e7-42d8c70420a5","handle":"qa-a1ab0540ebb7","displayName":"QA a1ab0540ebb7","region":"eu","role":"user","createdAt":"2026-12-07T11:44:47.376732846Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ae3f1b6e-cdec-4c85-bba3-ac507f9a6ebc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae3f1b6e-cdec-4c85-bba3-ac507f9a6ebc
Content-Type: application/json

--- request body ---
{"handle":"qa-0a0e4f75f1be","displayName":"QA 0a0e4f75f1be","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae3f1b6e-cdec-4c85-bba3-ac507f9a6ebc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Location: /v1/accounts/qa-0a0e4f75f1be
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6c951057-8d23-4826-9675-287a71d456cd","handle":"qa-0a0e4f75f1be","displayName":"QA 0a0e4f75f1be","region":"eu","role":"user","createdAt":"2026-12-07T11:44:47.664935486Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-08ed4f2f-cdfd-4895-9b59-2af8370d4102

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08ed4f2f-cdfd-4895-9b59-2af8370d4102
Content-Type: application/json

--- request body ---
{"handle":"qa-a1ab0540ebb7","password":"****"}

--- response: 200 in 20 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-08ed4f2f-cdfd-4895-9b59-2af8370d4102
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0565cf57-9252-4a5a-89e7-42d8c70420a5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-bf064fb8-7683-424d-95f1-8a5bc22cc7ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf064fb8-7683-424d-95f1-8a5bc22cc7ee
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0a0e4f75f1be","subject":"Quick question","message":"Hi"}

--- response: 201 in 38 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-bf064fb8-7683-424d-95f1-8a5bc22cc7ee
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
Location: /v1/conversations/cnv_a6c87cf6-bf1b-471e-ab7d-9cbdc166d74d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a6c87cf6-bf1b-471e-ab7d-9cbdc166d74d","subject":"Quick question","status":"open","region":"eu","participants":["qa-a1ab0540ebb7","qa-0a0e4f75f1be"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:47.778411854Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_a6c87cf6-bf1b-471e-ab7d-9cbdc166d74d/close
correlation: qa-1b3ce8d0-6f8b-4c03-a2f3-b2722665f6e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b3ce8d0-6f8b-4c03-a2f3-b2722665f6e0
Content-Type: application/json

--- response: 200 in 31 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b3ce8d0-6f8b-4c03-a2f3-b2722665f6e0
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

{"id":"cnv_a6c87cf6-bf1b-471e-ab7d-9cbdc166d74d","subject":"Quick question","status":"closed","region":"eu","participants":["qa-a1ab0540ebb7","qa-0a0e4f75f1be"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:47.778411854Z","closedAt":"2026-12-07T11:44:47.869396708Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fb859ffc-ebb9-48f2-b635-f7de32ff6c3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb859ffc-ebb9-48f2-b635-f7de32ff6c3f
Content-Type: application/json

--- request body ---
{"handle":"qa-0a0e4f75f1be","password":"****"}

--- response: 200 in 16 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb859ffc-ebb9-48f2-b635-f7de32ff6c3f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6c951057-8d23-4826-9675-287a71d456cd"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_a6c87cf6-bf1b-471e-ab7d-9cbdc166d74d/messages
correlation: qa-482c6b39-ace5-46b8-ad0f-884b35cb4c1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-482c6b39-ace5-46b8-ad0f-884b35cb4c1d
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 28 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-482c6b39-ace5-46b8-ad0f-884b35cb4c1d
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_a6c87cf6-bf1b-471e-ab7d-9cbdc166d74d/messages","correlationId":"qa-482c6b39-ace5-46b8-ad0f-884b35cb4c1d"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3348ce1e-955c-44d3-8b13-129036e8ab42

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3348ce1e-955c-44d3-8b13-129036e8ab42
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3348ce1e-955c-44d3-8b13-129036e8ab42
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
correlation: qa-fd831f1d-385f-4545-bc7f-77538661b853

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd831f1d-385f-4545-bc7f-77538661b853
Content-Type: application/json

--- request body ---
{"handle":"qa-0a0e4f75f1be","password":"****"}

--- response: 401 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fd831f1d-385f-4545-bc7f-77538661b853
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fd831f1d-385f-4545-bc7f-77538661b853"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ef442920-5dbd-414d-8897-4be473866bbd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef442920-5dbd-414d-8897-4be473866bbd
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ef442920-5dbd-414d-8897-4be473866bbd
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
correlation: qa-c03d9fa5-bbe1-4387-b6da-70e915ea6249

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c03d9fa5-bbe1-4387-b6da-70e915ea6249
Content-Type: application/json

--- request body ---
{"handle":"qa-a1ab0540ebb7","password":"****"}

--- response: 401 in 4 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c03d9fa5-bbe1-4387-b6da-70e915ea6249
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c03d9fa5-bbe1-4387-b6da-70e915ea6249"}
```
