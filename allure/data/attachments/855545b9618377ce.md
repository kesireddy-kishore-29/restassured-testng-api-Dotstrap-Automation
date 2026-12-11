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
| 1 | `POST /v1/accounts` | 201 | 418 | `qa-07196f6f-cc5b-4243-b15d-36e3151a5a47` |
| 2 | `POST /v1/accounts` | 201 | 15 | `qa-ed665757-006f-4ce1-9d00-40b515873116` |
| 3 | `POST /v1/auth/token` | 200 | 17 | `qa-5c97ed50-dffa-4736-8991-09906c5fa8d6` |
| 4 | `POST /v1/conversations` | 201 | 56 | `qa-92256bec-e645-4e29-9e73-ae403d632ee4` |
| 5 | `POST /v1/conversations/{id}/close` | 200 | 10 | `qa-3798082f-37e0-425f-8d5e-1bd4cde8eff7` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-c43c6fc6-1ab8-4ceb-9504-3c996a51c086` |
| 7 | `POST /v1/conversations/{id}/messages` | 409 | 20 | `qa-a7f72824-65ce-4188-a050-e4b950d386d2` |
| 8 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-ded03075-dae5-4761-aaeb-a0a6ee58cfaf` |
| 9 | `POST /v1/auth/token` | 401 | 4 | `qa-599f7eff-0c88-4871-aaec-8d903c5a65bc` |
| 10 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-d3f9fd56-49f1-49f7-89cc-9f867169f0b7` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-fed6407e-a7ae-4751-92f1-44f9a7086bfb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-07196f6f-cc5b-4243-b15d-36e3151a5a47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07196f6f-cc5b-4243-b15d-36e3151a5a47
Content-Type: application/json

--- request body ---
{"handle":"qa-8d73cb704576","displayName":"QA 8d73cb704576","password":"****","region":"eu"}

--- response: 201 in 418 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-07196f6f-cc5b-4243-b15d-36e3151a5a47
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
Location: /v1/accounts/qa-8d73cb704576
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a33ab9c1-5ba1-4299-b2c2-03c2f195e14d","handle":"qa-8d73cb704576","displayName":"QA 8d73cb704576","region":"eu","role":"user","createdAt":"2026-12-11T18:22:08.498518014Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ed665757-006f-4ce1-9d00-40b515873116

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed665757-006f-4ce1-9d00-40b515873116
Content-Type: application/json

--- request body ---
{"handle":"qa-7d009763080e","displayName":"QA 7d009763080e","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed665757-006f-4ce1-9d00-40b515873116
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
Location: /v1/accounts/qa-7d009763080e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bf69ef84-0139-487b-8d27-fa611173aaea","handle":"qa-7d009763080e","displayName":"QA 7d009763080e","region":"eu","role":"user","createdAt":"2026-12-11T18:22:08.855621146Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5c97ed50-dffa-4736-8991-09906c5fa8d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c97ed50-dffa-4736-8991-09906c5fa8d6
Content-Type: application/json

--- request body ---
{"handle":"qa-8d73cb704576","password":"****"}

--- response: 200 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c97ed50-dffa-4736-8991-09906c5fa8d6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a33ab9c1-5ba1-4299-b2c2-03c2f195e14d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-92256bec-e645-4e29-9e73-ae403d632ee4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-92256bec-e645-4e29-9e73-ae403d632ee4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7d009763080e","subject":"Quick question","message":"Hi"}

--- response: 201 in 56 ms ---
Date: Fri, 11 Dec 2026 18:22:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-92256bec-e645-4e29-9e73-ae403d632ee4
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
Location: /v1/conversations/cnv_b1e00f3b-2418-402b-baf7-b6aede438a1e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_b1e00f3b-2418-402b-baf7-b6aede438a1e","subject":"Quick question","status":"open","region":"eu","participants":["qa-8d73cb704576","qa-7d009763080e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:08.970636339Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_b1e00f3b-2418-402b-baf7-b6aede438a1e/close
correlation: qa-3798082f-37e0-425f-8d5e-1bd4cde8eff7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3798082f-37e0-425f-8d5e-1bd4cde8eff7
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-3798082f-37e0-425f-8d5e-1bd4cde8eff7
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

{"id":"cnv_b1e00f3b-2418-402b-baf7-b6aede438a1e","subject":"Quick question","status":"closed","region":"eu","participants":["qa-8d73cb704576","qa-7d009763080e"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:08.970636339Z","closedAt":"2026-12-11T18:22:09.074905706Z"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c43c6fc6-1ab8-4ceb-9504-3c996a51c086

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c43c6fc6-1ab8-4ceb-9504-3c996a51c086
Content-Type: application/json

--- request body ---
{"handle":"qa-7d009763080e","password":"****"}

--- response: 200 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-c43c6fc6-1ab8-4ceb-9504-3c996a51c086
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bf69ef84-0139-487b-8d27-fa611173aaea"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_b1e00f3b-2418-402b-baf7-b6aede438a1e/messages
correlation: qa-a7f72824-65ce-4188-a050-e4b950d386d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7f72824-65ce-4188-a050-e4b950d386d2
Content-Type: application/json

--- request body ---
{"body":"One more thing"}

--- response: 409 in 20 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a7f72824-65ce-4188-a050-e4b950d386d2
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

{"type":"https://reference-service.example/problems/conversation-closed","title":"Conversation closed","status":409,"detail":"The conversation has been closed and accepts no more messages.","instance":"/v1/conversations/cnv_b1e00f3b-2418-402b-baf7-b6aede438a1e/messages","correlationId":"qa-a7f72824-65ce-4188-a050-e4b950d386d2"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ded03075-dae5-4761-aaeb-a0a6ee58cfaf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ded03075-dae5-4761-aaeb-a0a6ee58cfaf
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ded03075-dae5-4761-aaeb-a0a6ee58cfaf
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
correlation: qa-599f7eff-0c88-4871-aaec-8d903c5a65bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-599f7eff-0c88-4871-aaec-8d903c5a65bc
Content-Type: application/json

--- request body ---
{"handle":"qa-7d009763080e","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-599f7eff-0c88-4871-aaec-8d903c5a65bc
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-599f7eff-0c88-4871-aaec-8d903c5a65bc"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d3f9fd56-49f1-49f7-89cc-9f867169f0b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3f9fd56-49f1-49f7-89cc-9f867169f0b7
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d3f9fd56-49f1-49f7-89cc-9f867169f0b7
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
correlation: qa-fed6407e-a7ae-4751-92f1-44f9a7086bfb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fed6407e-a7ae-4751-92f1-44f9a7086bfb
Content-Type: application/json

--- request body ---
{"handle":"qa-8d73cb704576","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 11 Dec 2026 18:22:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fed6407e-a7ae-4751-92f1-44f9a7086bfb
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fed6407e-a7ae-4751-92f1-44f9a7086bfb"}
```
