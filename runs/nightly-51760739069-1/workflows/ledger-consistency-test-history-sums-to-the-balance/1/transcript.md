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
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-78c4d284-8606-4385-a888-832449644a41` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-c5625017-5ab3-4182-acfa-d0b9dbb85844` |
| 3 | `POST /v1/auth/token` | 200 | 15 | `qa-4b0da1c8-44ae-42fd-930c-d508d0be69cd` |
| 4 | `POST /v1/credits/purchases` | 201 | 9 | `qa-347a35a2-afa7-47d8-9a0d-8d0104038046` |
| 5 | `POST /v1/credits/purchases` | 201 | 17 | `qa-4cec288f-d62a-4057-bd5e-7070f659fb2e` |
| 6 | `POST /v1/conversations` | 201 | 14 | `qa-219c85d4-8b3e-4c3d-a536-c635dcb58bc9` |
| 7 | `GET /v1/credits/ledger` | 200 | 8 | `qa-59cb25c9-56e3-4fd3-9e0a-e5e3dfd044d0` |
| 8 | `GET /v1/credits/balance` | 200 | 12 | `qa-22f393e7-3d3a-4843-b5d3-1f66172ddf0b` |
| 9 | `POST /v1/auth/token` | 200 | 21 | `qa-1f2f41fc-1802-44e3-81a9-974ab9694d28` |
| 10 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-b3b8b9c7-e494-42bb-a3d8-e9b0ef97997a` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-b8425edb-3f74-4569-83aa-c3ec77dbebde` |
| 12 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-8bb09dce-ae3f-420d-9073-93c583986f21` |
| 13 | `POST /v1/auth/token` | 401 | 6 | `qa-41127f48-0547-4256-82b4-047bf5d529a0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-78c4d284-8606-4385-a888-832449644a41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78c4d284-8606-4385-a888-832449644a41
Content-Type: application/json

--- request body ---
{"handle":"qa-921c6a6aae2c","displayName":"QA 921c6a6aae2c","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-78c4d284-8606-4385-a888-832449644a41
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
Location: /v1/accounts/qa-921c6a6aae2c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_80ab950f-fcb0-4f18-9a6e-fccaa46515ea","handle":"qa-921c6a6aae2c","displayName":"QA 921c6a6aae2c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:25.136293198Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c5625017-5ab3-4182-acfa-d0b9dbb85844

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c5625017-5ab3-4182-acfa-d0b9dbb85844
Content-Type: application/json

--- request body ---
{"handle":"qa-ec7aba0e347c","displayName":"QA ec7aba0e347c","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-c5625017-5ab3-4182-acfa-d0b9dbb85844
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 10
Location: /v1/accounts/qa-ec7aba0e347c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0091df67-610e-4a25-abc6-853cfe6cbc9c","handle":"qa-ec7aba0e347c","displayName":"QA ec7aba0e347c","region":"eu","role":"user","createdAt":"2026-12-25T09:11:25.180306624Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4b0da1c8-44ae-42fd-930c-d508d0be69cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b0da1c8-44ae-42fd-930c-d508d0be69cd
Content-Type: application/json

--- request body ---
{"handle":"qa-921c6a6aae2c","password":"****"}

--- response: 200 in 15 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b0da1c8-44ae-42fd-930c-d508d0be69cd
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_80ab950f-fcb0-4f18-9a6e-fccaa46515ea"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-347a35a2-afa7-47d8-9a0d-8d0104038046

--- request headers ---
Accept: application/json
Idempotency-Key: qa-d5efc3f004e5424b89cbab9b800ddfdb
X-Correlation-Id: qa-347a35a2-afa7-47d8-9a0d-8d0104038046
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-347a35a2-afa7-47d8-9a0d-8d0104038046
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
Location: /v1/credits/purchases/pur_f46de1fb-f404-44ce-b8d9-cd157bd7e505
Content-Length: 144

{"id":"pur_f46de1fb-f404-44ce-b8d9-cd157bd7e505","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-25T09:11:25.234167573Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-4cec288f-d62a-4057-bd5e-7070f659fb2e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e7adb658a92f4900a2002222481a0945
X-Correlation-Id: qa-4cec288f-d62a-4057-bd5e-7070f659fb2e
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 17 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-4cec288f-d62a-4057-bd5e-7070f659fb2e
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
Location: /v1/credits/purchases/pur_ad912969-8e1f-4d0f-9cd5-2f8a47f0947a
Content-Length: 144

{"id":"pur_ad912969-8e1f-4d0f-9cd5-2f8a47f0947a","packId":"pack-50","credits":50,"balanceAfter":65,"createdAt":"2026-12-25T09:11:25.259249919Z"}
```

## 6. POST /v1/conversations

```text
#6 POST http://localhost:7070/v1/conversations
correlation: qa-219c85d4-8b3e-4c3d-a536-c635dcb58bc9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-219c85d4-8b3e-4c3d-a536-c635dcb58bc9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ec7aba0e347c","subject":"Paid message","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-219c85d4-8b3e-4c3d-a536-c635dcb58bc9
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
Location: /v1/conversations/cnv_5a0d48fa-630c-41be-a690-c4ea3a7d9efa
X-Data-Region: eu
Content-Length: 235

{"id":"cnv_5a0d48fa-630c-41be-a690-c4ea3a7d9efa","subject":"Paid message","status":"open","region":"eu","participants":["qa-921c6a6aae2c","qa-ec7aba0e347c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:25.287408427Z"}
```

## 7. GET /v1/credits/ledger

```text
#7 GET http://localhost:7070/v1/credits/ledger
correlation: qa-59cb25c9-56e3-4fd3-9e0a-e5e3dfd044d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59cb25c9-56e3-4fd3-9e0a-e5e3dfd044d0
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-59cb25c9-56e3-4fd3-9e0a-e5e3dfd044d0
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

{"items":[{"id":"led_2e63e757-9eda-4faf-83da-ecf43cfb7720","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-25T09:11:25.136305394Z"},{"id":"led_cf355d66-6a33-4e39-879a-38e7ad4582d1","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_f46de1fb-f404-44ce-b8d9-cd157bd7e505","createdAt":"2026-12-25T09:11:25.234167573Z"},{"id":"led_196ba2a0-d8a2-41e7-ad2c-2c2b616c99fb","type":"purchase","amount":50,"balanceAfter":65,"reference":"pur_ad912969-8e1f-4d0f-9cd5-2f8a47f0947a","createdAt":"2026-12-25T09:11:25.259249919Z"},{"id":"led_8950738a-de3c-4eec-a138-a4cecd686269","type":"spend","amount":-1,"balanceAfter":64,"reference":"cnv_5a0d48fa-630c-41be-a690-c4ea3a7d9efa","createdAt":"2026-12-25T09:11:25.287386688Z"}],"total":4,"balance":64}
```

## 8. GET /v1/credits/balance

```text
#8 GET http://localhost:7070/v1/credits/balance
correlation: qa-22f393e7-3d3a-4843-b5d3-1f66172ddf0b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22f393e7-3d3a-4843-b5d3-1f66172ddf0b
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-22f393e7-3d3a-4843-b5d3-1f66172ddf0b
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

{"balance":64,"currency":"credits","accountId":"acc_80ab950f-fcb0-4f18-9a6e-fccaa46515ea"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-1f2f41fc-1802-44e3-81a9-974ab9694d28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f2f41fc-1802-44e3-81a9-974ab9694d28
Content-Type: application/json

--- request body ---
{"handle":"qa-ec7aba0e347c","password":"****"}

--- response: 200 in 21 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f2f41fc-1802-44e3-81a9-974ab9694d28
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0091df67-610e-4a25-abc6-853cfe6cbc9c"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b3b8b9c7-e494-42bb-a3d8-e9b0ef97997a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3b8b9c7-e494-42bb-a3d8-e9b0ef97997a
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b3b8b9c7-e494-42bb-a3d8-e9b0ef97997a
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
correlation: qa-b8425edb-3f74-4569-83aa-c3ec77dbebde

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8425edb-3f74-4569-83aa-c3ec77dbebde
Content-Type: application/json

--- request body ---
{"handle":"qa-ec7aba0e347c","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b8425edb-3f74-4569-83aa-c3ec77dbebde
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b8425edb-3f74-4569-83aa-c3ec77dbebde"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8bb09dce-ae3f-420d-9073-93c583986f21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bb09dce-ae3f-420d-9073-93c583986f21
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8bb09dce-ae3f-420d-9073-93c583986f21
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
correlation: qa-41127f48-0547-4256-82b4-047bf5d529a0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-41127f48-0547-4256-82b4-047bf5d529a0
Content-Type: application/json

--- request body ---
{"handle":"qa-921c6a6aae2c","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 25 Dec 2026 09:11:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-41127f48-0547-4256-82b4-047bf5d529a0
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-41127f48-0547-4256-82b4-047bf5d529a0"}
```
