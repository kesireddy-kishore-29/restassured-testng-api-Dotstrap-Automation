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
| 1 | `POST /v1/accounts` | 201 | 37 | `qa-c10274f9-4e1b-4a1f-9fad-86aeb7b4e056` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-4c75c748-1d20-4828-a21d-7a7350281a2c` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-fdb9e89b-4ce3-42f7-8afb-f3cefe4de67b` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-e8800ace-dfb3-4422-8dc7-e206775c2b6a` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 19 | `qa-539f9bba-de21-473c-9b75-23ba5beaca52` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 11 | `qa-4260db84-b6b7-4b28-87c4-34871351ba21` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 10 | `qa-bbf2c1cc-7bc7-42b0-a8f1-30cb2bdf7589` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 43 | `qa-883c6cb7-b9d7-493f-8488-0e2699ad1402` |
| 9 | `GET /v1/credits/balance` | 200 | 10 | `qa-9ffb1a6e-e519-466a-ad2f-080f3b835224` |
| 10 | `POST /v1/conversations/{id}/messages` | 402 | 8 | `qa-973fe0da-6c6c-4c32-8b7a-aec449c27aae` |
| 11 | `GET /v1/credits/ledger` | 200 | 11 | `qa-482b0a78-8ac0-4228-98e3-a34d5d0459e0` |
| 12 | `POST /v1/auth/token` | 200 | 9 | `qa-fbcd791d-ffb8-4342-9afb-a00a6c8a6413` |
| 13 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-03c69499-1b2f-440d-b929-ccb4f00f5213` |
| 14 | `POST /v1/auth/token` | 401 | 5 | `qa-19ed7be3-6f51-4aa2-8797-08fbe6a10796` |
| 15 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-e18c9a95-3acf-46d9-80f9-33282fd1df9c` |
| 16 | `POST /v1/auth/token` | 401 | 8 | `qa-808becd5-6744-4ee7-80e3-36d21a814e12` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c10274f9-4e1b-4a1f-9fad-86aeb7b4e056

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c10274f9-4e1b-4a1f-9fad-86aeb7b4e056
Content-Type: application/json

--- request body ---
{"handle":"qa-ac783687ceb5","displayName":"QA ac783687ceb5","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-c10274f9-4e1b-4a1f-9fad-86aeb7b4e056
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
Location: /v1/accounts/qa-ac783687ceb5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_830edb64-537a-465e-ab3f-7cf8fa933644","handle":"qa-ac783687ceb5","displayName":"QA ac783687ceb5","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.932976030Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4c75c748-1d20-4828-a21d-7a7350281a2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c75c748-1d20-4828-a21d-7a7350281a2c
Content-Type: application/json

--- request body ---
{"handle":"qa-88cf96fe727b","displayName":"QA 88cf96fe727b","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c75c748-1d20-4828-a21d-7a7350281a2c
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
Location: /v1/accounts/qa-88cf96fe727b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_76b11cee-2a1f-430c-a54c-3648984ee7bb","handle":"qa-88cf96fe727b","displayName":"QA 88cf96fe727b","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.986378616Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-fdb9e89b-4ce3-42f7-8afb-f3cefe4de67b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdb9e89b-4ce3-42f7-8afb-f3cefe4de67b
Content-Type: application/json

--- request body ---
{"handle":"qa-ac783687ceb5","password":"****"}

--- response: 200 in 21 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-fdb9e89b-4ce3-42f7-8afb-f3cefe4de67b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_830edb64-537a-465e-ab3f-7cf8fa933644"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e8800ace-dfb3-4422-8dc7-e206775c2b6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8800ace-dfb3-4422-8dc7-e206775c2b6a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-88cf96fe727b","subject":"Many messages","message":"1"}

--- response: 201 in 24 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-e8800ace-dfb3-4422-8dc7-e206775c2b6a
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
Location: /v1/conversations/cnv_c8c45a06-0558-4a6f-b6be-5d2aa4683bb1
X-Data-Region: eu
Content-Length: 236

{"id":"cnv_c8c45a06-0558-4a6f-b6be-5d2aa4683bb1","subject":"Many messages","status":"open","region":"eu","participants":["qa-ac783687ceb5","qa-88cf96fe727b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:18.075217918Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_c8c45a06-0558-4a6f-b6be-5d2aa4683bb1/messages
correlation: qa-539f9bba-de21-473c-9b75-23ba5beaca52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-539f9bba-de21-473c-9b75-23ba5beaca52
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-539f9bba-de21-473c-9b75-23ba5beaca52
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

{"id":"msg_bc859283-20ea-482d-a22a-a3641969cbaf","conversationId":"cnv_c8c45a06-0558-4a6f-b6be-5d2aa4683bb1","sender":"qa-ac783687ceb5","body":"2","createdAt":"2026-12-08T13:25:18.114876745Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_c8c45a06-0558-4a6f-b6be-5d2aa4683bb1/messages
correlation: qa-4260db84-b6b7-4b28-87c4-34871351ba21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4260db84-b6b7-4b28-87c4-34871351ba21
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-4260db84-b6b7-4b28-87c4-34871351ba21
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

{"id":"msg_7098aa28-53d3-4f6e-9331-04cc1076a8e6","conversationId":"cnv_c8c45a06-0558-4a6f-b6be-5d2aa4683bb1","sender":"qa-ac783687ceb5","body":"3","createdAt":"2026-12-08T13:25:18.140602243Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_c8c45a06-0558-4a6f-b6be-5d2aa4683bb1/messages
correlation: qa-bbf2c1cc-7bc7-42b0-a8f1-30cb2bdf7589

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbf2c1cc-7bc7-42b0-a8f1-30cb2bdf7589
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-bbf2c1cc-7bc7-42b0-a8f1-30cb2bdf7589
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

{"id":"msg_6d1142f7-5a7d-4f81-91c4-6ad718d0edb5","conversationId":"cnv_c8c45a06-0558-4a6f-b6be-5d2aa4683bb1","sender":"qa-ac783687ceb5","body":"4","createdAt":"2026-12-08T13:25:18.160942819Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_c8c45a06-0558-4a6f-b6be-5d2aa4683bb1/messages
correlation: qa-883c6cb7-b9d7-493f-8488-0e2699ad1402

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-883c6cb7-b9d7-493f-8488-0e2699ad1402
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 43 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-883c6cb7-b9d7-493f-8488-0e2699ad1402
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

{"id":"msg_d3506396-6896-4b96-8dd3-dfdf35f0b550","conversationId":"cnv_c8c45a06-0558-4a6f-b6be-5d2aa4683bb1","sender":"qa-ac783687ceb5","body":"5","createdAt":"2026-12-08T13:25:18.225914449Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-9ffb1a6e-e519-466a-ad2f-080f3b835224

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ffb1a6e-e519-466a-ad2f-080f3b835224
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-9ffb1a6e-e519-466a-ad2f-080f3b835224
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

{"balance":0,"currency":"credits","accountId":"acc_830edb64-537a-465e-ab3f-7cf8fa933644"}
```

## 10. POST /v1/conversations/{id}/messages

```text
#10 POST http://localhost:7070/v1/conversations/cnv_c8c45a06-0558-4a6f-b6be-5d2aa4683bb1/messages
correlation: qa-973fe0da-6c6c-4c32-8b7a-aec449c27aae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-973fe0da-6c6c-4c32-8b7a-aec449c27aae
Content-Type: application/json

--- request body ---
{"body":"6"}

--- response: 402 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-973fe0da-6c6c-4c32-8b7a-aec449c27aae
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations/cnv_c8c45a06-0558-4a6f-b6be-5d2aa4683bb1/messages","correlationId":"qa-973fe0da-6c6c-4c32-8b7a-aec449c27aae"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-482b0a78-8ac0-4228-98e3-a34d5d0459e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-482b0a78-8ac0-4228-98e3-a34d5d0459e0
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-482b0a78-8ac0-4228-98e3-a34d5d0459e0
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

{"items":[{"id":"led_ff2b2b2e-4e63-4045-9ecb-7fccf28342ed","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-08T13:25:17.932990272Z"},{"id":"led_8b94a1a7-3bb4-49e0-8147-257506373ce8","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_c8c45a06-0558-4a6f-b6be-5d2aa4683bb1","createdAt":"2026-12-08T13:25:18.075189293Z"},{"id":"led_9813dc23-bc25-4e54-8bac-76d2597e57b9","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_bc859283-20ea-482d-a22a-a3641969cbaf","createdAt":"2026-12-08T13:25:18.114846331Z"},{"id":"led_8e9126d3-fbf7-4113-b4e5-01947dee61f3","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_7098aa28-53d3-4f6e-9331-04cc1076a8e6","createdAt":"2026-12-08T13:25:18.140574575Z"},{"id":"led_b41553de-5e7b-4eaf-8f9d-302c7c14633c","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_6d1142f7-5a7d-4f81-91c4-6ad718d0edb5","createdAt":"2026-12-08T13:25:18.160908534Z"},{"id":"led_916a8fd0-5b19-4a92-9e59-d3fbc78bf71d","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_d3506396-6896-4b96-8dd3-dfdf35f0b550","createdAt":"2026-12-08T13:25:18.225878523Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-fbcd791d-ffb8-4342-9afb-a00a6c8a6413

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbcd791d-ffb8-4342-9afb-a00a6c8a6413
Content-Type: application/json

--- request body ---
{"handle":"qa-88cf96fe727b","password":"****"}

--- response: 200 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-fbcd791d-ffb8-4342-9afb-a00a6c8a6413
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_76b11cee-2a1f-430c-a54c-3648984ee7bb"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-03c69499-1b2f-440d-b929-ccb4f00f5213

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03c69499-1b2f-440d-b929-ccb4f00f5213
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-03c69499-1b2f-440d-b929-ccb4f00f5213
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
correlation: qa-19ed7be3-6f51-4aa2-8797-08fbe6a10796

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19ed7be3-6f51-4aa2-8797-08fbe6a10796
Content-Type: application/json

--- request body ---
{"handle":"qa-88cf96fe727b","password":"****"}

--- response: 401 in 5 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-19ed7be3-6f51-4aa2-8797-08fbe6a10796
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-19ed7be3-6f51-4aa2-8797-08fbe6a10796"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e18c9a95-3acf-46d9-80f9-33282fd1df9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e18c9a95-3acf-46d9-80f9-33282fd1df9c
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e18c9a95-3acf-46d9-80f9-33282fd1df9c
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
correlation: qa-808becd5-6744-4ee7-80e3-36d21a814e12

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-808becd5-6744-4ee7-80e3-36d21a814e12
Content-Type: application/json

--- request body ---
{"handle":"qa-ac783687ceb5","password":"****"}

--- response: 401 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-808becd5-6744-4ee7-80e3-36d21a814e12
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-808becd5-6744-4ee7-80e3-36d21a814e12"}
```
