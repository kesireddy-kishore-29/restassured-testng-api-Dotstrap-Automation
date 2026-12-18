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
| 1 | `POST /v1/accounts` | 201 | 268 | `qa-8bb3187a-c0da-4393-b31a-90bf3e69489f` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-fa2fd755-91be-44e9-ba08-17998efc37f9` |
| 3 | `POST /v1/auth/token` | 200 | 16 | `qa-4816aef8-972f-4e08-9d75-470753ca215f` |
| 4 | `POST /v1/conversations` | 201 | 41 | `qa-72943f52-b826-43e0-abfe-d2edad16357f` |
| 5 | `GET /v1/conversations` | 200 | 24 | `qa-2748b5c2-bfcc-4a04-ab90-18bf3e0da4d2` |
| 6 | `GET /v1/conversations/{id}` | 200 | 16 | `qa-4d42c86e-1abc-42f6-acd6-69e47c844cd3` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 16 | `qa-817204c8-0e36-4fa1-98fc-3f1b0f924d09` |
| 8 | `GET /v1/conversations/{id}/messages` | 200 | 9 | `qa-1459796a-03fb-4866-9fb9-1777fc060200` |
| 9 | `POST /v1/auth/token` | 200 | 9 | `qa-5af15dc3-97d3-43eb-8e85-d1f12a5043e3` |
| 10 | `POST /v1/conversations/{id}/read` | 200 | 6 | `qa-3abd2dff-2ad7-4317-8031-f93288fa805b` |
| 11 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-a96bfd68-7c4a-46a1-bf4f-7214429ecf51` |
| 12 | `POST /v1/auth/token` | 401 | 9 | `qa-cc8a2eda-dd82-44c0-b18d-812b009d1f1c` |
| 13 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-3ca4090b-59a9-4480-8eaf-5c50214c5433` |
| 14 | `POST /v1/auth/token` | 401 | 5 | `qa-c0245e0a-8a31-4a4e-9022-31df2841f2b8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8bb3187a-c0da-4393-b31a-90bf3e69489f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bb3187a-c0da-4393-b31a-90bf3e69489f
Content-Type: application/json

--- request body ---
{"handle":"qa-88918e9c75c6","displayName":"QA 88918e9c75c6","password":"****","region":"eu"}

--- response: 201 in 268 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-8bb3187a-c0da-4393-b31a-90bf3e69489f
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
Location: /v1/accounts/qa-88918e9c75c6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_83e0552c-934a-4e16-9b65-605c357707e8","handle":"qa-88918e9c75c6","displayName":"QA 88918e9c75c6","region":"eu","role":"user","createdAt":"2026-12-14T17:40:22.198029491Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-fa2fd755-91be-44e9-ba08-17998efc37f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa2fd755-91be-44e9-ba08-17998efc37f9
Content-Type: application/json

--- request body ---
{"handle":"qa-0d8469afae5b","displayName":"QA 0d8469afae5b","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa2fd755-91be-44e9-ba08-17998efc37f9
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
Location: /v1/accounts/qa-0d8469afae5b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7b74953f-0919-42d1-88ef-4f8dbe4a9d17","handle":"qa-0d8469afae5b","displayName":"QA 0d8469afae5b","region":"eu","role":"user","createdAt":"2026-12-14T17:40:22.479457777Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4816aef8-972f-4e08-9d75-470753ca215f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4816aef8-972f-4e08-9d75-470753ca215f
Content-Type: application/json

--- request body ---
{"handle":"qa-88918e9c75c6","password":"****"}

--- response: 200 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-4816aef8-972f-4e08-9d75-470753ca215f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_83e0552c-934a-4e16-9b65-605c357707e8"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-72943f52-b826-43e0-abfe-d2edad16357f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72943f52-b826-43e0-abfe-d2edad16357f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0d8469afae5b","subject":"Contract check","message":"Hello"}

--- response: 201 in 41 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-72943f52-b826-43e0-abfe-d2edad16357f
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
Location: /v1/conversations/cnv_a405bd65-dc45-4aa4-b852-e4efd1621a3b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a405bd65-dc45-4aa4-b852-e4efd1621a3b","subject":"Contract check","status":"open","region":"eu","participants":["qa-88918e9c75c6","qa-0d8469afae5b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:22.590226272Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-2748b5c2-bfcc-4a04-ab90-18bf3e0da4d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2748b5c2-bfcc-4a04-ab90-18bf3e0da4d2
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-2748b5c2-bfcc-4a04-ab90-18bf3e0da4d2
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

{"items":[{"id":"cnv_a405bd65-dc45-4aa4-b852-e4efd1621a3b","subject":"Contract check","status":"open","region":"eu","participants":["qa-88918e9c75c6","qa-0d8469afae5b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:22.590226272Z"}],"total":1}
```

## 6. GET /v1/conversations/{id}

```text
#6 GET http://localhost:7070/v1/conversations/cnv_a405bd65-dc45-4aa4-b852-e4efd1621a3b
correlation: qa-4d42c86e-1abc-42f6-acd6-69e47c844cd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d42c86e-1abc-42f6-acd6-69e47c844cd3
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d42c86e-1abc-42f6-acd6-69e47c844cd3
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

{"id":"cnv_a405bd65-dc45-4aa4-b852-e4efd1621a3b","subject":"Contract check","status":"open","region":"eu","participants":["qa-88918e9c75c6","qa-0d8469afae5b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:22.590226272Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_a405bd65-dc45-4aa4-b852-e4efd1621a3b/messages
correlation: qa-817204c8-0e36-4fa1-98fc-3f1b0f924d09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-817204c8-0e36-4fa1-98fc-3f1b0f924d09
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 16 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-817204c8-0e36-4fa1-98fc-3f1b0f924d09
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

{"id":"msg_e9759cac-96f3-4362-ab02-f5fb08ba9935","conversationId":"cnv_a405bd65-dc45-4aa4-b852-e4efd1621a3b","sender":"qa-88918e9c75c6","body":"Second","createdAt":"2026-12-14T17:40:22.735852791Z"}
```

## 8. GET /v1/conversations/{id}/messages

```text
#8 GET http://localhost:7070/v1/conversations/cnv_a405bd65-dc45-4aa4-b852-e4efd1621a3b/messages
correlation: qa-1459796a-03fb-4866-9fb9-1777fc060200

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1459796a-03fb-4866-9fb9-1777fc060200
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-1459796a-03fb-4866-9fb9-1777fc060200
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

{"items":[{"id":"msg_9a006d67-4d53-40e9-9ddc-60235dcdca4f","conversationId":"cnv_a405bd65-dc45-4aa4-b852-e4efd1621a3b","sender":"qa-88918e9c75c6","body":"Hello","createdAt":"2026-12-14T17:40:22.592885313Z"},{"id":"msg_e9759cac-96f3-4362-ab02-f5fb08ba9935","conversationId":"cnv_a405bd65-dc45-4aa4-b852-e4efd1621a3b","sender":"qa-88918e9c75c6","body":"Second","createdAt":"2026-12-14T17:40:22.735852791Z"}],"total":2}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-5af15dc3-97d3-43eb-8e85-d1f12a5043e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5af15dc3-97d3-43eb-8e85-d1f12a5043e3
Content-Type: application/json

--- request body ---
{"handle":"qa-0d8469afae5b","password":"****"}

--- response: 200 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-5af15dc3-97d3-43eb-8e85-d1f12a5043e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7b74953f-0919-42d1-88ef-4f8dbe4a9d17"}
```

## 10. POST /v1/conversations/{id}/read

```text
#10 POST http://localhost:7070/v1/conversations/cnv_a405bd65-dc45-4aa4-b852-e4efd1621a3b/read
correlation: qa-3abd2dff-2ad7-4317-8031-f93288fa805b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3abd2dff-2ad7-4317-8031-f93288fa805b
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-3abd2dff-2ad7-4317-8031-f93288fa805b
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

{"conversationId":"cnv_a405bd65-dc45-4aa4-b852-e4efd1621a3b","unreadCount":0}
```

## 11. DELETE /v1/accounts/me

```text
#11 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a96bfd68-7c4a-46a1-bf4f-7214429ecf51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a96bfd68-7c4a-46a1-bf4f-7214429ecf51
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a96bfd68-7c4a-46a1-bf4f-7214429ecf51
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
correlation: qa-cc8a2eda-dd82-44c0-b18d-812b009d1f1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc8a2eda-dd82-44c0-b18d-812b009d1f1c
Content-Type: application/json

--- request body ---
{"handle":"qa-0d8469afae5b","password":"****"}

--- response: 401 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cc8a2eda-dd82-44c0-b18d-812b009d1f1c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cc8a2eda-dd82-44c0-b18d-812b009d1f1c"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3ca4090b-59a9-4480-8eaf-5c50214c5433

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ca4090b-59a9-4480-8eaf-5c50214c5433
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3ca4090b-59a9-4480-8eaf-5c50214c5433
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
correlation: qa-c0245e0a-8a31-4a4e-9022-31df2841f2b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0245e0a-8a31-4a4e-9022-31df2841f2b8
Content-Type: application/json

--- request body ---
{"handle":"qa-88918e9c75c6","password":"****"}

--- response: 401 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c0245e0a-8a31-4a4e-9022-31df2841f2b8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c0245e0a-8a31-4a4e-9022-31df2841f2b8"}
```
