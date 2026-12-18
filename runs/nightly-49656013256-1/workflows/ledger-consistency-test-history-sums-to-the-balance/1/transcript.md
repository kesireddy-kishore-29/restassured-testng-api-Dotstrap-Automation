# Transcript: Grants, purchases and spends sum to the balance

| | |
|---|---|
| Test | `com.qaautomation.tests.workflows.LedgerConsistencyTest#historySumsToTheBalance` |
| Features | FEAT-LEDGER-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 13 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-d2971742-2d8d-404a-b752-515c57f9e9d1` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-74ba5f95-c37d-4497-8505-2e873d662d29` |
| 3 | `POST /v1/auth/token` | 200 | 12 | `qa-543de153-cb27-47e1-a378-893db78a4e6b` |
| 4 | `POST /v1/credits/purchases` | 201 | 25 | `qa-26aec233-b2d9-406b-9d93-df41e161eb0e` |
| 5 | `POST /v1/credits/purchases` | 201 | 11 | `qa-c8442464-9624-4f47-9a38-1b390e81c99e` |
| 6 | `POST /v1/conversations` | 201 | 9 | `qa-b6f2cbf9-5ef7-47a7-9c3a-5950ff942bfe` |
| 7 | `GET /v1/credits/ledger` | 200 | 5 | `qa-14ecb6fa-af74-4917-8069-e428fb33404a` |
| 8 | `GET /v1/credits/balance` | 200 | 12 | `qa-b1aa5e6c-d30a-4048-a42c-3e1d3cdf40f7` |
| 9 | `POST /v1/auth/token` | 200 | 8 | `qa-126f6c66-484c-4e55-bb5e-5aad31c97463` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-0a216bb2-611c-4648-84ab-90e8792f479c` |
| 11 | `POST /v1/auth/token` | 401 | 4 | `qa-671f738e-e9f1-4242-9486-5042e4abe6d9` |
| 12 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-1ccb7401-38d8-4e09-bf7d-e15e18862253` |
| 13 | `POST /v1/auth/token` | 401 | 6 | `qa-f9195bcc-f373-4157-9564-3a4733187966` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d2971742-2d8d-404a-b752-515c57f9e9d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d2971742-2d8d-404a-b752-515c57f9e9d1
Content-Type: application/json

--- request body ---
{"handle":"qa-a4a672851676","displayName":"QA a4a672851676","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-d2971742-2d8d-404a-b752-515c57f9e9d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 10
Location: /v1/accounts/qa-a4a672851676
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a8f55ff5-862c-4fd2-abc5-6b20ecd50481","handle":"qa-a4a672851676","displayName":"QA a4a672851676","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.312186856Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-74ba5f95-c37d-4497-8505-2e873d662d29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74ba5f95-c37d-4497-8505-2e873d662d29
Content-Type: application/json

--- request body ---
{"handle":"qa-35fd13a56ac9","displayName":"QA 35fd13a56ac9","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-74ba5f95-c37d-4497-8505-2e873d662d29
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 10
Location: /v1/accounts/qa-35fd13a56ac9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f846ef8b-0851-4912-882a-69c942c28980","handle":"qa-35fd13a56ac9","displayName":"QA 35fd13a56ac9","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.350928842Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-543de153-cb27-47e1-a378-893db78a4e6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-543de153-cb27-47e1-a378-893db78a4e6b
Content-Type: application/json

--- request body ---
{"handle":"qa-a4a672851676","password":"****"}

--- response: 200 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-543de153-cb27-47e1-a378-893db78a4e6b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a8f55ff5-862c-4fd2-abc5-6b20ecd50481"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-26aec233-b2d9-406b-9d93-df41e161eb0e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c03cca98def04072827773c1d83567cf
X-Correlation-Id: qa-26aec233-b2d9-406b-9d93-df41e161eb0e
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 25 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-26aec233-b2d9-406b-9d93-df41e161eb0e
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
Location: /v1/credits/purchases/pur_50c4bb7d-ba5c-4c1c-b9ba-e8f98e9aa602
Content-Length: 144

{"id":"pur_50c4bb7d-ba5c-4c1c-b9ba-e8f98e9aa602","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-15T21:50:31.404516376Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c8442464-9624-4f47-9a38-1b390e81c99e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-aa430e7206f34b4d8e36737345ee8350
X-Correlation-Id: qa-c8442464-9624-4f47-9a38-1b390e81c99e
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-c8442464-9624-4f47-9a38-1b390e81c99e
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
Location: /v1/credits/purchases/pur_b1590cc9-34d4-4463-8040-8039571165d3
Content-Length: 144

{"id":"pur_b1590cc9-34d4-4463-8040-8039571165d3","packId":"pack-50","credits":50,"balanceAfter":65,"createdAt":"2026-12-15T21:50:31.443066653Z"}
```

## 6. POST /v1/conversations

```text
#6 POST http://localhost:7070/v1/conversations
correlation: qa-b6f2cbf9-5ef7-47a7-9c3a-5950ff942bfe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6f2cbf9-5ef7-47a7-9c3a-5950ff942bfe
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-35fd13a56ac9","subject":"Paid message","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6f2cbf9-5ef7-47a7-9c3a-5950ff942bfe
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
Location: /v1/conversations/cnv_2813e34b-244b-4487-8ca4-41a028b8458b
X-Data-Region: eu
Content-Length: 235

{"id":"cnv_2813e34b-244b-4487-8ca4-41a028b8458b","subject":"Paid message","status":"open","region":"eu","participants":["qa-a4a672851676","qa-35fd13a56ac9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:31.459093349Z"}
```

## 7. GET /v1/credits/ledger

```text
#7 GET http://localhost:7070/v1/credits/ledger
correlation: qa-14ecb6fa-af74-4917-8069-e428fb33404a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14ecb6fa-af74-4917-8069-e428fb33404a
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-14ecb6fa-af74-4917-8069-e428fb33404a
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
Content-Length: 791

{"items":[{"id":"led_a6bcdf6b-2be6-4ca8-9c5b-7e53e5270c1b","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-15T21:50:31.312198201Z"},{"id":"led_3c4818b1-e7c1-492a-becd-9f46d99d99be","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_50c4bb7d-ba5c-4c1c-b9ba-e8f98e9aa602","createdAt":"2026-12-15T21:50:31.404516376Z"},{"id":"led_0fe4caaf-052d-4769-85a0-8f91c973e4a3","type":"purchase","amount":50,"balanceAfter":65,"reference":"pur_b1590cc9-34d4-4463-8040-8039571165d3","createdAt":"2026-12-15T21:50:31.443066653Z"},{"id":"led_459628ed-c661-4ef9-a366-186beb3f16ad","type":"spend","amount":-1,"balanceAfter":64,"reference":"cnv_2813e34b-244b-4487-8ca4-41a028b8458b","createdAt":"2026-12-15T21:50:31.459071103Z"}],"total":4,"balance":64}
```

## 8. GET /v1/credits/balance

```text
#8 GET http://localhost:7070/v1/credits/balance
correlation: qa-b1aa5e6c-d30a-4048-a42c-3e1d3cdf40f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1aa5e6c-d30a-4048-a42c-3e1d3cdf40f7
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-b1aa5e6c-d30a-4048-a42c-3e1d3cdf40f7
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
Content-Length: 90

{"balance":64,"currency":"credits","accountId":"acc_a8f55ff5-862c-4fd2-abc5-6b20ecd50481"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-126f6c66-484c-4e55-bb5e-5aad31c97463

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-126f6c66-484c-4e55-bb5e-5aad31c97463
Content-Type: application/json

--- request body ---
{"handle":"qa-35fd13a56ac9","password":"****"}

--- response: 200 in 8 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-126f6c66-484c-4e55-bb5e-5aad31c97463
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f846ef8b-0851-4912-882a-69c942c28980"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0a216bb2-611c-4648-84ab-90e8792f479c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a216bb2-611c-4648-84ab-90e8792f479c
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0a216bb2-611c-4648-84ab-90e8792f479c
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-671f738e-e9f1-4242-9486-5042e4abe6d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-671f738e-e9f1-4242-9486-5042e4abe6d9
Content-Type: application/json

--- request body ---
{"handle":"qa-35fd13a56ac9","password":"****"}

--- response: 401 in 4 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-671f738e-e9f1-4242-9486-5042e4abe6d9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-671f738e-e9f1-4242-9486-5042e4abe6d9"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1ccb7401-38d8-4e09-bf7d-e15e18862253

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ccb7401-38d8-4e09-bf7d-e15e18862253
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1ccb7401-38d8-4e09-bf7d-e15e18862253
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
```

## 13. POST /v1/auth/token

```text
#13 POST http://localhost:7070/v1/auth/token
correlation: qa-f9195bcc-f373-4157-9564-3a4733187966

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9195bcc-f373-4157-9564-3a4733187966
Content-Type: application/json

--- request body ---
{"handle":"qa-a4a672851676","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f9195bcc-f373-4157-9564-3a4733187966
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f9195bcc-f373-4157-9564-3a4733187966"}
```
