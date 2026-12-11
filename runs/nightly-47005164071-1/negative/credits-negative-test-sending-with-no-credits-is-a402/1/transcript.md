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
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-4851ac5c-3c01-43ee-9f84-cd24c6577d20` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-8b18ef78-97da-4595-b3eb-dc1d563ec165` |
| 3 | `POST /v1/auth/token` | 200 | 19 | `qa-bb0fe595-aeb7-4862-a176-959341bdfe8c` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-b9151467-c3a8-4650-aec0-4fa6b495af02` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 19 | `qa-1805a1f7-ec7a-4842-9fb9-e91e4de4749a` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 10 | `qa-1fbb1179-ab43-43c3-a96e-b4b7f17a064b` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 11 | `qa-5f8efaf9-dfdb-4fcc-9a21-3344d132b8b9` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 7 | `qa-50fe0df4-ea56-4c1e-b979-3aa99bdfe9c1` |
| 9 | `GET /v1/credits/balance` | 200 | 6 | `qa-eacf7c89-c7c7-4568-99b8-7f471edc4a84` |
| 10 | `POST /v1/conversations/{id}/messages` | 402 | 9 | `qa-2a3d1c3f-12fd-41fd-8464-ff6b6dbb94f8` |
| 11 | `GET /v1/credits/ledger` | 200 | 12 | `qa-7a265d49-93e8-4d2d-b1af-5d7ede1019bf` |
| 12 | `POST /v1/auth/token` | 200 | 10 | `qa-de51b080-092c-47ad-afcf-c4697a54395e` |
| 13 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-a1a55ea8-1ab0-44a1-a2db-dbcb3f0b9c2a` |
| 14 | `POST /v1/auth/token` | 401 | 7 | `qa-ce803428-f47f-48ee-931c-5d05d3ea3dab` |
| 15 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-d8e79741-7a87-4d3f-9403-843c8d563511` |
| 16 | `POST /v1/auth/token` | 401 | 7 | `qa-cb741ff6-837b-4c62-b4c1-42eb36ecf1e0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4851ac5c-3c01-43ee-9f84-cd24c6577d20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4851ac5c-3c01-43ee-9f84-cd24c6577d20
Content-Type: application/json

--- request body ---
{"handle":"qa-e2db048e9689","displayName":"QA e2db048e9689","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-4851ac5c-3c01-43ee-9f84-cd24c6577d20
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
Location: /v1/accounts/qa-e2db048e9689
X-Served-Region: eu
Content-Length: 181

{"id":"acc_017ceaa2-1939-4704-b404-8956b249fc3b","handle":"qa-e2db048e9689","displayName":"QA e2db048e9689","region":"eu","role":"user","createdAt":"2026-12-03T00:40:53.326159402Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8b18ef78-97da-4595-b3eb-dc1d563ec165

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b18ef78-97da-4595-b3eb-dc1d563ec165
Content-Type: application/json

--- request body ---
{"handle":"qa-6101ba9db030","displayName":"QA 6101ba9db030","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b18ef78-97da-4595-b3eb-dc1d563ec165
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Location: /v1/accounts/qa-6101ba9db030
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b66a9f2f-e867-4e61-8907-6c8ca8c5489f","handle":"qa-6101ba9db030","displayName":"QA 6101ba9db030","region":"eu","role":"user","createdAt":"2026-12-03T00:40:53.362023433Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-bb0fe595-aeb7-4862-a176-959341bdfe8c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb0fe595-aeb7-4862-a176-959341bdfe8c
Content-Type: application/json

--- request body ---
{"handle":"qa-e2db048e9689","password":"****"}

--- response: 200 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb0fe595-aeb7-4862-a176-959341bdfe8c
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_017ceaa2-1939-4704-b404-8956b249fc3b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b9151467-c3a8-4650-aec0-4fa6b495af02

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9151467-c3a8-4650-aec0-4fa6b495af02
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6101ba9db030","subject":"Many messages","message":"1"}

--- response: 201 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9151467-c3a8-4650-aec0-4fa6b495af02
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
Location: /v1/conversations/cnv_6bdd67ca-47fe-45c3-aee2-d357b7b00076
X-Data-Region: eu
Content-Length: 236

{"id":"cnv_6bdd67ca-47fe-45c3-aee2-d357b7b00076","subject":"Many messages","status":"open","region":"eu","participants":["qa-e2db048e9689","qa-6101ba9db030"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:53.431068167Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_6bdd67ca-47fe-45c3-aee2-d357b7b00076/messages
correlation: qa-1805a1f7-ec7a-4842-9fb9-e91e4de4749a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1805a1f7-ec7a-4842-9fb9-e91e4de4749a
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-1805a1f7-ec7a-4842-9fb9-e91e4de4749a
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

{"id":"msg_3e3a1204-e4a2-4c63-8164-b957b5c78c17","conversationId":"cnv_6bdd67ca-47fe-45c3-aee2-d357b7b00076","sender":"qa-e2db048e9689","body":"2","createdAt":"2026-12-03T00:40:53.457052091Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_6bdd67ca-47fe-45c3-aee2-d357b7b00076/messages
correlation: qa-1fbb1179-ab43-43c3-a96e-b4b7f17a064b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1fbb1179-ab43-43c3-a96e-b4b7f17a064b
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-1fbb1179-ab43-43c3-a96e-b4b7f17a064b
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

{"id":"msg_0939f085-bcf0-4801-a374-7cc6c7e9f4af","conversationId":"cnv_6bdd67ca-47fe-45c3-aee2-d357b7b00076","sender":"qa-e2db048e9689","body":"3","createdAt":"2026-12-03T00:40:53.487182873Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_6bdd67ca-47fe-45c3-aee2-d357b7b00076/messages
correlation: qa-5f8efaf9-dfdb-4fcc-9a21-3344d132b8b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f8efaf9-dfdb-4fcc-9a21-3344d132b8b9
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f8efaf9-dfdb-4fcc-9a21-3344d132b8b9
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

{"id":"msg_c719282c-fb37-44f8-a828-d928153e140e","conversationId":"cnv_6bdd67ca-47fe-45c3-aee2-d357b7b00076","sender":"qa-e2db048e9689","body":"4","createdAt":"2026-12-03T00:40:53.503586515Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_6bdd67ca-47fe-45c3-aee2-d357b7b00076/messages
correlation: qa-50fe0df4-ea56-4c1e-b979-3aa99bdfe9c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50fe0df4-ea56-4c1e-b979-3aa99bdfe9c1
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-50fe0df4-ea56-4c1e-b979-3aa99bdfe9c1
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

{"id":"msg_012c8e6b-7ce0-48f3-8f3b-36c7df637209","conversationId":"cnv_6bdd67ca-47fe-45c3-aee2-d357b7b00076","sender":"qa-e2db048e9689","body":"5","createdAt":"2026-12-03T00:40:53.520197171Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-eacf7c89-c7c7-4568-99b8-7f471edc4a84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eacf7c89-c7c7-4568-99b8-7f471edc4a84
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-eacf7c89-c7c7-4568-99b8-7f471edc4a84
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

{"balance":0,"currency":"credits","accountId":"acc_017ceaa2-1939-4704-b404-8956b249fc3b"}
```

## 10. POST /v1/conversations/{id}/messages

```text
#10 POST http://localhost:7070/v1/conversations/cnv_6bdd67ca-47fe-45c3-aee2-d357b7b00076/messages
correlation: qa-2a3d1c3f-12fd-41fd-8464-ff6b6dbb94f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a3d1c3f-12fd-41fd-8464-ff6b6dbb94f8
Content-Type: application/json

--- request body ---
{"body":"6"}

--- response: 402 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2a3d1c3f-12fd-41fd-8464-ff6b6dbb94f8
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations/cnv_6bdd67ca-47fe-45c3-aee2-d357b7b00076/messages","correlationId":"qa-2a3d1c3f-12fd-41fd-8464-ff6b6dbb94f8"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-7a265d49-93e8-4d2d-b1af-5d7ede1019bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a265d49-93e8-4d2d-b1af-5d7ede1019bf
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a265d49-93e8-4d2d-b1af-5d7ede1019bf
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

{"items":[{"id":"led_29bf63da-3c15-41a4-96f6-c90ebcc98277","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-03T00:40:53.326166155Z"},{"id":"led_915ada4c-4d18-4e53-9dbd-9af6b9934a09","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_6bdd67ca-47fe-45c3-aee2-d357b7b00076","createdAt":"2026-12-03T00:40:53.431027331Z"},{"id":"led_ae602fab-5024-42a8-9692-cfa00eb6e8e9","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_3e3a1204-e4a2-4c63-8164-b957b5c78c17","createdAt":"2026-12-03T00:40:53.457015423Z"},{"id":"led_50a01c31-ed27-4aa3-96f6-ee699713c5e6","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_0939f085-bcf0-4801-a374-7cc6c7e9f4af","createdAt":"2026-12-03T00:40:53.487146154Z"},{"id":"led_8ce8017f-84f3-48a0-aee1-c6521bdf10af","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_c719282c-fb37-44f8-a828-d928153e140e","createdAt":"2026-12-03T00:40:53.503541019Z"},{"id":"led_9048284e-4861-4a67-bb30-452e052b4fbd","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_012c8e6b-7ce0-48f3-8f3b-36c7df637209","createdAt":"2026-12-03T00:40:53.520156985Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-de51b080-092c-47ad-afcf-c4697a54395e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de51b080-092c-47ad-afcf-c4697a54395e
Content-Type: application/json

--- request body ---
{"handle":"qa-6101ba9db030","password":"****"}

--- response: 200 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-de51b080-092c-47ad-afcf-c4697a54395e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b66a9f2f-e867-4e61-8907-6c8ca8c5489f"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a1a55ea8-1ab0-44a1-a2db-dbcb3f0b9c2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1a55ea8-1ab0-44a1-a2db-dbcb3f0b9c2a
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a1a55ea8-1ab0-44a1-a2db-dbcb3f0b9c2a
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
correlation: qa-ce803428-f47f-48ee-931c-5d05d3ea3dab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce803428-f47f-48ee-931c-5d05d3ea3dab
Content-Type: application/json

--- request body ---
{"handle":"qa-6101ba9db030","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ce803428-f47f-48ee-931c-5d05d3ea3dab
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ce803428-f47f-48ee-931c-5d05d3ea3dab"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d8e79741-7a87-4d3f-9403-843c8d563511

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8e79741-7a87-4d3f-9403-843c8d563511
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d8e79741-7a87-4d3f-9403-843c8d563511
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
correlation: qa-cb741ff6-837b-4c62-b4c1-42eb36ecf1e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb741ff6-837b-4c62-b4c1-42eb36ecf1e0
Content-Type: application/json

--- request body ---
{"handle":"qa-e2db048e9689","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cb741ff6-837b-4c62-b4c1-42eb36ecf1e0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cb741ff6-837b-4c62-b4c1-42eb36ecf1e0"}
```
