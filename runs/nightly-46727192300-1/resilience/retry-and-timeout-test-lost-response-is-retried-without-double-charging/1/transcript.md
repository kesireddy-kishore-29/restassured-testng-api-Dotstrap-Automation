# Transcript: A lost response is retried with the same key and the purchase is charged once

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.RetryAndTimeoutTest#lostResponseIsRetriedWithoutDoubleCharging` |
| Features | FEAT-RES-01, FEAT-IDEMP-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 7 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 9 | `qa-5ca707ba-efd0-4a0d-be62-d0b41d88d077` |
| 2 | `POST /v1/auth/token` | 200 | 22 | `qa-35fff60c-0ae4-43ef-bca8-7f785008357f` |
| 3 | `POST /v1/credits/purchases` | 503 | 9 | `qa-03ab03ed-0cd1-423c-a79f-7fbd53c6a651` |
| 4 | `POST /v1/credits/purchases` | 200 | 10 | `qa-0372558e-e278-4bfb-8eb5-38bf200a1fee` |
| 5 | `GET /v1/credits/ledger` | 200 | 17 | `qa-4e0b7011-5c83-4f4d-aef3-5bff852443c1` |
| 6 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-10477a86-ccce-413c-815b-ec1f3eae77d9` |
| 7 | `POST /v1/auth/token` | 401 | 4 | `qa-0ce16bd5-d4da-4ad1-99a9-9539b1adc5f8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5ca707ba-efd0-4a0d-be62-d0b41d88d077

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ca707ba-efd0-4a0d-be62-d0b41d88d077
Content-Type: application/json

--- request body ---
{"handle":"qa-4d471d253e8a","displayName":"QA 4d471d253e8a","password":"****","region":"eu"}

--- response: 201 in 9 ms ---
Date: Tue, 01 Dec 2026 19:31:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ca707ba-efd0-4a0d-be62-d0b41d88d077
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 10
Location: /v1/accounts/qa-4d471d253e8a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a5773dfe-f66d-4b75-8438-2c7474a3c4b9","handle":"qa-4d471d253e8a","displayName":"QA 4d471d253e8a","region":"eu","role":"user","createdAt":"2026-12-01T19:31:28.163918688Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-35fff60c-0ae4-43ef-bca8-7f785008357f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35fff60c-0ae4-43ef-bca8-7f785008357f
Content-Type: application/json

--- request body ---
{"handle":"qa-4d471d253e8a","password":"****"}

--- response: 200 in 22 ms ---
Date: Tue, 01 Dec 2026 19:31:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-35fff60c-0ae4-43ef-bca8-7f785008357f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a5773dfe-f66d-4b75-8438-2c7474a3c4b9"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-03ab03ed-0cd1-423c-a79f-7fbd53c6a651

--- request headers ---
Accept: application/json
X-Fault-Key: 0294dab6-3e1a-4d90-9d54-3e8ab0f59987
X-Fault: drop-response
Idempotency-Key: qa-81d08cd9ad094d0385f02ca52feff8b4
X-Correlation-Id: qa-03ab03ed-0cd1-423c-a79f-7fbd53c6a651
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 9 ms ---
Date: Tue, 01 Dec 2026 19:31:28 GMT
Content-Type: application/problem+json;charset=utf-8
X-Correlation-Id: qa-03ab03ed-0cd1-423c-a79f-7fbd53c6a651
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
Location: /v1/credits/purchases/pur_6a516050-ff16-411b-a921-ce225f2b2377
Retry-After: 1
Content-Length: 285

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected: the request completed but the response was lost.","instance":"/v1/credits/purchases","correlationId":"qa-03ab03ed-0cd1-423c-a79f-7fbd53c6a651"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-0372558e-e278-4bfb-8eb5-38bf200a1fee

--- request headers ---
Accept: application/json
X-Fault-Key: 0294dab6-3e1a-4d90-9d54-3e8ab0f59987
X-Fault: drop-response
Idempotency-Key: qa-81d08cd9ad094d0385f02ca52feff8b4
X-Correlation-Id: qa-0372558e-e278-4bfb-8eb5-38bf200a1fee
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 10 ms ---
Date: Tue, 01 Dec 2026 19:31:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-0372558e-e278-4bfb-8eb5-38bf200a1fee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
Location: /v1/credits/purchases/pur_6a516050-ff16-411b-a921-ce225f2b2377
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_6a516050-ff16-411b-a921-ce225f2b2377","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-01T19:31:28.205016838Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-4e0b7011-5c83-4f4d-aef3-5bff852443c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e0b7011-5c83-4f4d-aef3-5bff852443c1
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Tue, 01 Dec 2026 19:31:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e0b7011-5c83-4f4d-aef3-5bff852443c1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 9
X-Served-Region: eu
Content-Length: 398

{"items":[{"id":"led_b2fb3d3b-ba92-4894-98ea-71eaca06bb59","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-01T19:31:28.163930315Z"},{"id":"led_7f3c5f8b-4015-42bd-bec0-e3508ed34eb0","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_6a516050-ff16-411b-a921-ce225f2b2377","createdAt":"2026-12-01T19:31:28.205016838Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-10477a86-ccce-413c-815b-ec1f3eae77d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10477a86-ccce-413c-815b-ec1f3eae77d9
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 01 Dec 2026 19:31:29 GMT
Content-Type: text/plain
X-Correlation-Id: qa-10477a86-ccce-413c-815b-ec1f3eae77d9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 9
X-Served-Region: eu
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-0ce16bd5-d4da-4ad1-99a9-9539b1adc5f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ce16bd5-d4da-4ad1-99a9-9539b1adc5f8
Content-Type: application/json

--- request body ---
{"handle":"qa-4d471d253e8a","password":"****"}

--- response: 401 in 4 ms ---
Date: Tue, 01 Dec 2026 19:31:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0ce16bd5-d4da-4ad1-99a9-9539b1adc5f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0ce16bd5-d4da-4ad1-99a9-9539b1adc5f8"}
```
