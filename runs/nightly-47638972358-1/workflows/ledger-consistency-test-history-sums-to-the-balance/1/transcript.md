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
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-1d62ace4-a522-40a3-af23-a94f0b3e96e9` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-e5e2a785-353b-49d4-850f-ef10ee8de4f8` |
| 3 | `POST /v1/auth/token` | 200 | 36 | `qa-c25e1bfb-bffa-4863-9480-dd4417030326` |
| 4 | `POST /v1/credits/purchases` | 201 | 11 | `qa-c7651ed7-ffbe-400e-8708-4725e95a1bd1` |
| 5 | `POST /v1/credits/purchases` | 201 | 6 | `qa-2af81ecd-05c4-418d-875e-c6d58b5dc832` |
| 6 | `POST /v1/conversations` | 201 | 7 | `qa-b51fcd96-094f-4bb4-bf51-eeb0b0e8e077` |
| 7 | `GET /v1/credits/ledger` | 200 | 8 | `qa-7fb0fbd3-1b69-40f4-a46a-9922d92e63ff` |
| 8 | `GET /v1/credits/balance` | 200 | 9 | `qa-5ca53114-9e49-4ca1-bc02-f745074da33e` |
| 9 | `POST /v1/auth/token` | 200 | 16 | `qa-a6eb99ac-3a56-4706-95ca-fd692013ff9c` |
| 10 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-6857b2e5-9994-4513-b25e-7e3d9cf26815` |
| 11 | `POST /v1/auth/token` | 401 | 11 | `qa-37812520-0fbd-4591-af52-e26008166f24` |
| 12 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-3ead8db8-1d8b-41d5-a7b8-ad8cec111618` |
| 13 | `POST /v1/auth/token` | 401 | 9 | `qa-21e05259-b57b-4bef-a19d-606ba2636ad8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1d62ace4-a522-40a3-af23-a94f0b3e96e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d62ace4-a522-40a3-af23-a94f0b3e96e9
Content-Type: application/json

--- request body ---
{"handle":"qa-10560df7dbb5","displayName":"QA 10560df7dbb5","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-1d62ace4-a522-40a3-af23-a94f0b3e96e9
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
Location: /v1/accounts/qa-10560df7dbb5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b0b53407-c2c5-4fd7-882a-04d4f5508fd0","handle":"qa-10560df7dbb5","displayName":"QA 10560df7dbb5","region":"eu","role":"user","createdAt":"2026-12-06T10:32:56.751144660Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e5e2a785-353b-49d4-850f-ef10ee8de4f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5e2a785-353b-49d4-850f-ef10ee8de4f8
Content-Type: application/json

--- request body ---
{"handle":"qa-830a358ab6ad","displayName":"QA 830a358ab6ad","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-e5e2a785-353b-49d4-850f-ef10ee8de4f8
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
Location: /v1/accounts/qa-830a358ab6ad
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e1de75fe-512c-43cb-bd6d-4eef14220130","handle":"qa-830a358ab6ad","displayName":"QA 830a358ab6ad","region":"eu","role":"user","createdAt":"2026-12-06T10:32:56.790433099Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c25e1bfb-bffa-4863-9480-dd4417030326

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c25e1bfb-bffa-4863-9480-dd4417030326
Content-Type: application/json

--- request body ---
{"handle":"qa-10560df7dbb5","password":"****"}

--- response: 200 in 36 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-c25e1bfb-bffa-4863-9480-dd4417030326
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b0b53407-c2c5-4fd7-882a-04d4f5508fd0"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c7651ed7-ffbe-400e-8708-4725e95a1bd1

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ab868ee5aabf418f986fb6b451dc7ffe
X-Correlation-Id: qa-c7651ed7-ffbe-400e-8708-4725e95a1bd1
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 11 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7651ed7-ffbe-400e-8708-4725e95a1bd1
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
Location: /v1/credits/purchases/pur_2ecd1add-1245-4422-91eb-306ee30e096f
Content-Length: 144

{"id":"pur_2ecd1add-1245-4422-91eb-306ee30e096f","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-06T10:32:56.880475328Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-2af81ecd-05c4-418d-875e-c6d58b5dc832

--- request headers ---
Accept: application/json
Idempotency-Key: qa-25c588d2a91940cf842e36419bed21fd
X-Correlation-Id: qa-2af81ecd-05c4-418d-875e-c6d58b5dc832
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 6 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-2af81ecd-05c4-418d-875e-c6d58b5dc832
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
Location: /v1/credits/purchases/pur_e6a2dba2-30f0-49a1-8a2e-986f12b2fdef
Content-Length: 144

{"id":"pur_e6a2dba2-30f0-49a1-8a2e-986f12b2fdef","packId":"pack-50","credits":50,"balanceAfter":65,"createdAt":"2026-12-06T10:32:56.893038440Z"}
```

## 6. POST /v1/conversations

```text
#6 POST http://localhost:7070/v1/conversations
correlation: qa-b51fcd96-094f-4bb4-bf51-eeb0b0e8e077

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b51fcd96-094f-4bb4-bf51-eeb0b0e8e077
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-830a358ab6ad","subject":"Paid message","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-b51fcd96-094f-4bb4-bf51-eeb0b0e8e077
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
Location: /v1/conversations/cnv_5ff938b5-bc4c-4d24-861a-9c6ee9533659
X-Data-Region: eu
Content-Length: 235

{"id":"cnv_5ff938b5-bc4c-4d24-861a-9c6ee9533659","subject":"Paid message","status":"open","region":"eu","participants":["qa-10560df7dbb5","qa-830a358ab6ad"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:32:56.910574351Z"}
```

## 7. GET /v1/credits/ledger

```text
#7 GET http://localhost:7070/v1/credits/ledger
correlation: qa-7fb0fbd3-1b69-40f4-a46a-9922d92e63ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7fb0fbd3-1b69-40f4-a46a-9922d92e63ff
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-7fb0fbd3-1b69-40f4-a46a-9922d92e63ff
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

{"items":[{"id":"led_536d1231-c636-4f45-b47d-e869e1de4949","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-06T10:32:56.751163839Z"},{"id":"led_01f55999-9cca-48aa-ac25-22d461d61d96","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_2ecd1add-1245-4422-91eb-306ee30e096f","createdAt":"2026-12-06T10:32:56.880475328Z"},{"id":"led_5b38661e-0a95-488e-9557-47e5d9e11cf7","type":"purchase","amount":50,"balanceAfter":65,"reference":"pur_e6a2dba2-30f0-49a1-8a2e-986f12b2fdef","createdAt":"2026-12-06T10:32:56.893038440Z"},{"id":"led_a0ef8b17-6ac5-4a44-a048-66a7186f0f28","type":"spend","amount":-1,"balanceAfter":64,"reference":"cnv_5ff938b5-bc4c-4d24-861a-9c6ee9533659","createdAt":"2026-12-06T10:32:56.910544886Z"}],"total":4,"balance":64}
```

## 8. GET /v1/credits/balance

```text
#8 GET http://localhost:7070/v1/credits/balance
correlation: qa-5ca53114-9e49-4ca1-bc02-f745074da33e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ca53114-9e49-4ca1-bc02-f745074da33e
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ca53114-9e49-4ca1-bc02-f745074da33e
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

{"balance":64,"currency":"credits","accountId":"acc_b0b53407-c2c5-4fd7-882a-04d4f5508fd0"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-a6eb99ac-3a56-4706-95ca-fd692013ff9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a6eb99ac-3a56-4706-95ca-fd692013ff9c
Content-Type: application/json

--- request body ---
{"handle":"qa-830a358ab6ad","password":"****"}

--- response: 200 in 16 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-a6eb99ac-3a56-4706-95ca-fd692013ff9c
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e1de75fe-512c-43cb-bd6d-4eef14220130"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6857b2e5-9994-4513-b25e-7e3d9cf26815

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6857b2e5-9994-4513-b25e-7e3d9cf26815
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sun, 06 Dec 2026 10:32:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6857b2e5-9994-4513-b25e-7e3d9cf26815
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
correlation: qa-37812520-0fbd-4591-af52-e26008166f24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37812520-0fbd-4591-af52-e26008166f24
Content-Type: application/json

--- request body ---
{"handle":"qa-830a358ab6ad","password":"****"}

--- response: 401 in 11 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-37812520-0fbd-4591-af52-e26008166f24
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-37812520-0fbd-4591-af52-e26008166f24"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3ead8db8-1d8b-41d5-a7b8-ad8cec111618

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ead8db8-1d8b-41d5-a7b8-ad8cec111618
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3ead8db8-1d8b-41d5-a7b8-ad8cec111618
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
correlation: qa-21e05259-b57b-4bef-a19d-606ba2636ad8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21e05259-b57b-4bef-a19d-606ba2636ad8
Content-Type: application/json

--- request body ---
{"handle":"qa-10560df7dbb5","password":"****"}

--- response: 401 in 9 ms ---
Date: Sun, 06 Dec 2026 10:32:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-21e05259-b57b-4bef-a19d-606ba2636ad8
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-21e05259-b57b-4bef-a19d-606ba2636ad8"}
```
