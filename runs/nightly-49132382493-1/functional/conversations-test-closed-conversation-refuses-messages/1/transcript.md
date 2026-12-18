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
| 1 | `POST /v1/accounts` | 201 | 419 | `qa-d0e4f069-a272-44a0-a5ad-1495b42c1da4` |
| 2 | `POST /v1/accounts` | 201 | 26 | `qa-fb048f29-fe26-49fb-9978-7b38032b8b5f` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-28197d91-674f-4aad-aa46-171f662b17d2` |
| 4 | `POST /v1/conversations` | 201 | 49 | `qa-9455e991-ab5f-4016-9285-379515fccd66` |
| 5 | `POST /v1/conversations/{id}/close` | 200 | 46 | `qa-c04523c8-11a6-4bb5-8a1e-d42f954eb276` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-2e9b99f4-8762-433e-84e2-0936d2a8473f` |
| 7 | `POST /v1/conversations/{id}/messages` | 409 | 38 | `qa-1bfd7aa1-5ee5-4867-96b8-bb5e967d8716` |
| 8 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-a0cc699d-b226-4275-8715-c45f4f69a485` |
| 9 | `POST /v1/auth/token` | 401 | 9 | `qa-8f7d3bbe-513c-4c5f-af81-412e9ab285ea` |
| 10 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-cd241c15-5d13-4fa2-b081-433deb349804` |
| 11 | `POST /v1/auth/token` | 401 | 6 | `qa-0ae2a866-f454-4c89-82f4-e717a9215203` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d0e4f069-a272-44a0-a5ad-1495b42c1da4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0e4f069-a272-44a0-a5ad-1495b42c1da4
Content-Type: application/json

--- request body ---
{"handle":"qa-f24f53e10318","displayName":"QA f24f53e10318","password":"****","region":"eu"}

--- response: 201 in 419 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0e4f069-a272-44a0-a5ad-1495b42c1da4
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
Location: /v1/accounts/qa-f24f53e10318
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e0db6732-8070-4754-a1bc-d2e22c5d5183","handle":"qa-f24f53e10318","displayName":"QA f24f53e10318","region":"eu","role":"user","createdAt":"2026-12-13T16:11:34.156082311Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-fb048f29-fe26-49fb-9978-7b38032b8b5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb048f29-fe26-49fb-9978-7b38032b8b5f
Content-Type: application/json

--- request body ---
{"handle":"qa-1a57e31a80c5","displayName":"QA 1a57e31a80c5","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb048f29-fe26-49fb-9978-7b38032b8b5f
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
Location: /v1/accounts/qa-1a57e31a80c5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d0567371-fa1e-49d3-b986-4116a07d4de6","handle":"qa-1a57e31a80c5","displayName":"QA 1a57e31a80c5","region":"eu","role":"user","createdAt":"2026-12-13T16:11:34.569942678Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-28197d91-674f-4aad-aa46-171f662b17d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28197d91-674f-4aad-aa46-171f662b17d2
Content-Type: application/json

--- request body ---
{"handle":"qa-f24f53e10318","password":"****"}

--- response: 200 in 30 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-28197d91-674f-4aad-aa46-171f662b17d2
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e0db6732-8070-4754-a1bc-d2e22c5d5183"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9455e991-ab5f-4016-9285-379515fccd66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9455e991-ab5f-4016-9285-379515fccd66
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1a57e31a80c5","subject":"Quick question","message":"Hi"}

--- response: 201 in 49 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-9455e991-ab5f-4016-9285-379515fccd66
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
Location: /v1/conversations/cnv_9d49d374-bdfe-48ae-a8b1-e324fd5ec56a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9d49d374-bdfe-48ae-a8b1-e324fd5ec56a","subject":"Quick question","status":"open","region":"eu","participants":["qa-f24f53e10318","qa-1a57e31a80c5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:34.704721086Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_9d49d374-bdfe-48ae-a8b1-e324fd5ec56a/close
correlation: qa-c04523c8-11a6-4bb5-8a1e-d42f954eb276

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c04523c8-11a6-4bb5-8a1e-d42f954eb276
Content-Type: application/json

--- response: 200 in 46 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-c04523c8-11a6-4bb5-8a1e-d42f954eb276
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

{"id":"cnv_9d49d374-bdfe-48ae-a8b1-e324fd5ec56a","subject":"Quick question","status":"closed","region":"eu","participants":["qa-f24f53e10318","qa-1a57e31a80c5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:34.704721086Z","closedAt":"2026-12-13T16:11:34.841304476Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2e9b99f4-8762-433e-84e2-0936d2a8473f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e9b99f4-8762-433e-84e2-0936d2a8473f
Content-Type: application/json

--- request body ---
{"handle":"qa-1a57e31a80c5","password":"****"}

--- response: 200 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e9b99f4-8762-433e-84e2-0936d2a8473f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d0567371-fa1e-49d3-b986-4116a07d4de6"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_9d49d374-bdfe-48ae-a8b1-e324fd5ec56a/messages
correlation: qa-1bfd7aa1-5ee5-4867-96b8-bb5e967d8716

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1bfd7aa1-5ee5-4867-96b8-bb5e967d8716
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 38 ms ---
Date: Sun, 13 Dec 2026 16:11:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1bfd7aa1-5ee5-4867-96b8-bb5e967d8716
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_9d49d374-bdfe-48ae-a8b1-e324fd5ec56a/messages","correlationId":"qa-1bfd7aa1-5ee5-4867-96b8-bb5e967d8716"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a0cc699d-b226-4275-8715-c45f4f69a485

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0cc699d-b226-4275-8715-c45f4f69a485
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:35 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a0cc699d-b226-4275-8715-c45f4f69a485
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-8f7d3bbe-513c-4c5f-af81-412e9ab285ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f7d3bbe-513c-4c5f-af81-412e9ab285ea
Content-Type: application/json

--- request body ---
{"handle":"qa-1a57e31a80c5","password":"****"}

--- response: 401 in 9 ms ---
Date: Sun, 13 Dec 2026 16:11:35 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8f7d3bbe-513c-4c5f-af81-412e9ab285ea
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8f7d3bbe-513c-4c5f-af81-412e9ab285ea"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cd241c15-5d13-4fa2-b081-433deb349804

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd241c15-5d13-4fa2-b081-433deb349804
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sun, 13 Dec 2026 16:11:36 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cd241c15-5d13-4fa2-b081-433deb349804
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
correlation: qa-0ae2a866-f454-4c89-82f4-e717a9215203

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ae2a866-f454-4c89-82f4-e717a9215203
Content-Type: application/json

--- request body ---
{"handle":"qa-f24f53e10318","password":"****"}

--- response: 401 in 6 ms ---
Date: Sun, 13 Dec 2026 16:11:36 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0ae2a866-f454-4c89-82f4-e717a9215203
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0ae2a866-f454-4c89-82f4-e717a9215203"}
```
