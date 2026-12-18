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
| 1 | `POST /v1/accounts` | 201 | 374 | `qa-0060d0a0-a7ad-4ecd-ab7f-04ecbc8e38a1` |
| 2 | `POST /v1/accounts` | 201 | 79 | `qa-d2079ed4-daed-4712-b413-96ed77ab5f1a` |
| 3 | `POST /v1/auth/token` | 200 | 34 | `qa-7274d1aa-8a79-417b-9b6b-b8a5b852cdfa` |
| 4 | `POST /v1/conversations` | 201 | 37 | `qa-6ca1a59b-be02-4c06-8a2f-19f45ebf0c84` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 26 | `qa-9488dcaa-99ad-41b9-b632-fcd7f5ff44ae` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 12 | `qa-61fed0b2-132b-41d6-88f7-f4de126e5570` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 21 | `qa-076a9099-547b-48c1-ba97-b37401eee5af` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 18 | `qa-9c671667-9441-4eb8-a6d7-d3c4c39e0860` |
| 9 | `GET /v1/credits/balance` | 200 | 18 | `qa-747b4dfe-789f-4fca-ac1c-5588a37096fd` |
| 10 | `POST /v1/conversations/{id}/messages` | 402 | 8 | `qa-b8b5eafa-bcb7-4588-b6ce-aa8ef57e4d70` |
| 11 | `GET /v1/credits/ledger` | 200 | 24 | `qa-8dae20be-705a-42f7-943a-58cdaed22a22` |
| 12 | `POST /v1/auth/token` | 200 | 11 | `qa-db13a114-c63a-403f-8815-d1a81a842d14` |
| 13 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-4881f1e4-ca7b-4846-8c7c-1052202e78fe` |
| 14 | `POST /v1/auth/token` | 401 | 8 | `qa-04289cfb-f9e1-45bd-a688-1c14b60bfabd` |
| 15 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-176aa432-30bf-424a-9bd0-262e4bd4ddc1` |
| 16 | `POST /v1/auth/token` | 401 | 23 | `qa-47f8cf1d-0513-4a06-9f4f-4ff2514bbbb0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0060d0a0-a7ad-4ecd-ab7f-04ecbc8e38a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0060d0a0-a7ad-4ecd-ab7f-04ecbc8e38a1
Content-Type: application/json

--- request body ---
{"handle":"qa-7b41466a800a","displayName":"QA 7b41466a800a","password":"****","region":"eu"}

--- response: 201 in 374 ms ---
Date: Thu, 17 Dec 2026 08:35:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-0060d0a0-a7ad-4ecd-ab7f-04ecbc8e38a1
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
Location: /v1/accounts/qa-7b41466a800a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2080e27d-5864-4857-b1f5-f1818d6ea6a4","handle":"qa-7b41466a800a","displayName":"QA 7b41466a800a","region":"eu","role":"user","createdAt":"2026-12-17T08:35:43.781541013Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d2079ed4-daed-4712-b413-96ed77ab5f1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2079ed4-daed-4712-b413-96ed77ab5f1a
Content-Type: application/json

--- request body ---
{"handle":"qa-7d577d6cc9be","displayName":"QA 7d577d6cc9be","password":"****","region":"eu"}

--- response: 201 in 79 ms ---
Date: Thu, 17 Dec 2026 08:35:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-d2079ed4-daed-4712-b413-96ed77ab5f1a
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
Location: /v1/accounts/qa-7d577d6cc9be
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e328fde3-bc77-4be1-81d9-8b0e08b5cd48","handle":"qa-7d577d6cc9be","displayName":"QA 7d577d6cc9be","region":"eu","role":"user","createdAt":"2026-12-17T08:35:44.152129379Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7274d1aa-8a79-417b-9b6b-b8a5b852cdfa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7274d1aa-8a79-417b-9b6b-b8a5b852cdfa
Content-Type: application/json

--- request body ---
{"handle":"qa-7b41466a800a","password":"****"}

--- response: 200 in 34 ms ---
Date: Thu, 17 Dec 2026 08:35:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-7274d1aa-8a79-417b-9b6b-b8a5b852cdfa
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2080e27d-5864-4857-b1f5-f1818d6ea6a4"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6ca1a59b-be02-4c06-8a2f-19f45ebf0c84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ca1a59b-be02-4c06-8a2f-19f45ebf0c84
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7d577d6cc9be","subject":"Many messages","message":"1"}

--- response: 201 in 37 ms ---
Date: Thu, 17 Dec 2026 08:35:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ca1a59b-be02-4c06-8a2f-19f45ebf0c84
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
Location: /v1/conversations/cnv_585404ce-a733-47a5-b450-c40429ed961f
X-Data-Region: eu
Content-Length: 236

{"id":"cnv_585404ce-a733-47a5-b450-c40429ed961f","subject":"Many messages","status":"open","region":"eu","participants":["qa-7b41466a800a","qa-7d577d6cc9be"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:44.270720703Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_585404ce-a733-47a5-b450-c40429ed961f/messages
correlation: qa-9488dcaa-99ad-41b9-b632-fcd7f5ff44ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9488dcaa-99ad-41b9-b632-fcd7f5ff44ae
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 26 ms ---
Date: Thu, 17 Dec 2026 08:35:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-9488dcaa-99ad-41b9-b632-fcd7f5ff44ae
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

{"id":"msg_f3d3c442-8105-4a15-a6cc-5adacc70476a","conversationId":"cnv_585404ce-a733-47a5-b450-c40429ed961f","sender":"qa-7b41466a800a","body":"2","createdAt":"2026-12-17T08:35:44.341145087Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_585404ce-a733-47a5-b450-c40429ed961f/messages
correlation: qa-61fed0b2-132b-41d6-88f7-f4de126e5570

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61fed0b2-132b-41d6-88f7-f4de126e5570
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 12 ms ---
Date: Thu, 17 Dec 2026 08:35:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-61fed0b2-132b-41d6-88f7-f4de126e5570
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

{"id":"msg_c5551f4a-5555-42a8-8886-4a69b604b62b","conversationId":"cnv_585404ce-a733-47a5-b450-c40429ed961f","sender":"qa-7b41466a800a","body":"3","createdAt":"2026-12-17T08:35:44.389762492Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_585404ce-a733-47a5-b450-c40429ed961f/messages
correlation: qa-076a9099-547b-48c1-ba97-b37401eee5af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-076a9099-547b-48c1-ba97-b37401eee5af
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 21 ms ---
Date: Thu, 17 Dec 2026 08:35:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-076a9099-547b-48c1-ba97-b37401eee5af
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

{"id":"msg_e2fb5228-585a-403a-b381-dc99d261fb11","conversationId":"cnv_585404ce-a733-47a5-b450-c40429ed961f","sender":"qa-7b41466a800a","body":"4","createdAt":"2026-12-17T08:35:44.419403836Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_585404ce-a733-47a5-b450-c40429ed961f/messages
correlation: qa-9c671667-9441-4eb8-a6d7-d3c4c39e0860

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c671667-9441-4eb8-a6d7-d3c4c39e0860
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 18 ms ---
Date: Thu, 17 Dec 2026 08:35:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c671667-9441-4eb8-a6d7-d3c4c39e0860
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

{"id":"msg_2025e130-200b-420e-bb2c-4d00295cf7ce","conversationId":"cnv_585404ce-a733-47a5-b450-c40429ed961f","sender":"qa-7b41466a800a","body":"5","createdAt":"2026-12-17T08:35:44.458553296Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-747b4dfe-789f-4fca-ac1c-5588a37096fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-747b4dfe-789f-4fca-ac1c-5588a37096fd
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Thu, 17 Dec 2026 08:35:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-747b4dfe-789f-4fca-ac1c-5588a37096fd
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

{"balance":0,"currency":"credits","accountId":"acc_2080e27d-5864-4857-b1f5-f1818d6ea6a4"}
```

## 10. POST /v1/conversations/{id}/messages

```text
#10 POST http://localhost:7070/v1/conversations/cnv_585404ce-a733-47a5-b450-c40429ed961f/messages
correlation: qa-b8b5eafa-bcb7-4588-b6ce-aa8ef57e4d70

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8b5eafa-bcb7-4588-b6ce-aa8ef57e4d70
Content-Type: application/json

--- request body ---
{"body":"6"}

--- response: 402 in 8 ms ---
Date: Thu, 17 Dec 2026 08:35:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b8b5eafa-bcb7-4588-b6ce-aa8ef57e4d70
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations/cnv_585404ce-a733-47a5-b450-c40429ed961f/messages","correlationId":"qa-b8b5eafa-bcb7-4588-b6ce-aa8ef57e4d70"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-8dae20be-705a-42f7-943a-58cdaed22a22

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8dae20be-705a-42f7-943a-58cdaed22a22
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-8dae20be-705a-42f7-943a-58cdaed22a22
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

{"items":[{"id":"led_22c5594d-2e19-4a94-bbb0-67c1c40024a1","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-17T08:35:43.781552841Z"},{"id":"led_ef82081b-f945-425a-b8ad-e268a913fb91","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_585404ce-a733-47a5-b450-c40429ed961f","createdAt":"2026-12-17T08:35:44.270244581Z"},{"id":"led_b70158d7-aca5-46c5-a78f-1da4fd773a01","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_f3d3c442-8105-4a15-a6cc-5adacc70476a","createdAt":"2026-12-17T08:35:44.341113310Z"},{"id":"led_1788df55-14b5-478c-a83f-6e89d3687d49","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_c5551f4a-5555-42a8-8886-4a69b604b62b","createdAt":"2026-12-17T08:35:44.389751346Z"},{"id":"led_a90f6a78-e70c-4273-86e3-3d962d767746","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_e2fb5228-585a-403a-b381-dc99d261fb11","createdAt":"2026-12-17T08:35:44.419374884Z"},{"id":"led_d864c76c-7258-44e3-bcc2-8d89256091b8","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_2025e130-200b-420e-bb2c-4d00295cf7ce","createdAt":"2026-12-17T08:35:44.458521088Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-db13a114-c63a-403f-8815-d1a81a842d14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db13a114-c63a-403f-8815-d1a81a842d14
Content-Type: application/json

--- request body ---
{"handle":"qa-7d577d6cc9be","password":"****"}

--- response: 200 in 11 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-db13a114-c63a-403f-8815-d1a81a842d14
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e328fde3-bc77-4be1-81d9-8b0e08b5cd48"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4881f1e4-ca7b-4846-8c7c-1052202e78fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4881f1e4-ca7b-4846-8c7c-1052202e78fe
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4881f1e4-ca7b-4846-8c7c-1052202e78fe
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
correlation: qa-04289cfb-f9e1-45bd-a688-1c14b60bfabd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04289cfb-f9e1-45bd-a688-1c14b60bfabd
Content-Type: application/json

--- request body ---
{"handle":"qa-7d577d6cc9be","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-04289cfb-f9e1-45bd-a688-1c14b60bfabd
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-04289cfb-f9e1-45bd-a688-1c14b60bfabd"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-176aa432-30bf-424a-9bd0-262e4bd4ddc1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-176aa432-30bf-424a-9bd0-262e4bd4ddc1
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: text/plain
X-Correlation-Id: qa-176aa432-30bf-424a-9bd0-262e4bd4ddc1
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
correlation: qa-47f8cf1d-0513-4a06-9f4f-4ff2514bbbb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47f8cf1d-0513-4a06-9f4f-4ff2514bbbb0
Content-Type: application/json

--- request body ---
{"handle":"qa-7b41466a800a","password":"****"}

--- response: 401 in 23 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-47f8cf1d-0513-4a06-9f4f-4ff2514bbbb0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-47f8cf1d-0513-4a06-9f4f-4ff2514bbbb0"}
```
