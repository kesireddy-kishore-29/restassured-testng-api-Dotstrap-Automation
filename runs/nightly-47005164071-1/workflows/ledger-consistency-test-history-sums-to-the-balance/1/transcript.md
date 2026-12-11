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
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-63bb29f7-00b2-4c12-8401-ff2aff4c1c3b` |
| 2 | `POST /v1/accounts` | 201 | 44 | `qa-a073deb9-ee20-4dcd-8643-fef07aa52e5a` |
| 3 | `POST /v1/auth/token` | 200 | 14 | `qa-dfa1a68a-655e-4e97-8d24-c2829bdc48be` |
| 4 | `POST /v1/credits/purchases` | 201 | 31 | `qa-f3c917fd-c21a-4aa9-911a-7ff3e26b4030` |
| 5 | `POST /v1/credits/purchases` | 201 | 12 | `qa-272bfb63-67c9-43f2-89d5-5cf7429bfd0a` |
| 6 | `POST /v1/conversations` | 201 | 17 | `qa-50a3e7ee-2f1c-43b1-bd70-e9907c081e9f` |
| 7 | `GET /v1/credits/ledger` | 200 | 14 | `qa-6a2d0ed9-e415-4055-abdd-62469c9b0ff2` |
| 8 | `GET /v1/credits/balance` | 200 | 12 | `qa-b00b824f-629f-4e72-a139-6cb7b32c4847` |
| 9 | `POST /v1/auth/token` | 200 | 10 | `qa-c652ad49-db11-4d4c-a470-55492f488d5c` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-1e491eed-b87f-457a-9c18-48d249db9897` |
| 11 | `POST /v1/auth/token` | 401 | 4 | `qa-05377de7-ef94-4348-9a7c-6ea6df8281f3` |
| 12 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-5f062b89-b2a7-4774-b909-0bc4a23971c5` |
| 13 | `POST /v1/auth/token` | 401 | 9 | `qa-cc5311c5-f827-4e1d-983c-6b445de12fc7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-63bb29f7-00b2-4c12-8401-ff2aff4c1c3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63bb29f7-00b2-4c12-8401-ff2aff4c1c3b
Content-Type: application/json

--- request body ---
{"handle":"qa-dff18f5b7636","displayName":"QA dff18f5b7636","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-63bb29f7-00b2-4c12-8401-ff2aff4c1c3b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 10
Location: /v1/accounts/qa-dff18f5b7636
X-Served-Region: eu
Content-Length: 181

{"id":"acc_12ce9801-3668-4cf5-adf9-82301581758c","handle":"qa-dff18f5b7636","displayName":"QA dff18f5b7636","region":"eu","role":"user","createdAt":"2026-12-03T00:40:39.922676321Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a073deb9-ee20-4dcd-8643-fef07aa52e5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a073deb9-ee20-4dcd-8643-fef07aa52e5a
Content-Type: application/json

--- request body ---
{"handle":"qa-bf2e4361e1be","displayName":"QA bf2e4361e1be","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-a073deb9-ee20-4dcd-8643-fef07aa52e5a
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
Location: /v1/accounts/qa-bf2e4361e1be
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f0d53f03-6831-4a7c-a504-853e9e8cfdf3","handle":"qa-bf2e4361e1be","displayName":"QA bf2e4361e1be","region":"eu","role":"user","createdAt":"2026-12-03T00:40:39.996223227Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-dfa1a68a-655e-4e97-8d24-c2829bdc48be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dfa1a68a-655e-4e97-8d24-c2829bdc48be
Content-Type: application/json

--- request body ---
{"handle":"qa-dff18f5b7636","password":"****"}

--- response: 200 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-dfa1a68a-655e-4e97-8d24-c2829bdc48be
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_12ce9801-3668-4cf5-adf9-82301581758c"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-f3c917fd-c21a-4aa9-911a-7ff3e26b4030

--- request headers ---
Accept: application/json
Idempotency-Key: qa-114fe87fe2d1420f953e4e47795c5778
X-Correlation-Id: qa-f3c917fd-c21a-4aa9-911a-7ff3e26b4030
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 31 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-f3c917fd-c21a-4aa9-911a-7ff3e26b4030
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
Location: /v1/credits/purchases/pur_14f905e0-b5dd-41e5-a822-146c2e81f771
Content-Length: 144

{"id":"pur_14f905e0-b5dd-41e5-a822-146c2e81f771","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-03T00:40:40.095076998Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-272bfb63-67c9-43f2-89d5-5cf7429bfd0a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-049e55f072eb4b91a3b0062c6fe30b94
X-Correlation-Id: qa-272bfb63-67c9-43f2-89d5-5cf7429bfd0a
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-272bfb63-67c9-43f2-89d5-5cf7429bfd0a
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
Location: /v1/credits/purchases/pur_572270c6-ed75-426e-8aaf-84a744aa5e29
Content-Length: 144

{"id":"pur_572270c6-ed75-426e-8aaf-84a744aa5e29","packId":"pack-50","credits":50,"balanceAfter":65,"createdAt":"2026-12-03T00:40:40.143553326Z"}
```

## 6. POST /v1/conversations

```text
#6 POST http://localhost:7070/v1/conversations
correlation: qa-50a3e7ee-2f1c-43b1-bd70-e9907c081e9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50a3e7ee-2f1c-43b1-bd70-e9907c081e9f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bf2e4361e1be","subject":"Paid message","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-50a3e7ee-2f1c-43b1-bd70-e9907c081e9f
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
Location: /v1/conversations/cnv_0050b70d-b208-42d2-b1f2-15159ae1fe8b
X-Data-Region: eu
Content-Length: 235

{"id":"cnv_0050b70d-b208-42d2-b1f2-15159ae1fe8b","subject":"Paid message","status":"open","region":"eu","participants":["qa-dff18f5b7636","qa-bf2e4361e1be"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:40.176597387Z"}
```

## 7. GET /v1/credits/ledger

```text
#7 GET http://localhost:7070/v1/credits/ledger
correlation: qa-6a2d0ed9-e415-4055-abdd-62469c9b0ff2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a2d0ed9-e415-4055-abdd-62469c9b0ff2
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a2d0ed9-e415-4055-abdd-62469c9b0ff2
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

{"items":[{"id":"led_827fbbc3-2bc4-47ec-b877-7826e7164a49","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-03T00:40:39.922692235Z"},{"id":"led_79a37c96-54c1-4e01-9a4f-296aad84398c","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_14f905e0-b5dd-41e5-a822-146c2e81f771","createdAt":"2026-12-03T00:40:40.095076998Z"},{"id":"led_0ee9d334-8b90-4e4e-b4e2-087799121f18","type":"purchase","amount":50,"balanceAfter":65,"reference":"pur_572270c6-ed75-426e-8aaf-84a744aa5e29","createdAt":"2026-12-03T00:40:40.143553326Z"},{"id":"led_6aabf3bb-99a9-45f5-b5c3-697dbf043370","type":"spend","amount":-1,"balanceAfter":64,"reference":"cnv_0050b70d-b208-42d2-b1f2-15159ae1fe8b","createdAt":"2026-12-03T00:40:40.176556166Z"}],"total":4,"balance":64}
```

## 8. GET /v1/credits/balance

```text
#8 GET http://localhost:7070/v1/credits/balance
correlation: qa-b00b824f-629f-4e72-a139-6cb7b32c4847

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b00b824f-629f-4e72-a139-6cb7b32c4847
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-b00b824f-629f-4e72-a139-6cb7b32c4847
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

{"balance":64,"currency":"credits","accountId":"acc_12ce9801-3668-4cf5-adf9-82301581758c"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-c652ad49-db11-4d4c-a470-55492f488d5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c652ad49-db11-4d4c-a470-55492f488d5c
Content-Type: application/json

--- request body ---
{"handle":"qa-bf2e4361e1be","password":"****"}

--- response: 200 in 10 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-c652ad49-db11-4d4c-a470-55492f488d5c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f0d53f03-6831-4a7c-a504-853e9e8cfdf3"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1e491eed-b87f-457a-9c18-48d249db9897

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e491eed-b87f-457a-9c18-48d249db9897
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1e491eed-b87f-457a-9c18-48d249db9897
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
correlation: qa-05377de7-ef94-4348-9a7c-6ea6df8281f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05377de7-ef94-4348-9a7c-6ea6df8281f3
Content-Type: application/json

--- request body ---
{"handle":"qa-bf2e4361e1be","password":"****"}

--- response: 401 in 4 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-05377de7-ef94-4348-9a7c-6ea6df8281f3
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-05377de7-ef94-4348-9a7c-6ea6df8281f3"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5f062b89-b2a7-4774-b909-0bc4a23971c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f062b89-b2a7-4774-b909-0bc4a23971c5
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5f062b89-b2a7-4774-b909-0bc4a23971c5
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
correlation: qa-cc5311c5-f827-4e1d-983c-6b445de12fc7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc5311c5-f827-4e1d-983c-6b445de12fc7
Content-Type: application/json

--- request body ---
{"handle":"qa-dff18f5b7636","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cc5311c5-f827-4e1d-983c-6b445de12fc7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cc5311c5-f827-4e1d-983c-6b445de12fc7"}
```
