# Transcript: With no credits left, a message is a 402 and nothing is charged

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.CreditsNegativeTest#sendingWithNoCreditsIsA402` |
| Features | FEAT-LEDGER-02, FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 16 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 11 | `qa-7f61315e-4640-40f8-b39d-a40deae9b3d6` |
| 2 | `POST /v1/accounts` | 201 | 16 | `qa-9f13636b-1881-4db8-a025-e96bc6e3b3dd` |
| 3 | `POST /v1/auth/token` | 200 | 10 | `qa-d5807325-a2a0-48a7-af2c-e38f3440cc1e` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-9cc0cb50-1a42-4f91-9e98-1fc803b3f4ab` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 19 | `qa-ede440fd-adad-41aa-9262-4f40f687d0ad` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 7 | `qa-deff9f32-7267-4366-8d55-8579dfed84b1` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 7 | `qa-bcb0bb2e-4867-4092-9dda-1fd0d8086278` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 18 | `qa-d6cf5c35-1236-43b4-92cb-4b21f13ddec6` |
| 9 | `GET /v1/credits/balance` | 200 | 11 | `qa-72add366-6ea8-46e7-9224-595448eb4b3f` |
| 10 | `POST /v1/conversations/{id}/messages` | 402 | 8 | `qa-30222460-7e06-49b0-be98-81bf73f8c0d1` |
| 11 | `GET /v1/credits/ledger` | 200 | 13 | `qa-4b5ae261-1f12-4311-8d37-43c2f76f63bd` |
| 12 | `POST /v1/auth/token` | 200 | 10 | `qa-782e15fa-3d09-4c14-a168-4d4eb8b0f139` |
| 13 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-84efdb03-e20e-4012-b45d-7f5f0393a683` |
| 14 | `POST /v1/auth/token` | 401 | 5 | `qa-43681715-877b-4748-a050-ac5394f25e0d` |
| 15 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-23ab8092-3fe3-4a4d-a3da-129af23aabba` |
| 16 | `POST /v1/auth/token` | 401 | 6 | `qa-3e73613c-109c-47a9-9e93-56524af14fb2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7f61315e-4640-40f8-b39d-a40deae9b3d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f61315e-4640-40f8-b39d-a40deae9b3d6
Content-Type: application/json

--- request body ---
{"handle":"qa-0d7a8cfec585","displayName":"QA 0d7a8cfec585","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-7f61315e-4640-40f8-b39d-a40deae9b3d6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Location: /v1/accounts/qa-0d7a8cfec585
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a21eaa04-eb68-420a-9d4f-56a581a6fa98","handle":"qa-0d7a8cfec585","displayName":"QA 0d7a8cfec585","region":"eu","role":"user","createdAt":"2026-12-10T16:58:14.647347939Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9f13636b-1881-4db8-a025-e96bc6e3b3dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f13636b-1881-4db8-a025-e96bc6e3b3dd
Content-Type: application/json

--- request body ---
{"handle":"qa-809dc08063da","displayName":"QA 809dc08063da","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f13636b-1881-4db8-a025-e96bc6e3b3dd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Location: /v1/accounts/qa-809dc08063da
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c39676b8-e2f6-46c8-9c8e-daab2577115b","handle":"qa-809dc08063da","displayName":"QA 809dc08063da","region":"eu","role":"user","createdAt":"2026-12-10T16:58:14.669859633Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d5807325-a2a0-48a7-af2c-e38f3440cc1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5807325-a2a0-48a7-af2c-e38f3440cc1e
Content-Type: application/json

--- request body ---
{"handle":"qa-0d7a8cfec585","password":"****"}

--- response: 200 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-d5807325-a2a0-48a7-af2c-e38f3440cc1e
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a21eaa04-eb68-420a-9d4f-56a581a6fa98"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-9cc0cb50-1a42-4f91-9e98-1fc803b3f4ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cc0cb50-1a42-4f91-9e98-1fc803b3f4ab
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-809dc08063da","subject":"Many messages","message":"1"}

--- response: 201 in 15 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-9cc0cb50-1a42-4f91-9e98-1fc803b3f4ab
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
Location: /v1/conversations/cnv_5e2221af-bdf8-465a-895d-c2f632663f04
X-Data-Region: eu
Content-Length: 236

{"id":"cnv_5e2221af-bdf8-465a-895d-c2f632663f04","subject":"Many messages","status":"open","region":"eu","participants":["qa-0d7a8cfec585","qa-809dc08063da"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:14.719774522Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_5e2221af-bdf8-465a-895d-c2f632663f04/messages
correlation: qa-ede440fd-adad-41aa-9262-4f40f687d0ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ede440fd-adad-41aa-9262-4f40f687d0ad
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 19 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-ede440fd-adad-41aa-9262-4f40f687d0ad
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
Content-Length: 192

{"id":"msg_ef722254-86d5-47ef-84e5-eb919556ab7e","conversationId":"cnv_5e2221af-bdf8-465a-895d-c2f632663f04","sender":"qa-0d7a8cfec585","body":"2","createdAt":"2026-12-10T16:58:14.744670483Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_5e2221af-bdf8-465a-895d-c2f632663f04/messages
correlation: qa-deff9f32-7267-4366-8d55-8579dfed84b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-deff9f32-7267-4366-8d55-8579dfed84b1
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-deff9f32-7267-4366-8d55-8579dfed84b1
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
Content-Length: 192

{"id":"msg_59794a5e-05e6-4e86-b53b-66ea7e1eb63a","conversationId":"cnv_5e2221af-bdf8-465a-895d-c2f632663f04","sender":"qa-0d7a8cfec585","body":"3","createdAt":"2026-12-10T16:58:14.769513946Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_5e2221af-bdf8-465a-895d-c2f632663f04/messages
correlation: qa-bcb0bb2e-4867-4092-9dda-1fd0d8086278

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcb0bb2e-4867-4092-9dda-1fd0d8086278
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-bcb0bb2e-4867-4092-9dda-1fd0d8086278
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
Content-Length: 192

{"id":"msg_129c48dc-8288-4e65-b707-39b9a7cac1d1","conversationId":"cnv_5e2221af-bdf8-465a-895d-c2f632663f04","sender":"qa-0d7a8cfec585","body":"4","createdAt":"2026-12-10T16:58:14.783696584Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_5e2221af-bdf8-465a-895d-c2f632663f04/messages
correlation: qa-d6cf5c35-1236-43b4-92cb-4b21f13ddec6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6cf5c35-1236-43b4-92cb-4b21f13ddec6
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 18 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6cf5c35-1236-43b4-92cb-4b21f13ddec6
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
Content-Length: 192

{"id":"msg_3b1d52b8-4a72-447f-90eb-391b72f16322","conversationId":"cnv_5e2221af-bdf8-465a-895d-c2f632663f04","sender":"qa-0d7a8cfec585","body":"5","createdAt":"2026-12-10T16:58:14.809479174Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-72add366-6ea8-46e7-9224-595448eb4b3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72add366-6ea8-46e7-9224-595448eb4b3f
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-72add366-6ea8-46e7-9224-595448eb4b3f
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
Content-Length: 89

{"balance":0,"currency":"credits","accountId":"acc_a21eaa04-eb68-420a-9d4f-56a581a6fa98"}
```

## 10. POST /v1/conversations/{id}/messages

```text
#10 POST http://localhost:7070/v1/conversations/cnv_5e2221af-bdf8-465a-895d-c2f632663f04/messages
correlation: qa-30222460-7e06-49b0-be98-81bf73f8c0d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30222460-7e06-49b0-be98-81bf73f8c0d1
Content-Type: application/json

--- request body ---
{"body":"6"}

--- response: 402 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-30222460-7e06-49b0-be98-81bf73f8c0d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 53
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 320

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations/cnv_5e2221af-bdf8-465a-895d-c2f632663f04/messages","correlationId":"qa-30222460-7e06-49b0-be98-81bf73f8c0d1"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-4b5ae261-1f12-4311-8d37-43c2f76f63bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b5ae261-1f12-4311-8d37-43c2f76f63bd
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b5ae261-1f12-4311-8d37-43c2f76f63bd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 52
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 1169

{"items":[{"id":"led_a7da8d73-c756-4da4-9b3c-75c4487cb8f9","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-10T16:58:14.647361279Z"},{"id":"led_e0a4d530-225a-4b11-a0e8-270a8a124ed7","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_5e2221af-bdf8-465a-895d-c2f632663f04","createdAt":"2026-12-10T16:58:14.719750596Z"},{"id":"led_7e59b5c6-554b-403f-976a-058418f224c2","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_ef722254-86d5-47ef-84e5-eb919556ab7e","createdAt":"2026-12-10T16:58:14.744645476Z"},{"id":"led_a4690500-7309-4fe6-b60a-4460b0c70cdd","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_59794a5e-05e6-4e86-b53b-66ea7e1eb63a","createdAt":"2026-12-10T16:58:14.769489659Z"},{"id":"led_73957cf4-fe55-4133-97bb-6744ef0b0eed","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_129c48dc-8288-4e65-b707-39b9a7cac1d1","createdAt":"2026-12-10T16:58:14.783660650Z"},{"id":"led_5525a92e-3669-4496-aa69-68d70d29d1c0","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_3b1d52b8-4a72-447f-90eb-391b72f16322","createdAt":"2026-12-10T16:58:14.809440105Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-782e15fa-3d09-4c14-a168-4d4eb8b0f139

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-782e15fa-3d09-4c14-a168-4d4eb8b0f139
Content-Type: application/json

--- request body ---
{"handle":"qa-809dc08063da","password":"****"}

--- response: 200 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-782e15fa-3d09-4c14-a168-4d4eb8b0f139
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c39676b8-e2f6-46c8-9c8e-daab2577115b"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-84efdb03-e20e-4012-b45d-7f5f0393a683

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84efdb03-e20e-4012-b45d-7f5f0393a683
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-84efdb03-e20e-4012-b45d-7f5f0393a683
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
```

## 14. POST /v1/auth/token

```text
#14 POST http://localhost:7070/v1/auth/token
correlation: qa-43681715-877b-4748-a050-ac5394f25e0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43681715-877b-4748-a050-ac5394f25e0d
Content-Type: application/json

--- request body ---
{"handle":"qa-809dc08063da","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-43681715-877b-4748-a050-ac5394f25e0d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-43681715-877b-4748-a050-ac5394f25e0d"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-23ab8092-3fe3-4a4d-a3da-129af23aabba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23ab8092-3fe3-4a4d-a3da-129af23aabba
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Thu, 10 Dec 2026 16:58:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-23ab8092-3fe3-4a4d-a3da-129af23aabba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 51
RateLimit-Reset: 10
X-Served-Region: eu
```

## 16. POST /v1/auth/token

```text
#16 POST http://localhost:7070/v1/auth/token
correlation: qa-3e73613c-109c-47a9-9e93-56524af14fb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e73613c-109c-47a9-9e93-56524af14fb2
Content-Type: application/json

--- request body ---
{"handle":"qa-0d7a8cfec585","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3e73613c-109c-47a9-9e93-56524af14fb2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3e73613c-109c-47a9-9e93-56524af14fb2"}
```
