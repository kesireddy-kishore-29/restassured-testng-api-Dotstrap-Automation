# Transcript: With no credits left, starting a conversation is a 402 and nothing is charged

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#startingAConversationWithNoCreditsIsA402` |
| Features | FEAT-LEDGER-02, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 16 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 46 | `qa-8b736da6-1d9a-4e95-955c-ad2569b7464f` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-54b37daf-4854-4b80-b782-d7e9f6143997` |
| 3 | `POST /v1/auth/token` | 200 | 42 | `qa-bde18a65-2d0e-48de-92e4-0e11fbd919cd` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-97171ba1-9950-4b4e-87ae-9005a24e8f87` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 16 | `qa-6605b61e-4d71-490f-833b-dec438968a83` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 24 | `qa-4c10e353-8c8d-4331-9e73-ef236f6ede71` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 21 | `qa-826736eb-66e6-4e58-ba51-04a9175da33e` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 22 | `qa-38f357f3-0bba-43c9-909c-f83d926682ab` |
| 9 | `GET /v1/credits/balance` | 200 | 15 | `qa-7b145c03-2bc2-4054-90d7-504bdb85dcc6` |
| 10 | `POST /v1/conversations` | 402 | 16 | `qa-e3358ff3-c5f1-47af-a81a-aea9800fa6f3` |
| 11 | `GET /v1/credits/ledger` | 200 | 32 | `qa-b87d445e-d12e-4442-950a-1c1171543c06` |
| 12 | `POST /v1/auth/token` | 200 | 30 | `qa-10b03256-5f33-4d8f-856d-8c2d0f4dc857` |
| 13 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-951ccc9d-b497-4e1d-bf35-45d2eb68c052` |
| 14 | `POST /v1/auth/token` | 401 | 16 | `qa-8d53b36c-84c5-46ef-9990-2a85972970c1` |
| 15 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-a86e02d1-395d-450d-8df1-924a99e8c3af` |
| 16 | `POST /v1/auth/token` | 401 | 8 | `qa-487dfc3d-7fb5-4a0e-9a3a-183efd1e3ea1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8b736da6-1d9a-4e95-955c-ad2569b7464f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b736da6-1d9a-4e95-955c-ad2569b7464f
Content-Type: application/json

--- request body ---
{"handle":"qa-cf4352c1e4d7","displayName":"QA cf4352c1e4d7","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b736da6-1d9a-4e95-955c-ad2569b7464f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 388
RateLimit-Reset: 7
Location: /v1/accounts/qa-cf4352c1e4d7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6faaabd0-8a98-404e-9dd1-8771feefc579","handle":"qa-cf4352c1e4d7","displayName":"QA cf4352c1e4d7","region":"eu","role":"user","createdAt":"2026-12-07T11:44:52.003093815Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-54b37daf-4854-4b80-b782-d7e9f6143997

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54b37daf-4854-4b80-b782-d7e9f6143997
Content-Type: application/json

--- request body ---
{"handle":"qa-0aa9848e7e8f","displayName":"QA 0aa9848e7e8f","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-54b37daf-4854-4b80-b782-d7e9f6143997
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 383
RateLimit-Reset: 7
Location: /v1/accounts/qa-0aa9848e7e8f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a4b174d5-3090-4f41-a22f-2c1998566981","handle":"qa-0aa9848e7e8f","displayName":"QA 0aa9848e7e8f","region":"eu","role":"user","createdAt":"2026-12-07T11:44:52.045498036Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-bde18a65-2d0e-48de-92e4-0e11fbd919cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bde18a65-2d0e-48de-92e4-0e11fbd919cd
Content-Type: application/json

--- request body ---
{"handle":"qa-cf4352c1e4d7","password":"****"}

--- response: 200 in 42 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-bde18a65-2d0e-48de-92e4-0e11fbd919cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 378
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6faaabd0-8a98-404e-9dd1-8771feefc579"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-97171ba1-9950-4b4e-87ae-9005a24e8f87

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97171ba1-9950-4b4e-87ae-9005a24e8f87
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0aa9848e7e8f","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-97171ba1-9950-4b4e-87ae-9005a24e8f87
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
Location: /v1/conversations/cnv_5c643a10-1c97-4136-b4fa-9973d1fec90b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5c643a10-1c97-4136-b4fa-9973d1fec90b","subject":"Error contract","status":"open","region":"eu","participants":["qa-cf4352c1e4d7","qa-0aa9848e7e8f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:52.158189317Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_5c643a10-1c97-4136-b4fa-9973d1fec90b/messages
correlation: qa-6605b61e-4d71-490f-833b-dec438968a83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6605b61e-4d71-490f-833b-dec438968a83
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 16 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-6605b61e-4d71-490f-833b-dec438968a83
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

{"id":"msg_3cbb5176-c85e-4a9a-acf1-cc05cff4009d","conversationId":"cnv_5c643a10-1c97-4136-b4fa-9973d1fec90b","sender":"qa-cf4352c1e4d7","body":"2","createdAt":"2026-12-07T11:44:52.204267224Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_5c643a10-1c97-4136-b4fa-9973d1fec90b/messages
correlation: qa-4c10e353-8c8d-4331-9e73-ef236f6ede71

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c10e353-8c8d-4331-9e73-ef236f6ede71
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 24 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c10e353-8c8d-4331-9e73-ef236f6ede71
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

{"id":"msg_c986b61f-048a-480d-af4f-c2672c14f25b","conversationId":"cnv_5c643a10-1c97-4136-b4fa-9973d1fec90b","sender":"qa-cf4352c1e4d7","body":"3","createdAt":"2026-12-07T11:44:52.244519846Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_5c643a10-1c97-4136-b4fa-9973d1fec90b/messages
correlation: qa-826736eb-66e6-4e58-ba51-04a9175da33e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-826736eb-66e6-4e58-ba51-04a9175da33e
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-826736eb-66e6-4e58-ba51-04a9175da33e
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

{"id":"msg_21cdd6a6-59e7-49bf-a382-b0457719f769","conversationId":"cnv_5c643a10-1c97-4136-b4fa-9973d1fec90b","sender":"qa-cf4352c1e4d7","body":"4","createdAt":"2026-12-07T11:44:52.283204218Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_5c643a10-1c97-4136-b4fa-9973d1fec90b/messages
correlation: qa-38f357f3-0bba-43c9-909c-f83d926682ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38f357f3-0bba-43c9-909c-f83d926682ab
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 22 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-38f357f3-0bba-43c9-909c-f83d926682ab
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

{"id":"msg_cb71fcdb-9cd8-492e-914f-9f3acf9f6447","conversationId":"cnv_5c643a10-1c97-4136-b4fa-9973d1fec90b","sender":"qa-cf4352c1e4d7","body":"5","createdAt":"2026-12-07T11:44:52.318677547Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-7b145c03-2bc2-4054-90d7-504bdb85dcc6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b145c03-2bc2-4054-90d7-504bdb85dcc6
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b145c03-2bc2-4054-90d7-504bdb85dcc6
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

{"balance":0,"currency":"credits","accountId":"acc_6faaabd0-8a98-404e-9dd1-8771feefc579"}
```

## 10. POST /v1/conversations

```text
#10 POST http://localhost:7070/v1/conversations
correlation: qa-e3358ff3-c5f1-47af-a81a-aea9800fa6f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3358ff3-c5f1-47af-a81a-aea9800fa6f3
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0aa9848e7e8f","subject":"One more","message":"Hi"}

--- response: 402 in 16 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e3358ff3-c5f1-47af-a81a-aea9800fa6f3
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
Content-Length: 270

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations","correlationId":"qa-e3358ff3-c5f1-47af-a81a-aea9800fa6f3"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-b87d445e-d12e-4442-950a-1c1171543c06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b87d445e-d12e-4442-950a-1c1171543c06
Content-Type: application/json

--- response: 200 in 32 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-b87d445e-d12e-4442-950a-1c1171543c06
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

{"items":[{"id":"led_f2d9e38c-0199-4b8d-911d-ec7dcb091f01","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-07T11:44:52.003105272Z"},{"id":"led_2c2da10c-7cfe-40b3-9798-038472cc127a","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_5c643a10-1c97-4136-b4fa-9973d1fec90b","createdAt":"2026-12-07T11:44:52.158177821Z"},{"id":"led_a0e85f38-4240-4b8e-ad5c-f2b563cb4912","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_3cbb5176-c85e-4a9a-acf1-cc05cff4009d","createdAt":"2026-12-07T11:44:52.204238542Z"},{"id":"led_cf2c0391-69bf-4d6e-9b37-e089ad731293","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_c986b61f-048a-480d-af4f-c2672c14f25b","createdAt":"2026-12-07T11:44:52.244509691Z"},{"id":"led_7fad3980-9386-43ff-9102-03f3884c9d9a","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_21cdd6a6-59e7-49bf-a382-b0457719f769","createdAt":"2026-12-07T11:44:52.283194204Z"},{"id":"led_ad8202d4-e12d-4445-af01-79ca986b317f","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_cb71fcdb-9cd8-492e-914f-9f3acf9f6447","createdAt":"2026-12-07T11:44:52.318668033Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-10b03256-5f33-4d8f-856d-8c2d0f4dc857

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10b03256-5f33-4d8f-856d-8c2d0f4dc857
Content-Type: application/json

--- request body ---
{"handle":"qa-0aa9848e7e8f","password":"****"}

--- response: 200 in 30 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-10b03256-5f33-4d8f-856d-8c2d0f4dc857
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 300
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a4b174d5-3090-4f41-a22f-2c1998566981"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-951ccc9d-b497-4e1d-bf35-45d2eb68c052

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-951ccc9d-b497-4e1d-bf35-45d2eb68c052
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-951ccc9d-b497-4e1d-bf35-45d2eb68c052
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
correlation: qa-8d53b36c-84c5-46ef-9990-2a85972970c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d53b36c-84c5-46ef-9990-2a85972970c1
Content-Type: application/json

--- request body ---
{"handle":"qa-0aa9848e7e8f","password":"****"}

--- response: 401 in 16 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8d53b36c-84c5-46ef-9990-2a85972970c1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 295
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8d53b36c-84c5-46ef-9990-2a85972970c1"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a86e02d1-395d-450d-8df1-924a99e8c3af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a86e02d1-395d-450d-8df1-924a99e8c3af
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a86e02d1-395d-450d-8df1-924a99e8c3af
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
correlation: qa-487dfc3d-7fb5-4a0e-9a3a-183efd1e3ea1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-487dfc3d-7fb5-4a0e-9a3a-183efd1e3ea1
Content-Type: application/json

--- request body ---
{"handle":"qa-cf4352c1e4d7","password":"****"}

--- response: 401 in 8 ms ---
Date: Mon, 07 Dec 2026 11:44:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-487dfc3d-7fb5-4a0e-9a3a-183efd1e3ea1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 292
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-487dfc3d-7fb5-4a0e-9a3a-183efd1e3ea1"}
```
