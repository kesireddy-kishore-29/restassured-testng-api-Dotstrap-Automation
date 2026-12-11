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
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-cbca81e1-7ce9-4350-a26b-e6ea4d56c9eb` |
| 2 | `POST /v1/accounts` | 201 | 19 | `qa-40e8a8ce-432a-4d1f-a843-d2c513af1c14` |
| 3 | `POST /v1/auth/token` | 200 | 54 | `qa-f74b09b3-3ed1-4ace-ac99-b92969563400` |
| 4 | `POST /v1/credits/purchases` | 201 | 15 | `qa-98529246-fdc6-4a88-91db-801929968fe2` |
| 5 | `POST /v1/credits/purchases` | 201 | 38 | `qa-90c4f33e-262e-4b96-aa75-6dc5f1a4eb4a` |
| 6 | `POST /v1/conversations` | 201 | 11 | `qa-571b59b7-00b2-4480-933f-f6adca429a4e` |
| 7 | `GET /v1/credits/ledger` | 200 | 28 | `qa-7dd77945-1c85-442d-ba7a-499c5f9bfa42` |
| 8 | `GET /v1/credits/balance` | 200 | 14 | `qa-ef3cf5cb-a89f-4a3e-be8c-87a1012352a0` |
| 9 | `POST /v1/auth/token` | 200 | 21 | `qa-9862149d-45c5-494f-9c38-91dca2e9d64b` |
| 10 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-c1a3a2e1-4c3b-4217-8633-f48cab654db8` |
| 11 | `POST /v1/auth/token` | 401 | 18 | `qa-f0f0974b-7814-4070-b5c8-39e8df42b5d9` |
| 12 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-7302838c-7d07-462c-a1f9-06b9b1b8ec16` |
| 13 | `POST /v1/auth/token` | 401 | 10 | `qa-7d45e027-5897-4e4e-a582-85ed4cbac407` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cbca81e1-7ce9-4350-a26b-e6ea4d56c9eb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbca81e1-7ce9-4350-a26b-e6ea4d56c9eb
Content-Type: application/json

--- request body ---
{"handle":"qa-8454e70a5a01","displayName":"QA 8454e70a5a01","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-cbca81e1-7ce9-4350-a26b-e6ea4d56c9eb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Location: /v1/accounts/qa-8454e70a5a01
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9c280fe3-a8ec-4e9f-a510-514ecae09dd0","handle":"qa-8454e70a5a01","displayName":"QA 8454e70a5a01","region":"eu","role":"user","createdAt":"2026-12-11T18:22:16.586758687Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-40e8a8ce-432a-4d1f-a843-d2c513af1c14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40e8a8ce-432a-4d1f-a843-d2c513af1c14
Content-Type: application/json

--- request body ---
{"handle":"qa-30495749fa2f","displayName":"QA 30495749fa2f","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-40e8a8ce-432a-4d1f-a843-d2c513af1c14
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Location: /v1/accounts/qa-30495749fa2f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_936235c4-9003-4cf3-b0c3-6e7b3adf8b14","handle":"qa-30495749fa2f","displayName":"QA 30495749fa2f","region":"eu","role":"user","createdAt":"2026-12-11T18:22:16.618536807Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f74b09b3-3ed1-4ace-ac99-b92969563400

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f74b09b3-3ed1-4ace-ac99-b92969563400
Content-Type: application/json

--- request body ---
{"handle":"qa-8454e70a5a01","password":"****"}

--- response: 200 in 54 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-f74b09b3-3ed1-4ace-ac99-b92969563400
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9c280fe3-a8ec-4e9f-a510-514ecae09dd0"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-98529246-fdc6-4a88-91db-801929968fe2

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ddd981850420475ea350cd7e616960c4
X-Correlation-Id: qa-98529246-fdc6-4a88-91db-801929968fe2
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-98529246-fdc6-4a88-91db-801929968fe2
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
Location: /v1/credits/purchases/pur_e70ea8aa-8eba-4c91-9b15-94c7a138260f
Content-Length: 144

{"id":"pur_e70ea8aa-8eba-4c91-9b15-94c7a138260f","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-11T18:22:16.746599410Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-90c4f33e-262e-4b96-aa75-6dc5f1a4eb4a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-fda580b7b95c4c58937759d3cc7a0407
X-Correlation-Id: qa-90c4f33e-262e-4b96-aa75-6dc5f1a4eb4a
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 38 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-90c4f33e-262e-4b96-aa75-6dc5f1a4eb4a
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
Location: /v1/credits/purchases/pur_2eaf5a63-b483-4c22-b68a-d78852145095
Content-Length: 144

{"id":"pur_2eaf5a63-b483-4c22-b68a-d78852145095","packId":"pack-50","credits":50,"balanceAfter":65,"createdAt":"2026-12-11T18:22:16.799773499Z"}
```

## 6. POST /v1/conversations

```text
#6 POST http://localhost:7070/v1/conversations
correlation: qa-571b59b7-00b2-4480-933f-f6adca429a4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-571b59b7-00b2-4480-933f-f6adca429a4e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-30495749fa2f","subject":"Paid message","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-571b59b7-00b2-4480-933f-f6adca429a4e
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
Location: /v1/conversations/cnv_a2f3279b-d809-489f-b9c2-a80aeeaeef51
X-Data-Region: eu
Content-Length: 235

{"id":"cnv_a2f3279b-d809-489f-b9c2-a80aeeaeef51","subject":"Paid message","status":"open","region":"eu","participants":["qa-8454e70a5a01","qa-30495749fa2f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:16.823482771Z"}
```

## 7. GET /v1/credits/ledger

```text
#7 GET http://localhost:7070/v1/credits/ledger
correlation: qa-7dd77945-1c85-442d-ba7a-499c5f9bfa42

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7dd77945-1c85-442d-ba7a-499c5f9bfa42
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-7dd77945-1c85-442d-ba7a-499c5f9bfa42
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

{"items":[{"id":"led_308520f6-8f6f-421a-a56b-2d91c5d469b7","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-11T18:22:16.586777196Z"},{"id":"led_d26c46a7-d975-4d64-bb48-043b38c5de7f","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_e70ea8aa-8eba-4c91-9b15-94c7a138260f","createdAt":"2026-12-11T18:22:16.746599410Z"},{"id":"led_fc88611c-7289-475b-81f7-7e02e0cb39ba","type":"purchase","amount":50,"balanceAfter":65,"reference":"pur_2eaf5a63-b483-4c22-b68a-d78852145095","createdAt":"2026-12-11T18:22:16.799773499Z"},{"id":"led_3372a679-9112-485f-964b-8b0808d19e7f","type":"spend","amount":-1,"balanceAfter":64,"reference":"cnv_a2f3279b-d809-489f-b9c2-a80aeeaeef51","createdAt":"2026-12-11T18:22:16.823442323Z"}],"total":4,"balance":64}
```

## 8. GET /v1/credits/balance

```text
#8 GET http://localhost:7070/v1/credits/balance
correlation: qa-ef3cf5cb-a89f-4a3e-be8c-87a1012352a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef3cf5cb-a89f-4a3e-be8c-87a1012352a0
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef3cf5cb-a89f-4a3e-be8c-87a1012352a0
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

{"balance":64,"currency":"credits","accountId":"acc_9c280fe3-a8ec-4e9f-a510-514ecae09dd0"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-9862149d-45c5-494f-9c38-91dca2e9d64b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9862149d-45c5-494f-9c38-91dca2e9d64b
Content-Type: application/json

--- request body ---
{"handle":"qa-30495749fa2f","password":"****"}

--- response: 200 in 21 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-9862149d-45c5-494f-9c38-91dca2e9d64b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_936235c4-9003-4cf3-b0c3-6e7b3adf8b14"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c1a3a2e1-4c3b-4217-8633-f48cab654db8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1a3a2e1-4c3b-4217-8633-f48cab654db8
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c1a3a2e1-4c3b-4217-8633-f48cab654db8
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
correlation: qa-f0f0974b-7814-4070-b5c8-39e8df42b5d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0f0974b-7814-4070-b5c8-39e8df42b5d9
Content-Type: application/json

--- request body ---
{"handle":"qa-30495749fa2f","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f0f0974b-7814-4070-b5c8-39e8df42b5d9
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f0f0974b-7814-4070-b5c8-39e8df42b5d9"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7302838c-7d07-462c-a1f9-06b9b1b8ec16

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7302838c-7d07-462c-a1f9-06b9b1b8ec16
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7302838c-7d07-462c-a1f9-06b9b1b8ec16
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
correlation: qa-7d45e027-5897-4e4e-a582-85ed4cbac407

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d45e027-5897-4e4e-a582-85ed4cbac407
Content-Type: application/json

--- request body ---
{"handle":"qa-8454e70a5a01","password":"****"}

--- response: 401 in 10 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7d45e027-5897-4e4e-a582-85ed4cbac407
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7d45e027-5897-4e4e-a582-85ed4cbac407"}
```
