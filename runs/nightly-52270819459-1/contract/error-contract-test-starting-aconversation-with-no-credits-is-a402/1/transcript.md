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
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-edcaf9cc-00cc-4128-9901-3af3d5d20fa6` |
| 2 | `POST /v1/accounts` | 201 | 60 | `qa-51a3e64c-9e91-4838-89d3-213f6c2e94f8` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-2be78e65-8cbf-46b6-b63f-09baecf1779a` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-84af64df-01e2-4f2e-8ab0-4bb206e19e54` |
| 5 | `POST /v1/conversations/{id}/messages` | 201 | 30 | `qa-581c48fb-81c0-4eda-95e2-5835c8af0e1c` |
| 6 | `POST /v1/conversations/{id}/messages` | 201 | 20 | `qa-93ed6cbc-2436-4133-b241-238284940e67` |
| 7 | `POST /v1/conversations/{id}/messages` | 201 | 30 | `qa-bed33676-a534-4b47-81da-1e7764709a9f` |
| 8 | `POST /v1/conversations/{id}/messages` | 201 | 29 | `qa-c38051ee-f151-43a4-884c-c93fdd22bd47` |
| 9 | `GET /v1/credits/balance` | 200 | 22 | `qa-99868bc8-a5e5-4621-8561-81119db8feeb` |
| 10 | `POST /v1/conversations` | 402 | 17 | `qa-c8eb26c3-549c-4d19-befd-ac9bc728fb82` |
| 11 | `GET /v1/credits/ledger` | 200 | 34 | `qa-152c4038-90c0-4b76-b361-1c3b7418c1f4` |
| 12 | `POST /v1/auth/token` | 200 | 16 | `qa-f2f4e2e0-85f6-42db-b509-43bd9fd8a1ad` |
| 13 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-c10e69df-1803-4e47-80db-e06c3cb0966a` |
| 14 | `POST /v1/auth/token` | 401 | 13 | `qa-f0745b75-1a0b-4972-b9f1-1d01d4041939` |
| 15 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-3174e383-1322-4e80-9e75-04102128fdff` |
| 16 | `POST /v1/auth/token` | 401 | 15 | `qa-69143b3b-392c-4cc7-987f-a425b2111d30` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-edcaf9cc-00cc-4128-9901-3af3d5d20fa6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-edcaf9cc-00cc-4128-9901-3af3d5d20fa6
Content-Type: application/json

--- request body ---
{"handle":"qa-f8b931535541","displayName":"QA f8b931535541","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-edcaf9cc-00cc-4128-9901-3af3d5d20fa6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 409
RateLimit-Reset: 8
Location: /v1/accounts/qa-f8b931535541
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4c4b571d-97f5-47c4-851d-0b551f9bb174","handle":"qa-f8b931535541","displayName":"QA f8b931535541","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.498100402Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-51a3e64c-9e91-4838-89d3-213f6c2e94f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51a3e64c-9e91-4838-89d3-213f6c2e94f8
Content-Type: application/json

--- request body ---
{"handle":"qa-5eb1376981f6","displayName":"QA 5eb1376981f6","password":"****","region":"eu"}

--- response: 201 in 60 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-51a3e64c-9e91-4838-89d3-213f6c2e94f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 404
RateLimit-Reset: 8
Location: /v1/accounts/qa-5eb1376981f6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e190451d-9c69-4e3c-b09e-d21b82d2071d","handle":"qa-5eb1376981f6","displayName":"QA 5eb1376981f6","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.564187325Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2be78e65-8cbf-46b6-b63f-09baecf1779a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2be78e65-8cbf-46b6-b63f-09baecf1779a
Content-Type: application/json

--- request body ---
{"handle":"qa-f8b931535541","password":"****"}

--- response: 200 in 28 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-2be78e65-8cbf-46b6-b63f-09baecf1779a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 400
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4c4b571d-97f5-47c4-851d-0b551f9bb174"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-84af64df-01e2-4f2e-8ab0-4bb206e19e54

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84af64df-01e2-4f2e-8ab0-4bb206e19e54
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5eb1376981f6","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-84af64df-01e2-4f2e-8ab0-4bb206e19e54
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
Location: /v1/conversations/cnv_bd8708d8-f883-4e19-a4ef-9e0d335fed3b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_bd8708d8-f883-4e19-a4ef-9e0d335fed3b","subject":"Error contract","status":"open","region":"eu","participants":["qa-f8b931535541","qa-5eb1376981f6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:25.634905849Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_bd8708d8-f883-4e19-a4ef-9e0d335fed3b/messages
correlation: qa-581c48fb-81c0-4eda-95e2-5835c8af0e1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-581c48fb-81c0-4eda-95e2-5835c8af0e1c
Content-Type: application/json

--- request body ---
{"body":"2"}

--- response: 201 in 30 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-581c48fb-81c0-4eda-95e2-5835c8af0e1c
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

{"id":"msg_36aa7c19-a5d9-4417-bb8f-63b604d15330","conversationId":"cnv_bd8708d8-f883-4e19-a4ef-9e0d335fed3b","sender":"qa-f8b931535541","body":"2","createdAt":"2026-12-28T09:57:25.660626802Z"}
```

## 6. POST /v1/conversations/{id}/messages

```text
#6 POST http://localhost:7070/v1/conversations/cnv_bd8708d8-f883-4e19-a4ef-9e0d335fed3b/messages
correlation: qa-93ed6cbc-2436-4133-b241-238284940e67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93ed6cbc-2436-4133-b241-238284940e67
Content-Type: application/json

--- request body ---
{"body":"3"}

--- response: 201 in 20 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-93ed6cbc-2436-4133-b241-238284940e67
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

{"id":"msg_2ddfc6f7-b121-488a-a68c-a62611780b18","conversationId":"cnv_bd8708d8-f883-4e19-a4ef-9e0d335fed3b","sender":"qa-f8b931535541","body":"3","createdAt":"2026-12-28T09:57:25.724239015Z"}
```

## 7. POST /v1/conversations/{id}/messages

```text
#7 POST http://localhost:7070/v1/conversations/cnv_bd8708d8-f883-4e19-a4ef-9e0d335fed3b/messages
correlation: qa-bed33676-a534-4b47-81da-1e7764709a9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bed33676-a534-4b47-81da-1e7764709a9f
Content-Type: application/json

--- request body ---
{"body":"4"}

--- response: 201 in 30 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-bed33676-a534-4b47-81da-1e7764709a9f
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

{"id":"msg_c127e634-9fb6-4b14-b73c-77d9a0d2b850","conversationId":"cnv_bd8708d8-f883-4e19-a4ef-9e0d335fed3b","sender":"qa-f8b931535541","body":"4","createdAt":"2026-12-28T09:57:25.771653137Z"}
```

## 8. POST /v1/conversations/{id}/messages

```text
#8 POST http://localhost:7070/v1/conversations/cnv_bd8708d8-f883-4e19-a4ef-9e0d335fed3b/messages
correlation: qa-c38051ee-f151-43a4-884c-c93fdd22bd47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c38051ee-f151-43a4-884c-c93fdd22bd47
Content-Type: application/json

--- request body ---
{"body":"5"}

--- response: 201 in 29 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-c38051ee-f151-43a4-884c-c93fdd22bd47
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

{"id":"msg_59d60559-645d-4be2-bb2b-ad7168c45079","conversationId":"cnv_bd8708d8-f883-4e19-a4ef-9e0d335fed3b","sender":"qa-f8b931535541","body":"5","createdAt":"2026-12-28T09:57:25.820970729Z"}
```

## 9. GET /v1/credits/balance

```text
#9 GET http://localhost:7070/v1/credits/balance
correlation: qa-99868bc8-a5e5-4621-8561-81119db8feeb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99868bc8-a5e5-4621-8561-81119db8feeb
Content-Type: application/json

--- response: 200 in 22 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-99868bc8-a5e5-4621-8561-81119db8feeb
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

{"balance":0,"currency":"credits","accountId":"acc_4c4b571d-97f5-47c4-851d-0b551f9bb174"}
```

## 10. POST /v1/conversations

```text
#10 POST http://localhost:7070/v1/conversations
correlation: qa-c8eb26c3-549c-4d19-befd-ac9bc728fb82

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8eb26c3-549c-4d19-befd-ac9bc728fb82
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5eb1376981f6","subject":"One more","message":"Hi"}

--- response: 402 in 17 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c8eb26c3-549c-4d19-befd-ac9bc728fb82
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

{"type":"https://reference-service.example/problems/insufficient-credits","title":"Insufficient credits","status":402,"detail":"Sending a message costs 1 credit; the balance is 0.","instance":"/v1/conversations","correlationId":"qa-c8eb26c3-549c-4d19-befd-ac9bc728fb82"}
```

## 11. GET /v1/credits/ledger

```text
#11 GET http://localhost:7070/v1/credits/ledger
correlation: qa-152c4038-90c0-4b76-b361-1c3b7418c1f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-152c4038-90c0-4b76-b361-1c3b7418c1f4
Content-Type: application/json

--- response: 200 in 34 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-152c4038-90c0-4b76-b361-1c3b7418c1f4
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

{"items":[{"id":"led_5c735de2-1152-4514-918f-3b52cb782b42","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-28T09:57:25.498111238Z"},{"id":"led_70aaaa53-e2e1-43a1-aa4f-e3e536197044","type":"spend","amount":-1,"balanceAfter":4,"reference":"cnv_bd8708d8-f883-4e19-a4ef-9e0d335fed3b","createdAt":"2026-12-28T09:57:25.634894722Z"},{"id":"led_213f2d9c-159f-4fd6-8258-7e44e980c985","type":"spend","amount":-1,"balanceAfter":3,"reference":"msg_36aa7c19-a5d9-4417-bb8f-63b604d15330","createdAt":"2026-12-28T09:57:25.660616155Z"},{"id":"led_0d32aec2-cf19-452d-9486-13cbd77480bf","type":"spend","amount":-1,"balanceAfter":2,"reference":"msg_2ddfc6f7-b121-488a-a68c-a62611780b18","createdAt":"2026-12-28T09:57:25.724226376Z"},{"id":"led_a199108a-0f76-4bd9-b400-e7c15697921c","type":"spend","amount":-1,"balanceAfter":1,"reference":"msg_c127e634-9fb6-4b14-b73c-77d9a0d2b850","createdAt":"2026-12-28T09:57:25.771646467Z"},{"id":"led_5b1ded4b-1d89-4dc2-a42f-caab0b85987d","type":"spend","amount":-1,"balanceAfter":0,"reference":"msg_59d60559-645d-4be2-bb2b-ad7168c45079","createdAt":"2026-12-28T09:57:25.820962867Z"}],"total":6,"balance":0}
```

## 12. POST /v1/auth/token

```text
#12 POST http://localhost:7070/v1/auth/token
correlation: qa-f2f4e2e0-85f6-42db-b509-43bd9fd8a1ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2f4e2e0-85f6-42db-b509-43bd9fd8a1ad
Content-Type: application/json

--- request body ---
{"handle":"qa-5eb1376981f6","password":"****"}

--- response: 200 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2f4e2e0-85f6-42db-b509-43bd9fd8a1ad
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 326
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e190451d-9c69-4e3c-b09e-d21b82d2071d"}
```

## 13. DELETE /v1/accounts/me

```text
#13 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c10e69df-1803-4e47-80db-e06c3cb0966a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c10e69df-1803-4e47-80db-e06c3cb0966a
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c10e69df-1803-4e47-80db-e06c3cb0966a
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
correlation: qa-f0745b75-1a0b-4972-b9f1-1d01d4041939

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0745b75-1a0b-4972-b9f1-1d01d4041939
Content-Type: application/json

--- request body ---
{"handle":"qa-5eb1376981f6","password":"****"}

--- response: 401 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f0745b75-1a0b-4972-b9f1-1d01d4041939
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 322
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f0745b75-1a0b-4972-b9f1-1d01d4041939"}
```

## 15. DELETE /v1/accounts/me

```text
#15 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3174e383-1322-4e80-9e75-04102128fdff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3174e383-1322-4e80-9e75-04102128fdff
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3174e383-1322-4e80-9e75-04102128fdff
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
correlation: qa-69143b3b-392c-4cc7-987f-a425b2111d30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69143b3b-392c-4cc7-987f-a425b2111d30
Content-Type: application/json

--- request body ---
{"handle":"qa-f8b931535541","password":"****"}

--- response: 401 in 15 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-69143b3b-392c-4cc7-987f-a425b2111d30
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 318
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-69143b3b-392c-4cc7-987f-a425b2111d30"}
```
