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
| 1 | `POST /v1/accounts` | 201 | 47 | `qa-2234dd1c-e9db-49d2-a92e-8548a5d682ea` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-6a223393-d24f-44fc-a4fe-6faaecdc3a9e` |
| 3 | `POST /v1/auth/token` | 200 | 15 | `qa-7dceec4a-109f-4440-8b06-f4ff5068f9c3` |
| 4 | `POST /v1/credits/purchases` | 201 | 7 | `qa-144bd052-a3e7-4ff3-9604-e595bc449b8c` |
| 5 | `POST /v1/credits/purchases` | 201 | 7 | `qa-e7c71d46-ee1c-48ae-9e2a-7cc970f9521b` |
| 6 | `POST /v1/conversations` | 201 | 30 | `qa-5373462a-f3df-431f-b5af-232966cade38` |
| 7 | `GET /v1/credits/ledger` | 200 | 7 | `qa-ad8de409-2566-4fc5-b858-e67f4445cafc` |
| 8 | `GET /v1/credits/balance` | 200 | 18 | `qa-572e1c86-83dc-41a3-8efc-f053ce43d4bb` |
| 9 | `POST /v1/auth/token` | 200 | 15 | `qa-e0ef784e-17f8-4066-ac96-632f2e11832b` |
| 10 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-56aca7b4-0d1e-4f81-8474-aff97f5c8953` |
| 11 | `POST /v1/auth/token` | 401 | 8 | `qa-b1892df9-0eb8-4ea1-a5fe-f8725ec6d7e2` |
| 12 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-93f62e01-dad3-491e-baa8-7d7b4fcd58f3` |
| 13 | `POST /v1/auth/token` | 401 | 11 | `qa-7191984e-19b2-4c0f-ad50-b1269403301d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2234dd1c-e9db-49d2-a92e-8548a5d682ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2234dd1c-e9db-49d2-a92e-8548a5d682ea
Content-Type: application/json

--- request body ---
{"handle":"qa-1c3ee1a3d204","displayName":"QA 1c3ee1a3d204","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-2234dd1c-e9db-49d2-a92e-8548a5d682ea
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
Location: /v1/accounts/qa-1c3ee1a3d204
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8e8762c1-7f30-45e2-a659-686c85d3f9cc","handle":"qa-1c3ee1a3d204","displayName":"QA 1c3ee1a3d204","region":"eu","role":"user","createdAt":"2026-12-13T16:11:30.852865592Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6a223393-d24f-44fc-a4fe-6faaecdc3a9e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6a223393-d24f-44fc-a4fe-6faaecdc3a9e
Content-Type: application/json

--- request body ---
{"handle":"qa-9700f59a99a0","displayName":"QA 9700f59a99a0","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a223393-d24f-44fc-a4fe-6faaecdc3a9e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 10
Location: /v1/accounts/qa-9700f59a99a0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3db93981-a5de-48d7-9a84-38aacdd02319","handle":"qa-9700f59a99a0","displayName":"QA 9700f59a99a0","region":"eu","role":"user","createdAt":"2026-12-13T16:11:30.885998751Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7dceec4a-109f-4440-8b06-f4ff5068f9c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7dceec4a-109f-4440-8b06-f4ff5068f9c3
Content-Type: application/json

--- request body ---
{"handle":"qa-1c3ee1a3d204","password":"****"}

--- response: 200 in 15 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-7dceec4a-109f-4440-8b06-f4ff5068f9c3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8e8762c1-7f30-45e2-a659-686c85d3f9cc"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-144bd052-a3e7-4ff3-9604-e595bc449b8c

--- request headers ---
Accept: application/json
Idempotency-Key: qa-8a74b4616a6b4efa8c4fff2bd1656a54
X-Correlation-Id: qa-144bd052-a3e7-4ff3-9604-e595bc449b8c
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-144bd052-a3e7-4ff3-9604-e595bc449b8c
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
Location: /v1/credits/purchases/pur_51fd2a9a-65eb-4a6f-9321-e5c7fcdbd882
Content-Length: 144

{"id":"pur_51fd2a9a-65eb-4a6f-9321-e5c7fcdbd882","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-13T16:11:30.937047318Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e7c71d46-ee1c-48ae-9e2a-7cc970f9521b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-bfdc7a16e2fd4426879232dc3d31709e
X-Correlation-Id: qa-e7c71d46-ee1c-48ae-9e2a-7cc970f9521b
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7c71d46-ee1c-48ae-9e2a-7cc970f9521b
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
Location: /v1/credits/purchases/pur_2b76745b-55ba-4c45-b9e8-ac0c679bd643
Content-Length: 144

{"id":"pur_2b76745b-55ba-4c45-b9e8-ac0c679bd643","packId":"pack-50","credits":50,"balanceAfter":65,"createdAt":"2026-12-13T16:11:30.952475818Z"}
```

## 6. POST /v1/conversations

```text
#6 POST http://localhost:7070/v1/conversations
correlation: qa-5373462a-f3df-431f-b5af-232966cade38

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5373462a-f3df-431f-b5af-232966cade38
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9700f59a99a0","subject":"Paid message","message":"Hi"}

--- response: 201 in 30 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-5373462a-f3df-431f-b5af-232966cade38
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
Location: /v1/conversations/cnv_f3c3ec13-d350-4e61-ad8e-ff48b5f1b5b3
X-Data-Region: eu
Content-Length: 235

{"id":"cnv_f3c3ec13-d350-4e61-ad8e-ff48b5f1b5b3","subject":"Paid message","status":"open","region":"eu","participants":["qa-1c3ee1a3d204","qa-9700f59a99a0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:30.986345975Z"}
```

## 7. GET /v1/credits/ledger

```text
#7 GET http://localhost:7070/v1/credits/ledger
correlation: qa-ad8de409-2566-4fc5-b858-e67f4445cafc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad8de409-2566-4fc5-b858-e67f4445cafc
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad8de409-2566-4fc5-b858-e67f4445cafc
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

{"items":[{"id":"led_8baeec2a-a283-4373-819c-66d843ea870e","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-13T16:11:30.852871778Z"},{"id":"led_a80eff15-1da4-4aaa-81dc-5ca3df70a207","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_51fd2a9a-65eb-4a6f-9321-e5c7fcdbd882","createdAt":"2026-12-13T16:11:30.937047318Z"},{"id":"led_2813d9f5-2b70-4d20-a0b4-a536715771d6","type":"purchase","amount":50,"balanceAfter":65,"reference":"pur_2b76745b-55ba-4c45-b9e8-ac0c679bd643","createdAt":"2026-12-13T16:11:30.952475818Z"},{"id":"led_0341d4f1-4434-48bf-96bc-4e580bb2330e","type":"spend","amount":-1,"balanceAfter":64,"reference":"cnv_f3c3ec13-d350-4e61-ad8e-ff48b5f1b5b3","createdAt":"2026-12-13T16:11:30.986337019Z"}],"total":4,"balance":64}
```

## 8. GET /v1/credits/balance

```text
#8 GET http://localhost:7070/v1/credits/balance
correlation: qa-572e1c86-83dc-41a3-8efc-f053ce43d4bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-572e1c86-83dc-41a3-8efc-f053ce43d4bb
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-572e1c86-83dc-41a3-8efc-f053ce43d4bb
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

{"balance":64,"currency":"credits","accountId":"acc_8e8762c1-7f30-45e2-a659-686c85d3f9cc"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-e0ef784e-17f8-4066-ac96-632f2e11832b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0ef784e-17f8-4066-ac96-632f2e11832b
Content-Type: application/json

--- request body ---
{"handle":"qa-9700f59a99a0","password":"****"}

--- response: 200 in 15 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0ef784e-17f8-4066-ac96-632f2e11832b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3db93981-a5de-48d7-9a84-38aacdd02319"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-56aca7b4-0d1e-4f81-8474-aff97f5c8953

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56aca7b4-0d1e-4f81-8474-aff97f5c8953
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-56aca7b4-0d1e-4f81-8474-aff97f5c8953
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
correlation: qa-b1892df9-0eb8-4ea1-a5fe-f8725ec6d7e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1892df9-0eb8-4ea1-a5fe-f8725ec6d7e2
Content-Type: application/json

--- request body ---
{"handle":"qa-9700f59a99a0","password":"****"}

--- response: 401 in 8 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b1892df9-0eb8-4ea1-a5fe-f8725ec6d7e2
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b1892df9-0eb8-4ea1-a5fe-f8725ec6d7e2"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-93f62e01-dad3-491e-baa8-7d7b4fcd58f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93f62e01-dad3-491e-baa8-7d7b4fcd58f3
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-93f62e01-dad3-491e-baa8-7d7b4fcd58f3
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
correlation: qa-7191984e-19b2-4c0f-ad50-b1269403301d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7191984e-19b2-4c0f-ad50-b1269403301d
Content-Type: application/json

--- request body ---
{"handle":"qa-1c3ee1a3d204","password":"****"}

--- response: 401 in 11 ms ---
Date: Sun, 13 Dec 2026 16:11:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7191984e-19b2-4c0f-ad50-b1269403301d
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7191984e-19b2-4c0f-ad50-b1269403301d"}
```
