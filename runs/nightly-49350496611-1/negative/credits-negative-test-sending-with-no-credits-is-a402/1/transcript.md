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
| 1 | `POST /v1/accounts` | 201 | 5 | `qa-586217cf-aed1-4f14-974c-3969cd99000a` |
| 2 | `POST /v1/accounts` | 201 | 8 | `qa-cea324f7-6d8d-4e15-ba21-872dd53a3696` |
| 3 | `POST /v1/auth/token` | 200 | 13 | `qa-068e29f4-8092-4dc9-af62-c980e5b5fdb0` |
| 4 | `POST /v1/conversations` | 201 | 6 | `qa-45379cad-cdf4-4bc5-81d1-41c6f5a79418` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 11 | `qa-11721f24-5e44-4aed-87f0-5c57bdb83b3a` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 9 | `qa-af4bc166-47a6-415b-bb15-9066748cc5a4` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 7 | `qa-8d0a7878-067a-49b7-b8fb-44b3e87beb58` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 5 | `qa-c797434b-58c9-4d38-9a89-cd4b1b51859d` |
| 9 | `GET /v1/credits/balance` | 200 | 6 | `qa-d31d1464-2a9e-487e-8060-52352a97a862` |
| 10 | `POST /v1/conversations/{id}/messages` | 402 | 10 | `qa-0bea5773-f767-45b2-b85b-5bb85b449e9b` |
| 11 | `GET /v1/credits/ledger` | 200 | 9 | `qa-0a75f068-02a6-4249-a241-e17da8a47eac` |
| 12 | `POST /v1/auth/token` | 200 | 10 | `qa-124f829c-6707-4798-a150-0f9790f020d8` |
| 13 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-b5503808-5e65-48f4-829c-3c4fa86ea21e` |
| 14 | `POST /v1/auth/token` | 401 | 6 | `qa-c61824bd-fa65-4f3f-a20e-6c592cfcb4d8` |
| 15 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-88de317d-7821-4b0d-ad1c-985a95f11f65` |
| 16 | `POST /v1/auth/token` | 401 | 11 | `qa-e7c4cbb0-6584-45e3-98b8-28caaa361dbb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-586217cf-aed1-4f14-974c-3969cd99000a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-586217cf-aed1-4f14-974c-3969cd99000a
Content-Type: application/json

--- request body ---
{"handle":"qa-08497df82044","displayName":"QA 08497df82044","password":"****","region":"eu"}

--- response: 201 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-586217cf-aed1-4f14-974c-3969cd99000a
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
Location: /v1/accounts/qa-08497df82044
X-Served-Region: eu
Content-Length: 181

{"id":"acc_97cde1df-15ab-4055-b3e4-4f5d0820dc4b","handle":"qa-08497df82044","displayName":"QA 08497df82044","region":"eu","role":"user","createdAt":"2026-12-14T17:40:20.781212812Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-cea324f7-6d8d-4e15-ba21-872dd53a3696

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cea324f7-6d8d-4e15-ba21-872dd53a3696
Content-Type: application/json

--- request body ---
{"handle":"qa-4579b43995b9","displayName":"QA 4579b43995b9","password":"****","region":"eu"}

--- response: 201 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-cea324f7-6d8d-4e15-ba21-872dd53a3696
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Location: /v1/accounts/qa-4579b43995b9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_51448b39-b0a2-43b7-9c75-184b7314e7ee","handle":"qa-4579b43995b9","displayName":"QA 4579b43995b9","region":"eu","role":"user","createdAt":"2026-12-14T17:40:20.792683208Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-068e29f4-8092-4dc9-af62-c980e5b5fdb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-068e29f4-8092-4dc9-af62-c980e5b5fdb0
Content-Type: application/json

--- request body ---
{"handle":"qa-08497df82044","password":"****"}

--- response: 200 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-068e29f4-8092-4dc9-af62-c980e5b5fdb0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_97cde1df-15ab-4055-b3e4-4f5d0820dc4b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-45379cad-cdf4-4bc5-81d1-41c6f5a79418

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45379cad-cdf4-4bc5-81d1-41c6f5a79418
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4579b43995b9","subject":"Many messages","message":"1"}

--- response: 201 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-45379cad-cdf4-4bc5-81d1-41c6f5a79418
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
Location: /v1/conversations/cnv_4abdccd9-4d0a-4789-a02d-1a493394099c
X-Data-Region: eu
Content-Length: 236

{"id":"cnv_4abdccd9-4d0a-4789-a02d-1a493394099c","subject":"Many messages","status":"open","region":"eu","participants":["qa-08497df82044","qa-4579b43995b9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:20.823768091Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_4abdccd9-4d0a-4789-a02d-1a493394099c/messages
correlation: qa-11721f24-5e44-4aed-87f0-5c57bdb83b3a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11721f24-5e44-4aed-87f0-5c57bdb83b3a
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-11721f24-5e44-4aed-87f0-5c57bdb83b3a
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

{"id":"msg_41e879ed-70b2-4c47-84df-00590321da41","conversationId":"cnv_4abdccd9-4d0a-4789-a02d-1a493394099c","sender":"qa-08497df82044","body":"2","createdAt":"2026-12-14T17:40:20.837503387Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_4abdccd9-4d0a-4789-a02d-1a493394099c/messages
correlation: qa-af4bc166-47a6-415b-bb15-9066748cc5a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af4bc166-47a6-415b-bb15-9066748cc5a4
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-af4bc166-47a6-415b-bb15-9066748cc5a4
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

{"id":"msg_dabb1c49-5f71-4f4c-916c-b4dd30140ded","conversationId":"cnv_4abdccd9-4d0a-4789-a02d-1a493394099c","sender":"qa-08497df82044","body":"3","createdAt":"2026-12-14T17:40:20.860059977Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_4abdccd9-4d0a-4789-a02d-1a493394099c/messages
correlation: qa-8d0a7878-067a-49b7-b8fb-44b3e87beb58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d0a7878-067a-49b7-b8fb-44b3e87beb58
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 7 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d0a7878-067a-49b7-b8fb-44b3e87beb58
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

{"id":"msg_123a386d-7038-47b6-9e80-436f2c221b1f","conversationId":"cnv_4abdccd9-4d0a-4789-a02d-1a493394099c","sender":"qa-08497df82044","body":"4","createdAt":"2026-12-14T17:40:20.870891704Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_4abdccd9-4d0a-4789-a02d-1a493394099c/messages
correlation: qa-c797434b-58c9-4d38-9a89-cd4b1b51859d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c797434b-58c9-4d38-9a89-cd4b1b51859d
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-c797434b-58c9-4d38-9a89-cd4b1b51859d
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

{"id":"msg_ae5ea4ea-e45e-4a92-9ba0-2f58bd09c0df","conversationId":"cnv_4abdccd9-4d0a-4789-a02d-1a493394099c","sender":"qa-08497df82044","body":"5","createdAt":"2026-12-14T17:40:20.881410709Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-d31d1464-2a9e-487e-8060-52352a97a862

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d31d1464-2a9e-487e-8060-52352a97a862
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-d31d1464-2a9e-487e-8060-52352a97a862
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

{"balance":0,"currency":"credits","accountId":"acc_97cde1df-15ab-4055-b3e4-4f5d0820dc4b"}
```

## 10. POST /v1/conversations/{id}/messages

```text
#10 POST http://localhost:7070/v1/conversations/cnv_4abdccd9-4d0a-4789-a02d-1a493394099c/messages
correlation: qa-0bea5773-f767-45b2-b85b-5bb85b449e9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0bea5773-f767-45b2-b85b-5bb85b449e9b
Content-Type: application/json

--- request body ---
{"body":"6"}

--- response: 402 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0bea5773-f767-45b2-b85b-5bb85b449e9b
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations/cnv_4abdccd9-4d0a-4789-a02d-1a493394099c/messages","correlationId":"qa-0bea5773-f767-45b2-b85b-5bb85b449e9b"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-0a75f068-02a6-4249-a241-e17da8a47eac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a75f068-02a6-4249-a241-e17da8a47eac
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a75f068-02a6-4249-a241-e17da8a47eac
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

{"items":[{"id":"led_6e2fc11f-5111-4d10-9b6e-e36f0bf2be55","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-14T17:40:20.781224029Z"},{"id":"led_11c3040b-27f9-4f18-bad1-0b61156cab89","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_4abdccd9-4d0a-4789-a02d-1a493394099c","createdAt":"2026-12-14T17:40:20.823746709Z"},{"id":"led_33cef852-f866-46a4-ae57-7a675aea27fd","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_41e879ed-70b2-4c47-84df-00590321da41","createdAt":"2026-12-14T17:40:20.837480833Z"},{"id":"led_2d607269-804f-4b69-855c-528ca1475c8c","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_dabb1c49-5f71-4f4c-916c-b4dd30140ded","createdAt":"2026-12-14T17:40:20.860029902Z"},{"id":"led_1bf124f2-d191-44fa-a622-3aa5ecba0015","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_123a386d-7038-47b6-9e80-436f2c221b1f","createdAt":"2026-12-14T17:40:20.870859966Z"},{"id":"led_c0368f7f-aa05-44e5-8483-633a2f1e3891","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_ae5ea4ea-e45e-4a92-9ba0-2f58bd09c0df","createdAt":"2026-12-14T17:40:20.881388536Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-124f829c-6707-4798-a150-0f9790f020d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-124f829c-6707-4798-a150-0f9790f020d8
Content-Type: application/json

--- request body ---
{"handle":"qa-4579b43995b9","password":"****"}

--- response: 200 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-124f829c-6707-4798-a150-0f9790f020d8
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_51448b39-b0a2-43b7-9c75-184b7314e7ee"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b5503808-5e65-48f4-829c-3c4fa86ea21e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5503808-5e65-48f4-829c-3c4fa86ea21e
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b5503808-5e65-48f4-829c-3c4fa86ea21e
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
correlation: qa-c61824bd-fa65-4f3f-a20e-6c592cfcb4d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c61824bd-fa65-4f3f-a20e-6c592cfcb4d8
Content-Type: application/json

--- request body ---
{"handle":"qa-4579b43995b9","password":"****"}

--- response: 401 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c61824bd-fa65-4f3f-a20e-6c592cfcb4d8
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c61824bd-fa65-4f3f-a20e-6c592cfcb4d8"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-88de317d-7821-4b0d-ad1c-985a95f11f65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88de317d-7821-4b0d-ad1c-985a95f11f65
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-88de317d-7821-4b0d-ad1c-985a95f11f65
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
correlation: qa-e7c4cbb0-6584-45e3-98b8-28caaa361dbb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7c4cbb0-6584-45e3-98b8-28caaa361dbb
Content-Type: application/json

--- request body ---
{"handle":"qa-08497df82044","password":"****"}

--- response: 401 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e7c4cbb0-6584-45e3-98b8-28caaa361dbb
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e7c4cbb0-6584-45e3-98b8-28caaa361dbb"}
```
