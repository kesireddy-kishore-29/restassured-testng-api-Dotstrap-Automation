# Transcript: Two people start a conversation and exchange messages

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.ConversationsTest#twoPeopleExchangeMessages` |
| Features | FEAT-CONV-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 450 | `qa-3551969a-5ad8-47cb-8d43-0bb1188561e7` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-4ec9fa53-f5e5-475a-b6c0-95dbb82ef417` |
| 3 | `POST /v1/auth/token` | 200 | 33 | `qa-97e739ea-2359-45b3-b15b-2f7f0d9a3ab3` |
| 4 | `POST /v1/conversations` | 201 | 60 | `qa-cb9c557c-36a2-4865-a09c-5e0db760f358` |
| 5 | `POST /v1/auth/token` | 200 | 21 | `qa-6a669324-803c-40de-b010-ea293c7b8870` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 32 | `qa-cc0a1bd1-475d-45d1-94e4-76f841efe25e` |
| 7 | `GET /v1/conversations/{id}/messages` | 200 | 19 | `qa-8f327c7c-8df6-41e6-9f2e-dc281a87c34a` |
| 8 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-0f46d300-242b-4c93-ac98-cd5505a0f893` |
| 9 | `POST /v1/auth/token` | 401 | 6 | `qa-931de096-10ec-444a-b61e-3435c649834f` |
| 10 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-a81c1399-7f5a-4379-90d4-a52a3f8c89b4` |
| 11 | `POST /v1/auth/token` | 401 | 7 | `qa-803f2630-35c9-4268-a5a4-ece531147b76` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3551969a-5ad8-47cb-8d43-0bb1188561e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3551969a-5ad8-47cb-8d43-0bb1188561e7
Content-Type: application/json

--- request body ---
{"handle":"qa-7709957a0025","displayName":"QA 7709957a0025","password":"****","region":"eu"}

--- response: 201 in 450 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-3551969a-5ad8-47cb-8d43-0bb1188561e7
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
Location: /v1/accounts/qa-7709957a0025
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a65307d5-5205-4ebf-a6cf-291d68e332fd","handle":"qa-7709957a0025","displayName":"QA 7709957a0025","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.629848892Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4ec9fa53-f5e5-475a-b6c0-95dbb82ef417

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ec9fa53-f5e5-475a-b6c0-95dbb82ef417
Content-Type: application/json

--- request body ---
{"handle":"qa-92f4d18eac58","displayName":"QA 92f4d18eac58","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ec9fa53-f5e5-475a-b6c0-95dbb82ef417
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
Location: /v1/accounts/qa-92f4d18eac58
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ac1b8ec5-1d1d-467a-ba31-fe94ca6ece95","handle":"qa-92f4d18eac58","displayName":"QA 92f4d18eac58","region":"eu","role":"user","createdAt":"2026-12-08T13:25:20.035794720Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-97e739ea-2359-45b3-b15b-2f7f0d9a3ab3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97e739ea-2359-45b3-b15b-2f7f0d9a3ab3
Content-Type: application/json

--- request body ---
{"handle":"qa-7709957a0025","password":"****"}

--- response: 200 in 33 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-97e739ea-2359-45b3-b15b-2f7f0d9a3ab3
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a65307d5-5205-4ebf-a6cf-291d68e332fd"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-cb9c557c-36a2-4865-a09c-5e0db760f358

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb9c557c-36a2-4865-a09c-5e0db760f358
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-92f4d18eac58","subject":"Lunch?","message":"Free on Friday?"}

--- response: 201 in 60 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb9c557c-36a2-4865-a09c-5e0db760f358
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
Location: /v1/conversations/cnv_407129ce-b756-488f-9a08-dcbb2250dc75
X-Data-Region: eu
Content-Length: 229

{"id":"cnv_407129ce-b756-488f-9a08-dcbb2250dc75","subject":"Lunch?","status":"open","region":"eu","participants":["qa-7709957a0025","qa-92f4d18eac58"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:20.194243222Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-6a669324-803c-40de-b010-ea293c7b8870

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a669324-803c-40de-b010-ea293c7b8870
Content-Type: application/json

--- request body ---
{"handle":"qa-92f4d18eac58","password":"****"}

--- response: 200 in 21 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a669324-803c-40de-b010-ea293c7b8870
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ac1b8ec5-1d1d-467a-ba31-fe94ca6ece95"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_407129ce-b756-488f-9a08-dcbb2250dc75/messages
correlation: qa-cc0a1bd1-475d-45d1-94e4-76f841efe25e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc0a1bd1-475d-45d1-94e4-76f841efe25e
Content-Type: application/json

--- request body ---
{"body":"Friday works"}

--- response: 201 in 32 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc0a1bd1-475d-45d1-94e4-76f841efe25e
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
Content-Length: 203

{"id":"msg_93b82b19-50c9-477a-b55f-af20aace5834","conversationId":"cnv_407129ce-b756-488f-9a08-dcbb2250dc75","sender":"qa-92f4d18eac58","body":"Friday works","createdAt":"2026-12-08T13:25:20.328162844Z"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_407129ce-b756-488f-9a08-dcbb2250dc75/messages
correlation: qa-8f327c7c-8df6-41e6-9f2e-dc281a87c34a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f327c7c-8df6-41e6-9f2e-dc281a87c34a
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-8f327c7c-8df6-41e6-9f2e-dc281a87c34a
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
Content-Length: 432

{"items":[{"id":"msg_5da9beba-647b-4843-8360-5b2804b65149","conversationId":"cnv_407129ce-b756-488f-9a08-dcbb2250dc75","sender":"qa-7709957a0025","body":"Free on Friday?","createdAt":"2026-12-08T13:25:20.194498570Z"},{"id":"msg_93b82b19-50c9-477a-b55f-af20aace5834","conversationId":"cnv_407129ce-b756-488f-9a08-dcbb2250dc75","sender":"qa-92f4d18eac58","body":"Friday works","createdAt":"2026-12-08T13:25:20.328162844Z"}],"total":2}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0f46d300-242b-4c93-ac98-cd5505a0f893

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f46d300-242b-4c93-ac98-cd5505a0f893
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0f46d300-242b-4c93-ac98-cd5505a0f893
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
correlation: qa-931de096-10ec-444a-b61e-3435c649834f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-931de096-10ec-444a-b61e-3435c649834f
Content-Type: application/json

--- request body ---
{"handle":"qa-92f4d18eac58","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-931de096-10ec-444a-b61e-3435c649834f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-931de096-10ec-444a-b61e-3435c649834f"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a81c1399-7f5a-4379-90d4-a52a3f8c89b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a81c1399-7f5a-4379-90d4-a52a3f8c89b4
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a81c1399-7f5a-4379-90d4-a52a3f8c89b4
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
correlation: qa-803f2630-35c9-4268-a5a4-ece531147b76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-803f2630-35c9-4268-a5a4-ece531147b76
Content-Type: application/json

--- request body ---
{"handle":"qa-7709957a0025","password":"****"}

--- response: 401 in 7 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-803f2630-35c9-4268-a5a4-ece531147b76
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-803f2630-35c9-4268-a5a4-ece531147b76"}
```
