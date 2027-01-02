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
| 1 | `POST /v1/accounts` | 201 | 356 | `qa-a52441fc-119e-4045-b137-a7290b777c79` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-17d07577-5ed3-477d-8a0c-c616c2e5c0f2` |
| 3 | `POST /v1/auth/token` | 200 | 36 | `qa-26aff0df-faaf-4036-8561-695455bff584` |
| 4 | `POST /v1/conversations` | 201 | 63 | `qa-f08891db-8b13-4db4-8511-9292a53a1339` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 28 | `qa-b79e68aa-fd1d-4d8d-b023-a6d207d58759` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 10 | `qa-ca95f89f-9e01-4fa5-95b3-e124fecb1961` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 12 | `qa-2e6a9207-cad6-4f2d-aa3e-fb8f93f9ffea` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 8 | `qa-592a8dd7-c1a3-41a1-b9b2-44a6130b818c` |
| 9 | `GET /v1/credits/balance` | 200 | 9 | `qa-291de83b-8f67-4f8a-91d3-7928c5efbbcf` |
| 10 | `POST /v1/conversations/{id}/messages` | 402 | 19 | `qa-d4d83257-54c9-4a2d-9300-8f88b7527de2` |
| 11 | `GET /v1/credits/ledger` | 200 | 29 | `qa-49ac5c9a-23a2-408c-8649-d17084911190` |
| 12 | `POST /v1/auth/token` | 200 | 22 | `qa-0abe369f-e484-4549-be57-278940210b32` |
| 13 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-f0232397-a3d0-4d8a-a385-47a8a909f6d3` |
| 14 | `POST /v1/auth/token` | 401 | 12 | `qa-bcc0493f-362a-4616-b84f-99ce555e4ec4` |
| 15 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-ab29f004-571e-44c3-9362-0dc8932f9fa2` |
| 16 | `POST /v1/auth/token` | 401 | 22 | `qa-2048be6e-a91e-42ad-9348-6629d6e57955` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a52441fc-119e-4045-b137-a7290b777c79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a52441fc-119e-4045-b137-a7290b777c79
Content-Type: application/json

--- request body ---
{"handle":"qa-217f8faa7bfa","displayName":"QA 217f8faa7bfa","password":"****","region":"eu"}

--- response: 201 in 356 ms ---
Date: Thu, 24 Dec 2026 08:59:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-a52441fc-119e-4045-b137-a7290b777c79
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
Location: /v1/accounts/qa-217f8faa7bfa
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4f7d2a1c-9909-4d0f-bbf5-af7672a80b38","handle":"qa-217f8faa7bfa","displayName":"QA 217f8faa7bfa","region":"eu","role":"user","createdAt":"2026-12-24T08:59:12.132790268Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-17d07577-5ed3-477d-8a0c-c616c2e5c0f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17d07577-5ed3-477d-8a0c-c616c2e5c0f2
Content-Type: application/json

--- request body ---
{"handle":"qa-12cdb1dc310b","displayName":"QA 12cdb1dc310b","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Thu, 24 Dec 2026 08:59:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-17d07577-5ed3-477d-8a0c-c616c2e5c0f2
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
Location: /v1/accounts/qa-12cdb1dc310b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d3ec9b71-b0c3-4f6d-a516-b757ad093a62","handle":"qa-12cdb1dc310b","displayName":"QA 12cdb1dc310b","region":"eu","role":"user","createdAt":"2026-12-24T08:59:12.418004445Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-26aff0df-faaf-4036-8561-695455bff584

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26aff0df-faaf-4036-8561-695455bff584
Content-Type: application/json

--- request body ---
{"handle":"qa-217f8faa7bfa","password":"****"}

--- response: 200 in 36 ms ---
Date: Thu, 24 Dec 2026 08:59:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-26aff0df-faaf-4036-8561-695455bff584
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4f7d2a1c-9909-4d0f-bbf5-af7672a80b38"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f08891db-8b13-4db4-8511-9292a53a1339

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f08891db-8b13-4db4-8511-9292a53a1339
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-12cdb1dc310b","subject":"Many messages","message":"1"}

--- response: 201 in 63 ms ---
Date: Thu, 24 Dec 2026 08:59:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-f08891db-8b13-4db4-8511-9292a53a1339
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
Location: /v1/conversations/cnv_9851e00d-a429-4116-b5c0-ec8f34dee309
X-Data-Region: eu
Content-Length: 236

{"id":"cnv_9851e00d-a429-4116-b5c0-ec8f34dee309","subject":"Many messages","status":"open","region":"eu","participants":["qa-217f8faa7bfa","qa-12cdb1dc310b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:12.575503697Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_9851e00d-a429-4116-b5c0-ec8f34dee309/messages
correlation: qa-b79e68aa-fd1d-4d8d-b023-a6d207d58759

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b79e68aa-fd1d-4d8d-b023-a6d207d58759
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 28 ms ---
Date: Thu, 24 Dec 2026 08:59:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-b79e68aa-fd1d-4d8d-b023-a6d207d58759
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

{"id":"msg_3d0f08f1-4119-441c-be1f-1641054f8542","conversationId":"cnv_9851e00d-a429-4116-b5c0-ec8f34dee309","sender":"qa-217f8faa7bfa","body":"2","createdAt":"2026-12-24T08:59:12.668996889Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_9851e00d-a429-4116-b5c0-ec8f34dee309/messages
correlation: qa-ca95f89f-9e01-4fa5-95b3-e124fecb1961

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca95f89f-9e01-4fa5-95b3-e124fecb1961
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca95f89f-9e01-4fa5-95b3-e124fecb1961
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

{"id":"msg_de437bac-e313-47f7-a8a6-d6ce8b21f342","conversationId":"cnv_9851e00d-a429-4116-b5c0-ec8f34dee309","sender":"qa-217f8faa7bfa","body":"3","createdAt":"2026-12-24T08:59:12.701677344Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_9851e00d-a429-4116-b5c0-ec8f34dee309/messages
correlation: qa-2e6a9207-cad6-4f2d-aa3e-fb8f93f9ffea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e6a9207-cad6-4f2d-aa3e-fb8f93f9ffea
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e6a9207-cad6-4f2d-aa3e-fb8f93f9ffea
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

{"id":"msg_2270ff3e-c230-4c85-afa6-8d64ef7e004a","conversationId":"cnv_9851e00d-a429-4116-b5c0-ec8f34dee309","sender":"qa-217f8faa7bfa","body":"4","createdAt":"2026-12-24T08:59:12.729839650Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_9851e00d-a429-4116-b5c0-ec8f34dee309/messages
correlation: qa-592a8dd7-c1a3-41a1-b9b2-44a6130b818c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-592a8dd7-c1a3-41a1-b9b2-44a6130b818c
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-592a8dd7-c1a3-41a1-b9b2-44a6130b818c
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

{"id":"msg_136aa86b-439b-45c6-b0a3-d1eab7410915","conversationId":"cnv_9851e00d-a429-4116-b5c0-ec8f34dee309","sender":"qa-217f8faa7bfa","body":"5","createdAt":"2026-12-24T08:59:12.748985257Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-291de83b-8f67-4f8a-91d3-7928c5efbbcf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-291de83b-8f67-4f8a-91d3-7928c5efbbcf
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-291de83b-8f67-4f8a-91d3-7928c5efbbcf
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

{"balance":0,"currency":"credits","accountId":"acc_4f7d2a1c-9909-4d0f-bbf5-af7672a80b38"}
```

## 10. POST /v1/conversations/{id}/messages

```text
#10 POST http://localhost:7070/v1/conversations/cnv_9851e00d-a429-4116-b5c0-ec8f34dee309/messages
correlation: qa-d4d83257-54c9-4a2d-9300-8f88b7527de2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4d83257-54c9-4a2d-9300-8f88b7527de2
Content-Type: application/json

--- request body ---
{"body":"6"}

--- response: 402 in 19 ms ---
Date: Thu, 24 Dec 2026 08:59:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d4d83257-54c9-4a2d-9300-8f88b7527de2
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations/cnv_9851e00d-a429-4116-b5c0-ec8f34dee309/messages","correlationId":"qa-d4d83257-54c9-4a2d-9300-8f88b7527de2"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-49ac5c9a-23a2-408c-8649-d17084911190

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49ac5c9a-23a2-408c-8649-d17084911190
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-49ac5c9a-23a2-408c-8649-d17084911190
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

{"items":[{"id":"led_af357a19-b66a-49c9-8e7f-e991e83bdf43","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-24T08:59:12.132797078Z"},{"id":"led_d27f3568-952d-4425-b572-6315f0fa2252","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_9851e00d-a429-4116-b5c0-ec8f34dee309","createdAt":"2026-12-24T08:59:12.575020867Z"},{"id":"led_443d66a2-fc43-4a11-a96e-e9337f00f63d","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_3d0f08f1-4119-441c-be1f-1641054f8542","createdAt":"2026-12-24T08:59:12.668939814Z"},{"id":"led_125f98ac-91a0-4078-9eb0-55d3407d3b82","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_de437bac-e313-47f7-a8a6-d6ce8b21f342","createdAt":"2026-12-24T08:59:12.701666438Z"},{"id":"led_b38224c6-1680-4b87-9241-9bf96c0c3342","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_2270ff3e-c230-4c85-afa6-8d64ef7e004a","createdAt":"2026-12-24T08:59:12.729794643Z"},{"id":"led_db73b7ee-74c9-44f4-b253-3d660193e83c","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_136aa86b-439b-45c6-b0a3-d1eab7410915","createdAt":"2026-12-24T08:59:12.748959980Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-0abe369f-e484-4549-be57-278940210b32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0abe369f-e484-4549-be57-278940210b32
Content-Type: application/json

--- request body ---
{"handle":"qa-12cdb1dc310b","password":"****"}

--- response: 200 in 22 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-0abe369f-e484-4549-be57-278940210b32
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d3ec9b71-b0c3-4f6d-a516-b757ad093a62"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f0232397-a3d0-4d8a-a385-47a8a909f6d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0232397-a3d0-4d8a-a385-47a8a909f6d3
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f0232397-a3d0-4d8a-a385-47a8a909f6d3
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
correlation: qa-bcc0493f-362a-4616-b84f-99ce555e4ec4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcc0493f-362a-4616-b84f-99ce555e4ec4
Content-Type: application/json

--- request body ---
{"handle":"qa-12cdb1dc310b","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bcc0493f-362a-4616-b84f-99ce555e4ec4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bcc0493f-362a-4616-b84f-99ce555e4ec4"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ab29f004-571e-44c3-9362-0dc8932f9fa2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab29f004-571e-44c3-9362-0dc8932f9fa2
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ab29f004-571e-44c3-9362-0dc8932f9fa2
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
correlation: qa-2048be6e-a91e-42ad-9348-6629d6e57955

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2048be6e-a91e-42ad-9348-6629d6e57955
Content-Type: application/json

--- request body ---
{"handle":"qa-217f8faa7bfa","password":"****"}

--- response: 401 in 22 ms ---
Date: Thu, 24 Dec 2026 08:59:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2048be6e-a91e-42ad-9348-6629d6e57955
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2048be6e-a91e-42ad-9348-6629d6e57955"}
```
