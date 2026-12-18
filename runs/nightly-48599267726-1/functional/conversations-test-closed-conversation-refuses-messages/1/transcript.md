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
| 1 | `POST /v1/accounts` | 201 | 328 | `qa-357f7016-451e-4508-9b2e-45a37682641c` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-fc72ce4a-de1d-4045-a33a-776202dba199` |
| 3 | `POST /v1/auth/token` | 200 | 18 | `qa-76f4cc52-49b4-4557-8bb5-4e15e36ac400` |
| 4 | `POST /v1/conversations` | 201 | 46 | `qa-0357eb34-01d9-4e02-805c-4f5be9c5da29` |
| 5 | `POST /v1/conversations/{id}/close` | 200 | 28 | `qa-6066004d-e8d8-4224-9e75-df45cc6c75c0` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-9b9937c9-bb0e-48ad-8921-affbeaceab54` |
| 7 | `POST /v1/conversations/{id}/messages` | 409 | 14 | `qa-b8e778c0-5696-42c6-8aba-39302eaec022` |
| 8 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-59ea0510-e05c-46ca-af8e-4eccdd770da9` |
| 9 | `POST /v1/auth/token` | 401 | 4 | `qa-752994d6-6e30-4492-9996-2e2124eeb095` |
| 10 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-084b9b0a-0062-408f-8c63-22fd72462431` |
| 11 | `POST /v1/auth/token` | 401 | 4 | `qa-dc008d9a-48f5-4eba-bc77-9556ec59a906` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-357f7016-451e-4508-9b2e-45a37682641c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-357f7016-451e-4508-9b2e-45a37682641c
Content-Type: application/json

--- request body ---
{"handle":"qa-6ec202e289b6","displayName":"QA 6ec202e289b6","password":"****","region":"eu"}

--- response: 201 in 328 ms ---
Date: Thu, 10 Dec 2026 16:58:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-357f7016-451e-4508-9b2e-45a37682641c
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
Location: /v1/accounts/qa-6ec202e289b6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_386888ad-2da6-47f0-8888-f92665335249","handle":"qa-6ec202e289b6","displayName":"QA 6ec202e289b6","region":"eu","role":"user","createdAt":"2026-12-10T16:58:15.414860771Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-fc72ce4a-de1d-4045-a33a-776202dba199

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc72ce4a-de1d-4045-a33a-776202dba199
Content-Type: application/json

--- request body ---
{"handle":"qa-e31233e7aa0b","displayName":"QA e31233e7aa0b","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Thu, 10 Dec 2026 16:58:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc72ce4a-de1d-4045-a33a-776202dba199
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Location: /v1/accounts/qa-e31233e7aa0b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_344cdc4f-86dd-480b-8d58-6f2a368797f1","handle":"qa-e31233e7aa0b","displayName":"QA e31233e7aa0b","region":"eu","role":"user","createdAt":"2026-12-10T16:58:15.699272910Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-76f4cc52-49b4-4557-8bb5-4e15e36ac400

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-76f4cc52-49b4-4557-8bb5-4e15e36ac400
Content-Type: application/json

--- request body ---
{"handle":"qa-6ec202e289b6","password":"****"}

--- response: 200 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-76f4cc52-49b4-4557-8bb5-4e15e36ac400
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_386888ad-2da6-47f0-8888-f92665335249"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0357eb34-01d9-4e02-805c-4f5be9c5da29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0357eb34-01d9-4e02-805c-4f5be9c5da29
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e31233e7aa0b","subject":"Quick question","message":"Hi"}

--- response: 201 in 46 ms ---
Date: Thu, 10 Dec 2026 16:58:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-0357eb34-01d9-4e02-805c-4f5be9c5da29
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
Location: /v1/conversations/cnv_09012f3f-a645-4983-af0a-410ec72b9b6b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_09012f3f-a645-4983-af0a-410ec72b9b6b","subject":"Quick question","status":"open","region":"eu","participants":["qa-6ec202e289b6","qa-e31233e7aa0b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:15.799257910Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_09012f3f-a645-4983-af0a-410ec72b9b6b/close
correlation: qa-6066004d-e8d8-4224-9e75-df45cc6c75c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6066004d-e8d8-4224-9e75-df45cc6c75c0
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Thu, 10 Dec 2026 16:58:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-6066004d-e8d8-4224-9e75-df45cc6c75c0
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

{"id":"cnv_09012f3f-a645-4983-af0a-410ec72b9b6b","subject":"Quick question","status":"closed","region":"eu","participants":["qa-6ec202e289b6","qa-e31233e7aa0b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:15.799257910Z","closedAt":"2026-12-10T16:58:15.915417377Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-9b9937c9-bb0e-48ad-8921-affbeaceab54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b9937c9-bb0e-48ad-8921-affbeaceab54
Content-Type: application/json

--- request body ---
{"handle":"qa-e31233e7aa0b","password":"****"}

--- response: 200 in 23 ms ---
Date: Thu, 10 Dec 2026 16:58:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-9b9937c9-bb0e-48ad-8921-affbeaceab54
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_344cdc4f-86dd-480b-8d58-6f2a368797f1"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_09012f3f-a645-4983-af0a-410ec72b9b6b/messages
correlation: qa-b8e778c0-5696-42c6-8aba-39302eaec022

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8e778c0-5696-42c6-8aba-39302eaec022
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 14 ms ---
Date: Thu, 10 Dec 2026 16:58:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b8e778c0-5696-42c6-8aba-39302eaec022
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_09012f3f-a645-4983-af0a-410ec72b9b6b/messages","correlationId":"qa-b8e778c0-5696-42c6-8aba-39302eaec022"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-59ea0510-e05c-46ca-af8e-4eccdd770da9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59ea0510-e05c-46ca-af8e-4eccdd770da9
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-59ea0510-e05c-46ca-af8e-4eccdd770da9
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
correlation: qa-752994d6-6e30-4492-9996-2e2124eeb095

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-752994d6-6e30-4492-9996-2e2124eeb095
Content-Type: application/json

--- request body ---
{"handle":"qa-e31233e7aa0b","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-752994d6-6e30-4492-9996-2e2124eeb095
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-752994d6-6e30-4492-9996-2e2124eeb095"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-084b9b0a-0062-408f-8c63-22fd72462431

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-084b9b0a-0062-408f-8c63-22fd72462431
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-084b9b0a-0062-408f-8c63-22fd72462431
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
correlation: qa-dc008d9a-48f5-4eba-bc77-9556ec59a906

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc008d9a-48f5-4eba-bc77-9556ec59a906
Content-Type: application/json

--- request body ---
{"handle":"qa-6ec202e289b6","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 10 Dec 2026 16:58:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dc008d9a-48f5-4eba-bc77-9556ec59a906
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dc008d9a-48f5-4eba-bc77-9556ec59a906"}
```
