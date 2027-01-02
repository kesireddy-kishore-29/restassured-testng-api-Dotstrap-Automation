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
| 1 | `POST /v1/accounts` | 201 | 350 | `qa-f5b2e9db-ec2a-43b8-82a8-49d7a11888f4` |
| 2 | `POST /v1/accounts` | 201 | 31 | `qa-7d7021ec-d1b9-40ac-88e3-37c7cc4b7eaf` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-8700a151-0a90-490f-bd47-bb0525bca75f` |
| 4 | `POST /v1/conversations` | 201 | 64 | `qa-15510d38-4e3d-4c9d-83d6-b23421fa52e6` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 31 | `qa-2e2b5746-6083-4920-a145-261d71cd60ad` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 10 | `qa-797600bd-876c-4ee3-bc49-4fb575ca74ba` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 13 | `qa-4afc31c7-6785-4a52-825e-09290f6524a5` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 14 | `qa-c9dc8555-c31b-4cd0-bad4-69110f8c66b0` |
| 9 | `GET /v1/credits/balance` | 200 | 26 | `qa-1d8c617c-eed5-4686-a450-52dffe25613b` |
| 10 | `POST /v1/conversations/{id}/messages` | 402 | 10 | `qa-7a14baa7-9b80-4c90-9a98-71a9b8ec3f7f` |
| 11 | `GET /v1/credits/ledger` | 200 | 29 | `qa-b1d6af95-9400-4a4f-a9f0-be934bc595d3` |
| 12 | `POST /v1/auth/token` | 200 | 20 | `qa-20701e85-ad93-406f-828b-3b282ee0efd6` |
| 13 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-4027eaca-a8d8-49e2-a730-9a8f05697ac3` |
| 14 | `POST /v1/auth/token` | 401 | 15 | `qa-caf8d6d6-19cd-4089-ac3d-6a4b621cfcd4` |
| 15 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-b0846823-9a07-49db-be05-c898294bdf14` |
| 16 | `POST /v1/auth/token` | 401 | 13 | `qa-a4ebe5f3-ec83-4a6e-af7a-083370b92dba` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f5b2e9db-ec2a-43b8-82a8-49d7a11888f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f5b2e9db-ec2a-43b8-82a8-49d7a11888f4
Content-Type: application/json

--- request body ---
{"handle":"qa-b720e7972b29","displayName":"QA b720e7972b29","password":"****","region":"eu"}

--- response: 201 in 350 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-f5b2e9db-ec2a-43b8-82a8-49d7a11888f4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Location: /v1/accounts/qa-b720e7972b29
X-Served-Region: eu
Content-Length: 181

{"id":"acc_57ace8c4-144a-47cb-b701-5f7c8eaf31f6","handle":"qa-b720e7972b29","displayName":"QA b720e7972b29","region":"eu","role":"user","createdAt":"2026-12-28T09:57:27.135162332Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7d7021ec-d1b9-40ac-88e3-37c7cc4b7eaf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d7021ec-d1b9-40ac-88e3-37c7cc4b7eaf
Content-Type: application/json

--- request body ---
{"handle":"qa-ac8278ed22b5","displayName":"QA ac8278ed22b5","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d7021ec-d1b9-40ac-88e3-37c7cc4b7eaf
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
Location: /v1/accounts/qa-ac8278ed22b5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4e65a8bf-879d-467f-960e-cd266262a538","handle":"qa-ac8278ed22b5","displayName":"QA ac8278ed22b5","region":"eu","role":"user","createdAt":"2026-12-28T09:57:27.514510548Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8700a151-0a90-490f-bd47-bb0525bca75f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8700a151-0a90-490f-bd47-bb0525bca75f
Content-Type: application/json

--- request body ---
{"handle":"qa-b720e7972b29","password":"****"}

--- response: 200 in 22 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-8700a151-0a90-490f-bd47-bb0525bca75f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_57ace8c4-144a-47cb-b701-5f7c8eaf31f6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-15510d38-4e3d-4c9d-83d6-b23421fa52e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15510d38-4e3d-4c9d-83d6-b23421fa52e6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ac8278ed22b5","subject":"Many messages","message":"1"}

--- response: 201 in 64 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-15510d38-4e3d-4c9d-83d6-b23421fa52e6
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
Location: /v1/conversations/cnv_0ba9ae9a-5d4f-4e6a-8b9a-33532bd2f54d
X-Data-Region: eu
Content-Length: 236

{"id":"cnv_0ba9ae9a-5d4f-4e6a-8b9a-33532bd2f54d","subject":"Many messages","status":"open","region":"eu","participants":["qa-b720e7972b29","qa-ac8278ed22b5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:27.665735267Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_0ba9ae9a-5d4f-4e6a-8b9a-33532bd2f54d/messages
correlation: qa-2e2b5746-6083-4920-a145-261d71cd60ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e2b5746-6083-4920-a145-261d71cd60ad
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 31 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e2b5746-6083-4920-a145-261d71cd60ad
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

{"id":"msg_a115ec4e-1287-4bed-8a90-8748b4ea828f","conversationId":"cnv_0ba9ae9a-5d4f-4e6a-8b9a-33532bd2f54d","sender":"qa-b720e7972b29","body":"2","createdAt":"2026-12-28T09:57:27.759518473Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_0ba9ae9a-5d4f-4e6a-8b9a-33532bd2f54d/messages
correlation: qa-797600bd-876c-4ee3-bc49-4fb575ca74ba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-797600bd-876c-4ee3-bc49-4fb575ca74ba
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-797600bd-876c-4ee3-bc49-4fb575ca74ba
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

{"id":"msg_a6df989a-7faf-4f19-884d-f3eb287cb520","conversationId":"cnv_0ba9ae9a-5d4f-4e6a-8b9a-33532bd2f54d","sender":"qa-b720e7972b29","body":"3","createdAt":"2026-12-28T09:57:27.794183173Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_0ba9ae9a-5d4f-4e6a-8b9a-33532bd2f54d/messages
correlation: qa-4afc31c7-6785-4a52-825e-09290f6524a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4afc31c7-6785-4a52-825e-09290f6524a5
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-4afc31c7-6785-4a52-825e-09290f6524a5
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

{"id":"msg_39741a18-ce6e-4b7b-88ca-95f3bb23d93f","conversationId":"cnv_0ba9ae9a-5d4f-4e6a-8b9a-33532bd2f54d","sender":"qa-b720e7972b29","body":"4","createdAt":"2026-12-28T09:57:27.820684062Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_0ba9ae9a-5d4f-4e6a-8b9a-33532bd2f54d/messages
correlation: qa-c9dc8555-c31b-4cd0-bad4-69110f8c66b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9dc8555-c31b-4cd0-bad4-69110f8c66b0
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9dc8555-c31b-4cd0-bad4-69110f8c66b0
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

{"id":"msg_2499c7da-c85c-4260-a44e-dda0449896ef","conversationId":"cnv_0ba9ae9a-5d4f-4e6a-8b9a-33532bd2f54d","sender":"qa-b720e7972b29","body":"5","createdAt":"2026-12-28T09:57:27.846306878Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-1d8c617c-eed5-4686-a450-52dffe25613b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d8c617c-eed5-4686-a450-52dffe25613b
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Mon, 28 Dec 2026 09:57:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d8c617c-eed5-4686-a450-52dffe25613b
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

{"balance":0,"currency":"credits","accountId":"acc_57ace8c4-144a-47cb-b701-5f7c8eaf31f6"}
```

## 10. POST /v1/conversations/{id}/messages

```text
#10 POST http://localhost:7070/v1/conversations/cnv_0ba9ae9a-5d4f-4e6a-8b9a-33532bd2f54d/messages
correlation: qa-7a14baa7-9b80-4c90-9a98-71a9b8ec3f7f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a14baa7-9b80-4c90-9a98-71a9b8ec3f7f
Content-Type: application/json

--- request body ---
{"body":"6"}

--- response: 402 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7a14baa7-9b80-4c90-9a98-71a9b8ec3f7f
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations/cnv_0ba9ae9a-5d4f-4e6a-8b9a-33532bd2f54d/messages","correlationId":"qa-7a14baa7-9b80-4c90-9a98-71a9b8ec3f7f"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-b1d6af95-9400-4a4f-a9f0-be934bc595d3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1d6af95-9400-4a4f-a9f0-be934bc595d3
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-b1d6af95-9400-4a4f-a9f0-be934bc595d3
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

{"items":[{"id":"led_4fdf7306-ab91-4df7-9f77-d2c00cbaa219","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-28T09:57:27.135170915Z"},{"id":"led_63e1654a-2681-4777-8598-225fbc528cd3","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_0ba9ae9a-5d4f-4e6a-8b9a-33532bd2f54d","createdAt":"2026-12-28T09:57:27.665324903Z"},{"id":"led_e475deee-2a90-4ad1-95eb-0c000ae4a15f","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_a115ec4e-1287-4bed-8a90-8748b4ea828f","createdAt":"2026-12-28T09:57:27.759495570Z"},{"id":"led_ff3115b9-bc43-414d-a44b-6e576290ebfc","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_a6df989a-7faf-4f19-884d-f3eb287cb520","createdAt":"2026-12-28T09:57:27.794172415Z"},{"id":"led_12925e85-42c2-4d82-ad44-a10eac08c04d","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_39741a18-ce6e-4b7b-88ca-95f3bb23d93f","createdAt":"2026-12-28T09:57:27.820664130Z"},{"id":"led_e2672ce8-04fc-4dc0-afd5-fd55cece11f3","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_2499c7da-c85c-4260-a44e-dda0449896ef","createdAt":"2026-12-28T09:57:27.846288522Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-20701e85-ad93-406f-828b-3b282ee0efd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20701e85-ad93-406f-828b-3b282ee0efd6
Content-Type: application/json

--- request body ---
{"handle":"qa-ac8278ed22b5","password":"****"}

--- response: 200 in 20 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-20701e85-ad93-406f-828b-3b282ee0efd6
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4e65a8bf-879d-467f-960e-cd266262a538"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4027eaca-a8d8-49e2-a730-9a8f05697ac3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4027eaca-a8d8-49e2-a730-9a8f05697ac3
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4027eaca-a8d8-49e2-a730-9a8f05697ac3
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
correlation: qa-caf8d6d6-19cd-4089-ac3d-6a4b621cfcd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-caf8d6d6-19cd-4089-ac3d-6a4b621cfcd4
Content-Type: application/json

--- request body ---
{"handle":"qa-ac8278ed22b5","password":"****"}

--- response: 401 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-caf8d6d6-19cd-4089-ac3d-6a4b621cfcd4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-caf8d6d6-19cd-4089-ac3d-6a4b621cfcd4"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b0846823-9a07-49db-be05-c898294bdf14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0846823-9a07-49db-be05-c898294bdf14
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b0846823-9a07-49db-be05-c898294bdf14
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
correlation: qa-a4ebe5f3-ec83-4a6e-af7a-083370b92dba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4ebe5f3-ec83-4a6e-af7a-083370b92dba
Content-Type: application/json

--- request body ---
{"handle":"qa-b720e7972b29","password":"****"}

--- response: 401 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a4ebe5f3-ec83-4a6e-af7a-083370b92dba
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a4ebe5f3-ec83-4a6e-af7a-083370b92dba"}
```
