# Transcript: Unread counts follow messages and reset when read

| | |
|---|---|
| Test | `com.qaautomation.tests.functional.ConversationsTest#unreadCountFollowsMessagesAndResetsOnRead` |
| Features | FEAT-CONV-03 |
| Attempt | 1 |
| Status | passed |
| Calls | 13 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 336 | `qa-e66c24f2-78c1-4a0a-afdb-34d6ff285421` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-f4ac067a-8713-44be-af80-df412b602702` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-e6504ffc-bcec-4420-921e-b4dea3a46602` |
| 4 | `POST /v1/conversations` | 201 | 45 | `qa-b63ae210-0251-4e34-8b1c-5dbdeaa25e04` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 28 | `qa-bcbeff9d-c4f2-4a70-93b8-9073b576b996` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-1a859bc5-84b8-46db-a6e6-431529a57341` |
| 7 | `GET /v1/conversations/{id}` | 200 | 16 | `qa-c7ec1577-fb4f-4456-9292-106217805b90` |
| 8 | `POST /v1/conversations/{id}/read` | 200 | 8 | `qa-42cdab24-082c-41d2-a8e2-376650531139` |
| 9 | `GET /v1/conversations/{id}` | 200 | 13 | `qa-dc0e5894-be51-447c-abc7-5d3235a4418e` |
| 10 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-11125dba-7e23-4f3c-9894-beb1b96dd8e3` |
| 11 | `POST /v1/auth/token` | 401 | 6 | `qa-16c42183-18a5-4e99-84a6-566ac8e0b24a` |
| 12 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-6857ef45-04a2-4fb7-b631-a962e33079bf` |
| 13 | `POST /v1/auth/token` | 401 | 4 | `qa-9e0a4151-69a4-4262-9d2e-5544d503a616` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e66c24f2-78c1-4a0a-afdb-34d6ff285421

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e66c24f2-78c1-4a0a-afdb-34d6ff285421
Content-Type: application/json

--- request body ---
{"handle":"qa-a5a2116fbf69","displayName":"QA a5a2116fbf69","password":"****","region":"eu"}

--- response: 201 in 336 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-e66c24f2-78c1-4a0a-afdb-34d6ff285421
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-a5a2116fbf69
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5255c2b9-fd1a-4782-8eb4-35f06edde4e7","handle":"qa-a5a2116fbf69","displayName":"QA a5a2116fbf69","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.026201140Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f4ac067a-8713-44be-af80-df412b602702

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4ac067a-8713-44be-af80-df412b602702
Content-Type: application/json

--- request body ---
{"handle":"qa-a7f0e7d5c563","displayName":"QA a7f0e7d5c563","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4ac067a-8713-44be-af80-df412b602702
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
Location: /v1/accounts/qa-a7f0e7d5c563
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b12f58f9-591e-4c12-ac63-fafe7a2d183a","handle":"qa-a7f0e7d5c563","displayName":"QA a7f0e7d5c563","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.428281471Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e6504ffc-bcec-4420-921e-b4dea3a46602

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e6504ffc-bcec-4420-921e-b4dea3a46602
Content-Type: application/json

--- request body ---
{"handle":"qa-a5a2116fbf69","password":"****"}

--- response: 200 in 30 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-e6504ffc-bcec-4420-921e-b4dea3a46602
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5255c2b9-fd1a-4782-8eb4-35f06edde4e7"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b63ae210-0251-4e34-8b1c-5dbdeaa25e04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b63ae210-0251-4e34-8b1c-5dbdeaa25e04
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a7f0e7d5c563","subject":"Updates","message":"First"}

--- response: 201 in 45 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-b63ae210-0251-4e34-8b1c-5dbdeaa25e04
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
Location: /v1/conversations/cnv_08ff8285-b8e0-4d34-9dec-d28c7c29a348
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_08ff8285-b8e0-4d34-9dec-d28c7c29a348","subject":"Updates","status":"open","region":"eu","participants":["qa-a5a2116fbf69","qa-a7f0e7d5c563"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:43.556066954Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_08ff8285-b8e0-4d34-9dec-d28c7c29a348/messages
correlation: qa-bcbeff9d-c4f2-4a70-93b8-9073b576b996

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcbeff9d-c4f2-4a70-93b8-9073b576b996
Content-Type: application/json

--- request body ---
{"body":"Second"}

--- response: 201 in 28 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-bcbeff9d-c4f2-4a70-93b8-9073b576b996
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
Content-Length: 197

{"id":"msg_a5c03457-fffc-4ed1-aa45-f05cd1fef21c","conversationId":"cnv_08ff8285-b8e0-4d34-9dec-d28c7c29a348","sender":"qa-a5a2116fbf69","body":"Second","createdAt":"2026-12-01T19:31:43.683656381Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-1a859bc5-84b8-46db-a6e6-431529a57341

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a859bc5-84b8-46db-a6e6-431529a57341
Content-Type: application/json

--- request body ---
{"handle":"qa-a7f0e7d5c563","password":"****"}

--- response: 200 in 28 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-1a859bc5-84b8-46db-a6e6-431529a57341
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b12f58f9-591e-4c12-ac63-fafe7a2d183a"}
```

## 7. GET /v1/conversations/{id}

```text
#7 GET http://localhost:7070/v1/conversations/cnv_08ff8285-b8e0-4d34-9dec-d28c7c29a348
correlation: qa-c7ec1577-fb4f-4456-9292-106217805b90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7ec1577-fb4f-4456-9292-106217805b90
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7ec1577-fb4f-4456-9292-106217805b90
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
X-Data-Region: eu
Content-Length: 230

{"id":"cnv_08ff8285-b8e0-4d34-9dec-d28c7c29a348","subject":"Updates","status":"open","region":"eu","participants":["qa-a5a2116fbf69","qa-a7f0e7d5c563"],"messageCount":2,"unreadCount":2,"createdAt":"2026-12-01T19:31:43.556066954Z"}
```

## 8. POST /v1/conversations/{id}/read

```text
#8 POST http://localhost:7070/v1/conversations/cnv_08ff8285-b8e0-4d34-9dec-d28c7c29a348/read
correlation: qa-42cdab24-082c-41d2-a8e2-376650531139

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42cdab24-082c-41d2-a8e2-376650531139
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-42cdab24-082c-41d2-a8e2-376650531139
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
Content-Length: 77

{"conversationId":"cnv_08ff8285-b8e0-4d34-9dec-d28c7c29a348","unreadCount":0}
```

## 9. GET /v1/conversations/{id}

```text
#9 GET http://localhost:7070/v1/conversations/cnv_08ff8285-b8e0-4d34-9dec-d28c7c29a348
correlation: qa-dc0e5894-be51-447c-abc7-5d3235a4418e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc0e5894-be51-447c-abc7-5d3235a4418e
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc0e5894-be51-447c-abc7-5d3235a4418e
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
Content-Length: 230

{"id":"cnv_08ff8285-b8e0-4d34-9dec-d28c7c29a348","subject":"Updates","status":"open","region":"eu","participants":["qa-a5a2116fbf69","qa-a7f0e7d5c563"],"messageCount":2,"unreadCount":0,"createdAt":"2026-12-01T19:31:43.556066954Z"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-11125dba-7e23-4f3c-9894-beb1b96dd8e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11125dba-7e23-4f3c-9894-beb1b96dd8e3
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-11125dba-7e23-4f3c-9894-beb1b96dd8e3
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
correlation: qa-16c42183-18a5-4e99-84a6-566ac8e0b24a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16c42183-18a5-4e99-84a6-566ac8e0b24a
Content-Type: application/json

--- request body ---
{"handle":"qa-a7f0e7d5c563","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-16c42183-18a5-4e99-84a6-566ac8e0b24a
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-16c42183-18a5-4e99-84a6-566ac8e0b24a"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6857ef45-04a2-4fb7-b631-a962e33079bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6857ef45-04a2-4fb7-b631-a962e33079bf
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6857ef45-04a2-4fb7-b631-a962e33079bf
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
```

## 13. POST /v1/auth/token

```text
#13 POST http://localhost:7070/v1/auth/token
correlation: qa-9e0a4151-69a4-4262-9d2e-5544d503a616

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e0a4151-69a4-4262-9d2e-5544d503a616
Content-Type: application/json

--- request body ---
{"handle":"qa-a5a2116fbf69","password":"****"}

--- response: 401 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9e0a4151-69a4-4262-9d2e-5544d503a616
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9e0a4151-69a4-4262-9d2e-5544d503a616"}
```
