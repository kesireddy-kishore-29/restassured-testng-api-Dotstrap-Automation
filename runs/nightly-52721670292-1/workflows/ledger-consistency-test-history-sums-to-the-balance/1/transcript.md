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
| 1 | `POST /v1/accounts` | 201 | 404 | `qa-1685c884-e125-4f66-b648-9c2ad0932830` |
| 2 | `POST /v1/accounts` | 201 | 87 | `qa-27a7704c-088a-421a-b656-c179ae89da36` |
| 3 | `POST /v1/auth/token` | 200 | 41 | `qa-bdbac206-344a-4c97-9096-4bb4cf9fd449` |
| 4 | `POST /v1/credits/purchases` | 201 | 22 | `qa-639aafce-ce08-49d3-aa59-1a93560af216` |
| 5 | `POST /v1/credits/purchases` | 201 | 12 | `qa-4a7a4e8e-28ed-443a-b271-09ca151c9978` |
| 6 | `POST /v1/conversations` | 201 | 14 | `qa-7f62eebe-c21a-4292-850f-a810b8f97e34` |
| 7 | `GET /v1/credits/ledger` | 200 | 19 | `qa-c42c0e31-87b2-444d-b92b-eed449aba8f7` |
| 8 | `GET /v1/credits/balance` | 200 | 23 | `qa-ce450be8-87d4-4c6d-ac17-1092bf3d45ae` |
| 9 | `POST /v1/auth/token` | 200 | 14 | `qa-43c7017c-66fd-4982-9805-135288d68575` |
| 10 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-ffeef2a8-1cee-44a7-9d41-500c028cb81a` |
| 11 | `POST /v1/auth/token` | 401 | 6 | `qa-a49c9a42-9074-4402-b576-683fb5a7e48f` |
| 12 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-e279dfc8-f130-47b1-b162-99d44c56f5e7` |
| 13 | `POST /v1/auth/token` | 401 | 7 | `qa-81d2bf00-2f3f-473e-b645-8e7dd2f9584a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1685c884-e125-4f66-b648-9c2ad0932830

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1685c884-e125-4f66-b648-9c2ad0932830
Content-Type: application/json

--- request body ---
{"handle":"qa-f2cfa4b5b68f","displayName":"QA f2cfa4b5b68f","password":"****","region":"eu"}

--- response: 201 in 404 ms ---
Date: Wed, 30 Dec 2026 09:31:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-1685c884-e125-4f66-b648-9c2ad0932830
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
Location: /v1/accounts/qa-f2cfa4b5b68f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_faf6aa4d-da9a-463f-972b-ed0f8c4f14ca","handle":"qa-f2cfa4b5b68f","displayName":"QA f2cfa4b5b68f","region":"eu","role":"user","createdAt":"2026-12-30T09:31:14.982991324Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-27a7704c-088a-421a-b656-c179ae89da36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27a7704c-088a-421a-b656-c179ae89da36
Content-Type: application/json

--- request body ---
{"handle":"qa-af566c603e34","displayName":"QA af566c603e34","password":"****","region":"eu"}

--- response: 201 in 87 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-27a7704c-088a-421a-b656-c179ae89da36
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Location: /v1/accounts/qa-af566c603e34
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f4bf5d3c-5a8b-465b-8f03-de86b6e67554","handle":"qa-af566c603e34","displayName":"QA af566c603e34","region":"eu","role":"user","createdAt":"2026-12-30T09:31:15.364946359Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-bdbac206-344a-4c97-9096-4bb4cf9fd449

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bdbac206-344a-4c97-9096-4bb4cf9fd449
Content-Type: application/json

--- request body ---
{"handle":"qa-f2cfa4b5b68f","password":"****"}

--- response: 200 in 41 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-bdbac206-344a-4c97-9096-4bb4cf9fd449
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_faf6aa4d-da9a-463f-972b-ed0f8c4f14ca"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-639aafce-ce08-49d3-aa59-1a93560af216

--- request headers ---
Accept: application/json
Idempotency-Key: qa-38f6406e04364f929da4088f18cf81bd
X-Correlation-Id: qa-639aafce-ce08-49d3-aa59-1a93560af216
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 22 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-639aafce-ce08-49d3-aa59-1a93560af216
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
Location: /v1/credits/purchases/pur_491f3874-8f0d-47cd-860d-d812131c5492
Content-Length: 144

{"id":"pur_491f3874-8f0d-47cd-860d-d812131c5492","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-30T09:31:15.478170344Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-4a7a4e8e-28ed-443a-b271-09ca151c9978

--- request headers ---
Accept: application/json
Idempotency-Key: qa-75fca36bd7ec4e78970bf4f5ebed9261
X-Correlation-Id: qa-4a7a4e8e-28ed-443a-b271-09ca151c9978
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a7a4e8e-28ed-443a-b271-09ca151c9978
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
Location: /v1/credits/purchases/pur_3a51247e-6042-4f1b-bf2c-a5266a028c6e
Content-Length: 144

{"id":"pur_3a51247e-6042-4f1b-bf2c-a5266a028c6e","packId":"pack-50","credits":50,"balanceAfter":65,"createdAt":"2026-12-30T09:31:15.503213576Z"}
```

## 6. POST /v1/conversations

```text
#6 POST http://localhost:7070/v1/conversations
correlation: qa-7f62eebe-c21a-4292-850f-a810b8f97e34

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f62eebe-c21a-4292-850f-a810b8f97e34
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-af566c603e34","subject":"Paid message","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-7f62eebe-c21a-4292-850f-a810b8f97e34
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
Location: /v1/conversations/cnv_a354e936-f8d0-4589-bb5a-7a4f3b477c5f
X-Data-Region: eu
Content-Length: 235

{"id":"cnv_a354e936-f8d0-4589-bb5a-7a4f3b477c5f","subject":"Paid message","status":"open","region":"eu","participants":["qa-f2cfa4b5b68f","qa-af566c603e34"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:15.536170340Z"}
```

## 7. GET /v1/credits/ledger

```text
#7 GET http://localhost:7070/v1/credits/ledger
correlation: qa-c42c0e31-87b2-444d-b92b-eed449aba8f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c42c0e31-87b2-444d-b92b-eed449aba8f7
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-c42c0e31-87b2-444d-b92b-eed449aba8f7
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

{"items":[{"id":"led_97ec2d8d-9174-47d1-8bbf-ed4d6443f67a","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-30T09:31:14.983001780Z"},{"id":"led_b310f07a-d5d6-49be-8c73-05df61025469","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_491f3874-8f0d-47cd-860d-d812131c5492","createdAt":"2026-12-30T09:31:15.478170344Z"},{"id":"led_958f5aea-9d2e-4d34-b56f-27616288a6f1","type":"purchase","amount":50,"balanceAfter":65,"reference":"pur_3a51247e-6042-4f1b-bf2c-a5266a028c6e","createdAt":"2026-12-30T09:31:15.503213576Z"},{"id":"led_85bceadc-4849-4c0e-b835-bcccfef89a42","type":"spend","amount":-1,"balanceAfter":64,"reference":"cnv_a354e936-f8d0-4589-bb5a-7a4f3b477c5f","createdAt":"2026-12-30T09:31:15.536132603Z"}],"total":4,"balance":64}
```

## 8. GET /v1/credits/balance

```text
#8 GET http://localhost:7070/v1/credits/balance
correlation: qa-ce450be8-87d4-4c6d-ac17-1092bf3d45ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce450be8-87d4-4c6d-ac17-1092bf3d45ae
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce450be8-87d4-4c6d-ac17-1092bf3d45ae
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

{"balance":64,"currency":"credits","accountId":"acc_faf6aa4d-da9a-463f-972b-ed0f8c4f14ca"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-43c7017c-66fd-4982-9805-135288d68575

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43c7017c-66fd-4982-9805-135288d68575
Content-Type: application/json

--- request body ---
{"handle":"qa-af566c603e34","password":"****"}

--- response: 200 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-43c7017c-66fd-4982-9805-135288d68575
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f4bf5d3c-5a8b-465b-8f03-de86b6e67554"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ffeef2a8-1cee-44a7-9d41-500c028cb81a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ffeef2a8-1cee-44a7-9d41-500c028cb81a
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ffeef2a8-1cee-44a7-9d41-500c028cb81a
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
correlation: qa-a49c9a42-9074-4402-b576-683fb5a7e48f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a49c9a42-9074-4402-b576-683fb5a7e48f
Content-Type: application/json

--- request body ---
{"handle":"qa-af566c603e34","password":"****"}

--- response: 401 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a49c9a42-9074-4402-b576-683fb5a7e48f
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a49c9a42-9074-4402-b576-683fb5a7e48f"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e279dfc8-f130-47b1-b162-99d44c56f5e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e279dfc8-f130-47b1-b162-99d44c56f5e7
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e279dfc8-f130-47b1-b162-99d44c56f5e7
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
correlation: qa-81d2bf00-2f3f-473e-b645-8e7dd2f9584a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81d2bf00-2f3f-473e-b645-8e7dd2f9584a
Content-Type: application/json

--- request body ---
{"handle":"qa-f2cfa4b5b68f","password":"****"}

--- response: 401 in 7 ms ---
Date: Wed, 30 Dec 2026 09:31:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-81d2bf00-2f3f-473e-b645-8e7dd2f9584a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 563
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-81d2bf00-2f3f-473e-b645-8e7dd2f9584a"}
```
