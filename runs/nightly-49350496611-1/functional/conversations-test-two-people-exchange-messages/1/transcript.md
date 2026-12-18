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
| 1 | `POST /v1/accounts` | 201 | 311 | `qa-c7299c6b-3c55-48f6-a80d-60244bbb387f` |
| 2 | `POST /v1/accounts` | 201 | 34 | `qa-6e8efd6a-8a9c-47e2-89bc-409a71b07ed3` |
| 3 | `POST /v1/auth/token` | 200 | 36 | `qa-d698af95-ff01-43d2-8353-a26945b273c2` |
| 4 | `POST /v1/conversations` | 201 | 33 | `qa-ae8e3cb4-a2b0-4563-9fc5-63e7b0ee4e8e` |
| 5 | `POST /v1/auth/token` | 200 | 17 | `qa-6aac9dc0-8260-4200-b4b1-767b69101e5c` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 31 | `qa-4349e0a5-0edc-49ad-89ae-15ceae634470` |
| 7 | `GET /v1/conversations/{id}/messages` | 200 | 24 | `qa-f8466828-ff66-4bbb-a9ec-5533bb391445` |
| 8 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-4d7c22b6-59fe-4737-881b-b0fd7121e787` |
| 9 | `POST /v1/auth/token` | 401 | 5 | `qa-4232e1c2-8198-4d01-a1da-fc6583c9e9ee` |
| 10 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-5c1aaf37-527d-492d-8cda-e8da1f5a32d2` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-b40ce259-32ad-45cd-abb6-c5a115401066` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c7299c6b-3c55-48f6-a80d-60244bbb387f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7299c6b-3c55-48f6-a80d-60244bbb387f
Content-Type: application/json

--- request body ---
{"handle":"qa-26ff44d47d05","displayName":"QA 26ff44d47d05","password":"****","region":"eu"}

--- response: 201 in 311 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7299c6b-3c55-48f6-a80d-60244bbb387f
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
Location: /v1/accounts/qa-26ff44d47d05
X-Served-Region: eu
Content-Length: 181

{"id":"acc_71161792-beac-4cac-8d64-4c7f8c9d9b73","handle":"qa-26ff44d47d05","displayName":"QA 26ff44d47d05","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.491476812Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6e8efd6a-8a9c-47e2-89bc-409a71b07ed3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e8efd6a-8a9c-47e2-89bc-409a71b07ed3
Content-Type: application/json

--- request body ---
{"handle":"qa-9adca2aa00d8","displayName":"QA 9adca2aa00d8","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e8efd6a-8a9c-47e2-89bc-409a71b07ed3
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
Location: /v1/accounts/qa-9adca2aa00d8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e77bad52-e6c1-4d22-991d-453fc9da475e","handle":"qa-9adca2aa00d8","displayName":"QA 9adca2aa00d8","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.774274728Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d698af95-ff01-43d2-8353-a26945b273c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d698af95-ff01-43d2-8353-a26945b273c2
Content-Type: application/json

--- request body ---
{"handle":"qa-26ff44d47d05","password":"****"}

--- response: 200 in 36 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-d698af95-ff01-43d2-8353-a26945b273c2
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_71161792-beac-4cac-8d64-4c7f8c9d9b73"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ae8e3cb4-a2b0-4563-9fc5-63e7b0ee4e8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae8e3cb4-a2b0-4563-9fc5-63e7b0ee4e8e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9adca2aa00d8","subject":"Lunch?","message":"Free on Friday?"}

--- response: 201 in 33 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae8e3cb4-a2b0-4563-9fc5-63e7b0ee4e8e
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
Location: /v1/conversations/cnv_3c696768-52d4-43a1-a1a3-3fe08372b856
X-Data-Region: eu
Content-Length: 229

{"id":"cnv_3c696768-52d4-43a1-a1a3-3fe08372b856","subject":"Lunch?","status":"open","region":"eu","participants":["qa-26ff44d47d05","qa-9adca2aa00d8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:32.920676329Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-6aac9dc0-8260-4200-b4b1-767b69101e5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6aac9dc0-8260-4200-b4b1-767b69101e5c
Content-Type: application/json

--- request body ---
{"handle":"qa-9adca2aa00d8","password":"****"}

--- response: 200 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-6aac9dc0-8260-4200-b4b1-767b69101e5c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e77bad52-e6c1-4d22-991d-453fc9da475e"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_3c696768-52d4-43a1-a1a3-3fe08372b856/messages
correlation: qa-4349e0a5-0edc-49ad-89ae-15ceae634470

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4349e0a5-0edc-49ad-89ae-15ceae634470
Content-Type: application/json

--- request body ---
{"body":"Friday works"}

--- response: 201 in 31 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-4349e0a5-0edc-49ad-89ae-15ceae634470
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

{"id":"msg_38fcd7db-f067-45d1-8f5f-964dbcae59c2","conversationId":"cnv_3c696768-52d4-43a1-a1a3-3fe08372b856","sender":"qa-9adca2aa00d8","body":"Friday works","createdAt":"2026-12-14T17:40:33.047027752Z"}
```

## 7. GET /v1/conversations/{id}/messages

```text
#7 GET http://localhost:7070/v1/conversations/cnv_3c696768-52d4-43a1-a1a3-3fe08372b856/messages
correlation: qa-f8466828-ff66-4bbb-a9ec-5533bb391445

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8466828-ff66-4bbb-a9ec-5533bb391445
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-f8466828-ff66-4bbb-a9ec-5533bb391445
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

{"items":[{"id":"msg_4f3c854e-9bcd-468d-b670-9e84078bc9df","conversationId":"cnv_3c696768-52d4-43a1-a1a3-3fe08372b856","sender":"qa-26ff44d47d05","body":"Free on Friday?","createdAt":"2026-12-14T17:40:32.920954085Z"},{"id":"msg_38fcd7db-f067-45d1-8f5f-964dbcae59c2","conversationId":"cnv_3c696768-52d4-43a1-a1a3-3fe08372b856","sender":"qa-9adca2aa00d8","body":"Friday works","createdAt":"2026-12-14T17:40:33.047027752Z"}],"total":2}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4d7c22b6-59fe-4737-881b-b0fd7121e787

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d7c22b6-59fe-4737-881b-b0fd7121e787
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4d7c22b6-59fe-4737-881b-b0fd7121e787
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
correlation: qa-4232e1c2-8198-4d01-a1da-fc6583c9e9ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4232e1c2-8198-4d01-a1da-fc6583c9e9ee
Content-Type: application/json

--- request body ---
{"handle":"qa-9adca2aa00d8","password":"****"}

--- response: 401 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4232e1c2-8198-4d01-a1da-fc6583c9e9ee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4232e1c2-8198-4d01-a1da-fc6583c9e9ee"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5c1aaf37-527d-492d-8cda-e8da1f5a32d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c1aaf37-527d-492d-8cda-e8da1f5a32d2
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5c1aaf37-527d-492d-8cda-e8da1f5a32d2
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
correlation: qa-b40ce259-32ad-45cd-abb6-c5a115401066

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b40ce259-32ad-45cd-abb6-c5a115401066
Content-Type: application/json

--- request body ---
{"handle":"qa-26ff44d47d05","password":"****"}

--- response: 401 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b40ce259-32ad-45cd-abb6-c5a115401066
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b40ce259-32ad-45cd-abb6-c5a115401066"}
```
