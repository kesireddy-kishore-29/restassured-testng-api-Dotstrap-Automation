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
| 1 | `POST /v1/accounts` | 201 | 11 | `qa-13f0a1ad-e0fe-49d6-a1ff-73a08bb20fb3` |
| 2 | `POST /v1/accounts` | 201 | 21 | `qa-ea146efe-4b6e-45dc-a095-300d3fdbd36a` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-38af0b66-b499-4a52-bf36-fed0e6f838c0` |
| 4 | `POST /v1/credits/purchases` | 201 | 9 | `qa-58cbed5a-d748-4507-8862-669cacca2bf8` |
| 5 | `POST /v1/credits/purchases` | 201 | 23 | `qa-41d5e208-dd10-4b3f-8354-940ff177c17d` |
| 6 | `POST /v1/conversations` | 201 | 25 | `qa-1b1ba313-0604-4651-80a5-56553e8f6473` |
| 7 | `GET /v1/credits/ledger` | 200 | 30 | `qa-b41186ac-b29c-4eca-b843-f158cf471508` |
| 8 | `GET /v1/credits/balance` | 200 | 14 | `qa-90a0bed8-9cd5-40e8-849f-b513ffa811ce` |
| 9 | `POST /v1/auth/token` | 200 | 14 | `qa-eb3c6064-54f9-4fec-83c0-5a42d1240978` |
| 10 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-69440767-413c-40e9-8662-b598d6e10d4e` |
| 11 | `POST /v1/auth/token` | 401 | 5 | `qa-fa6fcd65-e80c-4420-bac2-2c78f5601752` |
| 12 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-79cb853d-286a-4d85-aae3-6c93bef0de93` |
| 13 | `POST /v1/auth/token` | 401 | 4 | `qa-0f19a646-2920-4102-ba82-80177448412d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-13f0a1ad-e0fe-49d6-a1ff-73a08bb20fb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13f0a1ad-e0fe-49d6-a1ff-73a08bb20fb3
Content-Type: application/json

--- request body ---
{"handle":"qa-c796f97690c7","displayName":"QA c796f97690c7","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-13f0a1ad-e0fe-49d6-a1ff-73a08bb20fb3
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
Location: /v1/accounts/qa-c796f97690c7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_aa5a40f4-e888-4da8-94e1-af673f08508c","handle":"qa-c796f97690c7","displayName":"QA c796f97690c7","region":"eu","role":"user","createdAt":"2026-12-04T03:19:43.870904390Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ea146efe-4b6e-45dc-a095-300d3fdbd36a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea146efe-4b6e-45dc-a095-300d3fdbd36a
Content-Type: application/json

--- request body ---
{"handle":"qa-15ded0b8f1a1","displayName":"QA 15ded0b8f1a1","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea146efe-4b6e-45dc-a095-300d3fdbd36a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 10
Location: /v1/accounts/qa-15ded0b8f1a1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_828ee110-2b37-4c38-b9d7-fa1877264209","handle":"qa-15ded0b8f1a1","displayName":"QA 15ded0b8f1a1","region":"eu","role":"user","createdAt":"2026-12-04T03:19:43.901091761Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-38af0b66-b499-4a52-bf36-fed0e6f838c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38af0b66-b499-4a52-bf36-fed0e6f838c0
Content-Type: application/json

--- request body ---
{"handle":"qa-c796f97690c7","password":"****"}

--- response: 200 in 39 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-38af0b66-b499-4a52-bf36-fed0e6f838c0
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_aa5a40f4-e888-4da8-94e1-af673f08508c"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-58cbed5a-d748-4507-8862-669cacca2bf8

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e8f0f3730afa4ca5921a03e5d0d9da9e
X-Correlation-Id: qa-58cbed5a-d748-4507-8862-669cacca2bf8
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 9 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-58cbed5a-d748-4507-8862-669cacca2bf8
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
Location: /v1/credits/purchases/pur_2b0351dc-19ab-4fa3-9eca-50f3b7e05906
Content-Length: 144

{"id":"pur_2b0351dc-19ab-4fa3-9eca-50f3b7e05906","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-04T03:19:43.972420359Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-41d5e208-dd10-4b3f-8354-940ff177c17d

--- request headers ---
Accept: application/json
Idempotency-Key: qa-150c64b0cfca490a8b33220c6a1d25a7
X-Correlation-Id: qa-41d5e208-dd10-4b3f-8354-940ff177c17d
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 201 in 23 ms ---
Date: Fri, 04 Dec 2026 03:19:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-41d5e208-dd10-4b3f-8354-940ff177c17d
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
Location: /v1/credits/purchases/pur_6ae4489b-4651-49da-a24d-ed13ce18e5a3
Content-Length: 144

{"id":"pur_6ae4489b-4651-49da-a24d-ed13ce18e5a3","packId":"pack-50","credits":50,"balanceAfter":65,"createdAt":"2026-12-04T03:19:43.999498355Z"}
```

## 6. POST /v1/conversations

```text
#6 POST http://localhost:7070/v1/conversations
correlation: qa-1b1ba313-0604-4651-80a5-56553e8f6473

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b1ba313-0604-4651-80a5-56553e8f6473
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-15ded0b8f1a1","subject":"Paid message","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b1ba313-0604-4651-80a5-56553e8f6473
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
Location: /v1/conversations/cnv_f14098d7-1d1c-444c-9f14-47546c8d9fc3
X-Data-Region: eu
Content-Length: 235

{"id":"cnv_f14098d7-1d1c-444c-9f14-47546c8d9fc3","subject":"Paid message","status":"open","region":"eu","participants":["qa-c796f97690c7","qa-15ded0b8f1a1"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:44.037451935Z"}
```

## 7. GET /v1/credits/ledger

```text
#7 GET http://localhost:7070/v1/credits/ledger
correlation: qa-b41186ac-b29c-4eca-b843-f158cf471508

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b41186ac-b29c-4eca-b843-f158cf471508
Content-Type: application/json

--- response: 200 in 30 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-b41186ac-b29c-4eca-b843-f158cf471508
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

{"items":[{"id":"led_3d37cd7b-251c-4e52-b12f-56aaed0dc0c7","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-04T03:19:43.870917209Z"},{"id":"led_76e54eea-2ed9-4006-8bcc-9d8251f98c7b","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_2b0351dc-19ab-4fa3-9eca-50f3b7e05906","createdAt":"2026-12-04T03:19:43.972420359Z"},{"id":"led_8909d508-d4eb-40b5-9085-f8923bbbf943","type":"purchase","amount":50,"balanceAfter":65,"reference":"pur_6ae4489b-4651-49da-a24d-ed13ce18e5a3","createdAt":"2026-12-04T03:19:43.999498355Z"},{"id":"led_d61e81be-32aa-4147-bd19-c5c832f81e19","type":"spend","amount":-1,"balanceAfter":64,"reference":"cnv_f14098d7-1d1c-444c-9f14-47546c8d9fc3","createdAt":"2026-12-04T03:19:44.037418936Z"}],"total":4,"balance":64}
```

## 8. GET /v1/credits/balance

```text
#8 GET http://localhost:7070/v1/credits/balance
correlation: qa-90a0bed8-9cd5-40e8-849f-b513ffa811ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90a0bed8-9cd5-40e8-849f-b513ffa811ce
Content-Type: application/json

--- response: 200 in 14 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-90a0bed8-9cd5-40e8-849f-b513ffa811ce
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

{"balance":64,"currency":"credits","accountId":"acc_aa5a40f4-e888-4da8-94e1-af673f08508c"}
```

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-eb3c6064-54f9-4fec-83c0-5a42d1240978

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eb3c6064-54f9-4fec-83c0-5a42d1240978
Content-Type: application/json

--- request body ---
{"handle":"qa-15ded0b8f1a1","password":"****"}

--- response: 200 in 14 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-eb3c6064-54f9-4fec-83c0-5a42d1240978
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_828ee110-2b37-4c38-b9d7-fa1877264209"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-69440767-413c-40e9-8662-b598d6e10d4e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69440767-413c-40e9-8662-b598d6e10d4e
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-69440767-413c-40e9-8662-b598d6e10d4e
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
correlation: qa-fa6fcd65-e80c-4420-bac2-2c78f5601752

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa6fcd65-e80c-4420-bac2-2c78f5601752
Content-Type: application/json

--- request body ---
{"handle":"qa-15ded0b8f1a1","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fa6fcd65-e80c-4420-bac2-2c78f5601752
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fa6fcd65-e80c-4420-bac2-2c78f5601752"}
```

## 12. DELETE /v1/accounts/me

```text
#12 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-79cb853d-286a-4d85-aae3-6c93bef0de93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79cb853d-286a-4d85-aae3-6c93bef0de93
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: text/plain
X-Correlation-Id: qa-79cb853d-286a-4d85-aae3-6c93bef0de93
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
correlation: qa-0f19a646-2920-4102-ba82-80177448412d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f19a646-2920-4102-ba82-80177448412d
Content-Type: application/json

--- request body ---
{"handle":"qa-c796f97690c7","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 04 Dec 2026 03:19:44 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0f19a646-2920-4102-ba82-80177448412d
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0f19a646-2920-4102-ba82-80177448412d"}
```
