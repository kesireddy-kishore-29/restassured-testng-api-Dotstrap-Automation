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
| 1 | `POST /v1/accounts` | 201 | 14 | `qa-4c6b3a4e-2400-4128-a6ed-8e767690831a` |
| 2 | `POST /v1/accounts` | 201 | 53 | `qa-11284038-0436-40e4-a992-cebb41baf561` |
| 3 | `POST /v1/auth/token` | 200 | 44 | `qa-84a044fa-edf1-4f0e-a11c-fcd6f07e4dc8` |
| 4 | `POST /v1/credits/purchases` | 201 | 15 | `qa-8d88cd9c-bc4f-4b44-ae89-9f4f4985f65f` |
| 5 | `POST /v1/credits/purchases` | 201 | 7 | `qa-5023c546-e3c7-4e16-9d7a-47656191ea3f` |
| 6 | `POST /v1/conversations` | 201 | 8 | `qa-c563e352-4d79-4005-a87c-dc600dd5cc49` |
| 7 | `GET /v1/credits/ledger` | 200 | 23 | `qa-a44c5387-4855-4f77-a78f-973e90288147` |
| 8 | `GET /v1/credits/balance` | 200 | 12 | `qa-3225cecc-3436-4bf1-b258-b30cc3292aca` |
| 9 | `POST /v1/auth/token` | 200 | 24 | `qa-232ad742-a663-4bf9-bd7a-71e5f9f2f0a6` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-30788b08-0409-4dc6-aee3-ababc4d9ea67` |
| 11 | `POST /v1/auth/token` | 401 | 14 | `qa-3c89ecd9-b254-4be1-8fb6-4bd20e88cc85` |
| 12 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-212e5541-6bbf-4f3e-9c69-a130762943d8` |
| 13 | `POST /v1/auth/token` | 401 | 14 | `qa-08c36fa3-1eb1-4779-9fcf-f2220ae4d9b8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4c6b3a4e-2400-4128-a6ed-8e767690831a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c6b3a4e-2400-4128-a6ed-8e767690831a
Content-Type: application/json

--- request body ---
{"handle":"qa-b3249ef885ab","displayName":"QA b3249ef885ab","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c6b3a4e-2400-4128-a6ed-8e767690831a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Location: /v1/accounts/qa-b3249ef885ab
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7d3b6493-64fe-4ea7-a195-869d8020cea5","handle":"qa-b3249ef885ab","displayName":"QA b3249ef885ab","region":"eu","role":"user","createdAt":"2026-12-07T11:44:50.907134218Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-11284038-0436-40e4-a992-cebb41baf561

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11284038-0436-40e4-a992-cebb41baf561
Content-Type: application/json

--- request body ---
{"handle":"qa-61f4d3789d0d","displayName":"QA 61f4d3789d0d","password":"****","region":"eu"}

--- response: 201 in 53 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-11284038-0436-40e4-a992-cebb41baf561
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Location: /v1/accounts/qa-61f4d3789d0d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5fcacd82-6315-4d0d-a1b3-067a1589c029","handle":"qa-61f4d3789d0d","displayName":"QA 61f4d3789d0d","region":"eu","role":"user","createdAt":"2026-12-07T11:44:50.964326882Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-84a044fa-edf1-4f0e-a11c-fcd6f07e4dc8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84a044fa-edf1-4f0e-a11c-fcd6f07e4dc8
Content-Type: application/json

--- request body ---
{"handle":"qa-b3249ef885ab","password":"****"}

--- response: 200 in 44 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-84a044fa-edf1-4f0e-a11c-fcd6f07e4dc8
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7d3b6493-64fe-4ea7-a195-869d8020cea5"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-8d88cd9c-bc4f-4b44-ae89-9f4f4985f65f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-cdd30aebbd654bea87cc2867b0f93f6f
X-Correlation-Id: qa-8d88cd9c-bc4f-4b44-ae89-9f4f4985f65f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 15 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d88cd9c-bc4f-4b44-ae89-9f4f4985f65f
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
Location: /v1/credits/purchases/pur_f492be88-f041-43ab-ad30-b19ddeb0318b
Content-Length: 144

{"id":"pur_f492be88-f041-43ab-ad30-b19ddeb0318b","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-07T11:44:51.075373900Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-5023c546-e3c7-4e16-9d7a-47656191ea3f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b742afda40234515a27c9a491c0cf06f
X-Correlation-Id: qa-5023c546-e3c7-4e16-9d7a-47656191ea3f
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-5023c546-e3c7-4e16-9d7a-47656191ea3f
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
Location: /v1/credits/purchases/pur_eb071b7c-17b5-49fa-b665-93cf6bee209c
Content-Length: 144

{"id":"pur_eb071b7c-17b5-49fa-b665-93cf6bee209c","packId":"pack-50","credits":50,"balanceAfter":65,"createdAt":"2026-12-07T11:44:51.088768761Z"}
```

## 6. POST /v1/conversations

```text
#6 POST http://localhost:7070/v1/conversations
correlation: qa-c563e352-4d79-4005-a87c-dc600dd5cc49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c563e352-4d79-4005-a87c-dc600dd5cc49
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-61f4d3789d0d","subject":"Paid message","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-c563e352-4d79-4005-a87c-dc600dd5cc49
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
Location: /v1/conversations/cnv_fdbe6193-d761-4700-8cc0-aa75c93c0ddd
X-Data-Region: eu
Content-Length: 235

{"id":"cnv_fdbe6193-d761-4700-8cc0-aa75c93c0ddd","subject":"Paid message","status":"open","region":"eu","participants":["qa-b3249ef885ab","qa-61f4d3789d0d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:51.109591351Z"}
```

## 7. GET /v1/credits/ledger

```text
#7 GET http://localhost:7070/v1/credits/ledger
correlation: qa-a44c5387-4855-4f77-a78f-973e90288147

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a44c5387-4855-4f77-a78f-973e90288147
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-a44c5387-4855-4f77-a78f-973e90288147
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

{"items":[{"id":"led_1b3d651b-32ee-447a-b2ce-922cb06616e1","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-07T11:44:50.907144387Z"},{"id":"led_516aa2ce-cfe0-4556-ba39-b741efed0f9b","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_f492be88-f041-43ab-ad30-b19ddeb0318b","createdAt":"2026-12-07T11:44:51.075373900Z"},{"id":"led_1620b1a6-be69-44fc-85b2-8dd162f2eff2","type":"purchase","amount":50,"balanceAfter":65,"reference":"pur_eb071b7c-17b5-49fa-b665-93cf6bee209c","createdAt":"2026-12-07T11:44:51.088768761Z"},{"id":"led_d650ba18-51ea-4a92-ae06-ffc43b614c82","type":"spend","amount":-1,"balanceAfter":64,"reference":"cnv_fdbe6193-d761-4700-8cc0-aa75c93c0ddd","createdAt":"2026-12-07T11:44:51.109573788Z"}],"total":4,"balance":64}
```

## 8. GET /v1/credits/balance

```text
#8 GET http://localhost:7070/v1/credits/balance
correlation: qa-3225cecc-3436-4bf1-b258-b30cc3292aca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3225cecc-3436-4bf1-b258-b30cc3292aca
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-3225cecc-3436-4bf1-b258-b30cc3292aca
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

{"balance":64,"currency":"credits","accountId":"acc_7d3b6493-64fe-4ea7-a195-869d8020cea5"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-232ad742-a663-4bf9-bd7a-71e5f9f2f0a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-232ad742-a663-4bf9-bd7a-71e5f9f2f0a6
Content-Type: application/json

--- request body ---
{"handle":"qa-61f4d3789d0d","password":"****"}

--- response: 200 in 24 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-232ad742-a663-4bf9-bd7a-71e5f9f2f0a6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5fcacd82-6315-4d0d-a1b3-067a1589c029"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-30788b08-0409-4dc6-aee3-ababc4d9ea67

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30788b08-0409-4dc6-aee3-ababc4d9ea67
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-30788b08-0409-4dc6-aee3-ababc4d9ea67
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
correlation: qa-3c89ecd9-b254-4be1-8fb6-4bd20e88cc85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c89ecd9-b254-4be1-8fb6-4bd20e88cc85
Content-Type: application/json

--- request body ---
{"handle":"qa-61f4d3789d0d","password":"****"}

--- response: 401 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3c89ecd9-b254-4be1-8fb6-4bd20e88cc85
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3c89ecd9-b254-4be1-8fb6-4bd20e88cc85"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-212e5541-6bbf-4f3e-9c69-a130762943d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-212e5541-6bbf-4f3e-9c69-a130762943d8
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-212e5541-6bbf-4f3e-9c69-a130762943d8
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
correlation: qa-08c36fa3-1eb1-4779-9fcf-f2220ae4d9b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08c36fa3-1eb1-4779-9fcf-f2220ae4d9b8
Content-Type: application/json

--- request body ---
{"handle":"qa-b3249ef885ab","password":"****"}

--- response: 401 in 14 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-08c36fa3-1eb1-4779-9fcf-f2220ae4d9b8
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-08c36fa3-1eb1-4779-9fcf-f2220ae4d9b8"}
```
