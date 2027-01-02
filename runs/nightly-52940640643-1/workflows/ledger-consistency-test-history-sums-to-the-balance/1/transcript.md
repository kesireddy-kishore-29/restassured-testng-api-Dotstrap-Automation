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
| 1 | `POST /v1/accounts` | 201 | 436 | `qa-7e70dea9-60d3-42c5-8b60-0d5b91d75e94` |
| 2 | `POST /v1/accounts` | 201 | 71 | `qa-0428dd45-9c68-44d7-945e-b0f38042dab8` |
| 3 | `POST /v1/auth/token` | 200 | 50 | `qa-3ebe62af-82a5-4152-8f48-9579d26cc441` |
| 4 | `POST /v1/credits/purchases` | 201 | 91 | `qa-53bcd2da-9b7e-4c48-b4d9-5cb8517005a1` |
| 5 | `POST /v1/credits/purchases` | 201 | 32 | `qa-765b5cb7-381a-4eb5-a1a1-6f9b8bab0496` |
| 6 | `POST /v1/conversations` | 201 | 20 | `qa-c6af8fe2-adb5-4d0f-a7e4-a52fe188c9f8` |
| 7 | `GET /v1/credits/ledger` | 200 | 10 | `qa-63a8ae75-7163-4b9d-91b6-1e9400086464` |
| 8 | `GET /v1/credits/balance` | 200 | 19 | `qa-eea2c463-2003-4356-b1c7-d97bb9f90103` |
| 9 | `POST /v1/auth/token` | 200 | 24 | `qa-3c55ca36-edf1-4512-821a-114391aca878` |
| 10 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-bad8c37a-22fd-429c-9613-66ab70595a74` |
| 11 | `POST /v1/auth/token` | 401 | 13 | `qa-5c84548a-b385-4f34-9eca-d2fe8f9fbd5d` |
| 12 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-71a2bfd1-c5f7-4da2-92d9-dab561e39bdb` |
| 13 | `POST /v1/auth/token` | 401 | 19 | `qa-be9cc11e-c5f6-4b12-9995-cfbfcacc89b5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7e70dea9-60d3-42c5-8b60-0d5b91d75e94

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e70dea9-60d3-42c5-8b60-0d5b91d75e94
Content-Type: application/json

--- request body ---
{"handle":"qa-4497814704ee","displayName":"QA 4497814704ee","password":"****","region":"eu"}

--- response: 201 in 436 ms ---
Date: Thu, 31 Dec 2026 09:35:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e70dea9-60d3-42c5-8b60-0d5b91d75e94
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
Location: /v1/accounts/qa-4497814704ee
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f4b3ab99-f243-493d-b8f2-c3686000491d","handle":"qa-4497814704ee","displayName":"QA 4497814704ee","region":"eu","role":"user","createdAt":"2026-12-31T09:35:30.924079307Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0428dd45-9c68-44d7-945e-b0f38042dab8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0428dd45-9c68-44d7-945e-b0f38042dab8
Content-Type: application/json

--- request body ---
{"handle":"qa-2c26f1aaaedf","displayName":"QA 2c26f1aaaedf","password":"****","region":"eu"}

--- response: 201 in 71 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-0428dd45-9c68-44d7-945e-b0f38042dab8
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
Location: /v1/accounts/qa-2c26f1aaaedf
X-Served-Region: eu
Content-Length: 181

{"id":"acc_435e62dd-90eb-4525-9f2e-ef70977098a0","handle":"qa-2c26f1aaaedf","displayName":"QA 2c26f1aaaedf","region":"eu","role":"user","createdAt":"2026-12-31T09:35:31.392176887Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-3ebe62af-82a5-4152-8f48-9579d26cc441

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3ebe62af-82a5-4152-8f48-9579d26cc441
Content-Type: application/json

--- request body ---
{"handle":"qa-4497814704ee","password":"****"}

--- response: 200 in 50 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-3ebe62af-82a5-4152-8f48-9579d26cc441
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f4b3ab99-f243-493d-b8f2-c3686000491d"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-53bcd2da-9b7e-4c48-b4d9-5cb8517005a1

--- request headers ---
Accept: application/json
Idempotency-Key: qa-0c4e3bb362c8494785681f4c613f7a2d
X-Correlation-Id: qa-53bcd2da-9b7e-4c48-b4d9-5cb8517005a1
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 91 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-53bcd2da-9b7e-4c48-b4d9-5cb8517005a1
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
Location: /v1/credits/purchases/pur_bf10b3ba-be09-4256-b65f-c698c0260978
Content-Length: 144

{"id":"pur_bf10b3ba-be09-4256-b65f-c698c0260978","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-31T09:35:31.595787969Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-765b5cb7-381a-4eb5-a1a1-6f9b8bab0496

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4e1ea252149e47239ed333a6eec45b00
X-Correlation-Id: qa-765b5cb7-381a-4eb5-a1a1-6f9b8bab0496
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 32 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-765b5cb7-381a-4eb5-a1a1-6f9b8bab0496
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
Location: /v1/credits/purchases/pur_1d4d3e4e-9149-4e7f-9814-180ea72e4bf3
Content-Length: 144

{"id":"pur_1d4d3e4e-9149-4e7f-9814-180ea72e4bf3","packId":"pack-50","credits":50,"balanceAfter":65,"createdAt":"2026-12-31T09:35:31.664254439Z"}
```

## 6. POST /v1/conversations

```text
#6 POST http://localhost:7070/v1/conversations
correlation: qa-c6af8fe2-adb5-4d0f-a7e4-a52fe188c9f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6af8fe2-adb5-4d0f-a7e4-a52fe188c9f8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2c26f1aaaedf","subject":"Paid message","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6af8fe2-adb5-4d0f-a7e4-a52fe188c9f8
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
Location: /v1/conversations/cnv_9394e15b-8776-49fc-9a92-7ec3fedaba00
X-Data-Region: eu
Content-Length: 235

{"id":"cnv_9394e15b-8776-49fc-9a92-7ec3fedaba00","subject":"Paid message","status":"open","region":"eu","participants":["qa-4497814704ee","qa-2c26f1aaaedf"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:31.707146100Z"}
```

## 7. GET /v1/credits/ledger

```text
#7 GET http://localhost:7070/v1/credits/ledger
correlation: qa-63a8ae75-7163-4b9d-91b6-1e9400086464

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63a8ae75-7163-4b9d-91b6-1e9400086464
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-63a8ae75-7163-4b9d-91b6-1e9400086464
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

{"items":[{"id":"led_4089cb15-d15d-44e2-90d6-3596594eef47","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-31T09:35:30.924101491Z"},{"id":"led_40a12f23-ca5e-4a99-a2f4-3576c720fb07","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_bf10b3ba-be09-4256-b65f-c698c0260978","createdAt":"2026-12-31T09:35:31.595787969Z"},{"id":"led_1d39f67d-e1b5-4f90-86a1-1270cf41a2d6","type":"purchase","amount":50,"balanceAfter":65,"reference":"pur_1d4d3e4e-9149-4e7f-9814-180ea72e4bf3","createdAt":"2026-12-31T09:35:31.664254439Z"},{"id":"led_2e1341e9-02ec-4bdb-8fc6-829d57e02806","type":"spend","amount":-1,"balanceAfter":64,"reference":"cnv_9394e15b-8776-49fc-9a92-7ec3fedaba00","createdAt":"2026-12-31T09:35:31.707130290Z"}],"total":4,"balance":64}
```

## 8. GET /v1/credits/balance

```text
#8 GET http://localhost:7070/v1/credits/balance
correlation: qa-eea2c463-2003-4356-b1c7-d97bb9f90103

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eea2c463-2003-4356-b1c7-d97bb9f90103
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-eea2c463-2003-4356-b1c7-d97bb9f90103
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

{"balance":64,"currency":"credits","accountId":"acc_f4b3ab99-f243-493d-b8f2-c3686000491d"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-3c55ca36-edf1-4512-821a-114391aca878

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c55ca36-edf1-4512-821a-114391aca878
Content-Type: application/json

--- request body ---
{"handle":"qa-2c26f1aaaedf","password":"****"}

--- response: 200 in 24 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c55ca36-edf1-4512-821a-114391aca878
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_435e62dd-90eb-4525-9f2e-ef70977098a0"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bad8c37a-22fd-429c-9613-66ab70595a74

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bad8c37a-22fd-429c-9613-66ab70595a74
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bad8c37a-22fd-429c-9613-66ab70595a74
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
correlation: qa-5c84548a-b385-4f34-9eca-d2fe8f9fbd5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c84548a-b385-4f34-9eca-d2fe8f9fbd5d
Content-Type: application/json

--- request body ---
{"handle":"qa-2c26f1aaaedf","password":"****"}

--- response: 401 in 13 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5c84548a-b385-4f34-9eca-d2fe8f9fbd5d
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5c84548a-b385-4f34-9eca-d2fe8f9fbd5d"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-71a2bfd1-c5f7-4da2-92d9-dab561e39bdb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71a2bfd1-c5f7-4da2-92d9-dab561e39bdb
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-71a2bfd1-c5f7-4da2-92d9-dab561e39bdb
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
correlation: qa-be9cc11e-c5f6-4b12-9995-cfbfcacc89b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be9cc11e-c5f6-4b12-9995-cfbfcacc89b5
Content-Type: application/json

--- request body ---
{"handle":"qa-4497814704ee","password":"****"}

--- response: 401 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-be9cc11e-c5f6-4b12-9995-cfbfcacc89b5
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-be9cc11e-c5f6-4b12-9995-cfbfcacc89b5"}
```
