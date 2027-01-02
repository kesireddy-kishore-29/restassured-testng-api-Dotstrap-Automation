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
| 1 | `POST /v1/accounts` | 201 | 375 | `qa-2eab9e9f-e067-4f02-8706-e0063c50ced3` |
| 2 | `POST /v1/auth/token` | 200 | 59 | `qa-ea4a1a9d-695b-4387-bc3b-8824ac13b94c` |
| 3 | `POST /v1/credits/purchases` | 503 | 87 | `qa-a6b8e9ce-e299-440b-9d0d-7746b30d13c2` |
| 4 | `POST /v1/credits/purchases` | 200 | 18 | `qa-7a3c4ae7-885e-4aac-b036-2bbfbf514cb5` |
| 5 | `GET /v1/credits/ledger` | 200 | 26 | `qa-b1bb1836-dd16-4078-8574-5a8fd7d08bdd` |
| 6 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-740728a9-da17-4d0c-b9c6-a9317775c015` |
| 7 | `POST /v1/auth/token` | 401 | 4 | `qa-b41b2298-adfe-4cb2-a26c-a6ff47aaccf5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2eab9e9f-e067-4f02-8706-e0063c50ced3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2eab9e9f-e067-4f02-8706-e0063c50ced3
Content-Type: application/json

--- request body ---
{"handle":"qa-ae4c4e334268","displayName":"QA ae4c4e334268","password":"****","region":"eu"}

--- response: 201 in 375 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-2eab9e9f-e067-4f02-8706-e0063c50ced3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-ae4c4e334268
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3076f73a-1eff-4abd-8f6f-dc476d5c8193","handle":"qa-ae4c4e334268","displayName":"QA ae4c4e334268","region":"eu","role":"user","createdAt":"2026-12-25T09:11:12.953749149Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ea4a1a9d-695b-4387-bc3b-8824ac13b94c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea4a1a9d-695b-4387-bc3b-8824ac13b94c
Content-Type: application/json

--- request body ---
{"handle":"qa-ae4c4e334268","password":"****"}

--- response: 200 in 59 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea4a1a9d-695b-4387-bc3b-8824ac13b94c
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3076f73a-1eff-4abd-8f6f-dc476d5c8193"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a6b8e9ce-e299-440b-9d0d-7746b30d13c2

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c6a99520d0174d9f83336ffa7ee5ae94
X-Fault-Key: 1a94ed98-3c2a-4d32-91a9-69880ca5df41
X-Fault: drop-response
X-Correlation-Id: qa-a6b8e9ce-e299-440b-9d0d-7746b30d13c2
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 87 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json;charset=utf-8
X-Correlation-Id: qa-a6b8e9ce-e299-440b-9d0d-7746b30d13c2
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
Location: /v1/credits/purchases/pur_1d27ea4d-0e9e-4dbc-8424-bbcf6093d65d
Retry-After: 1
Content-Length: 285

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected: the request completed but the response was lost.","instance":"/v1/credits/purchases","correlationId":"qa-a6b8e9ce-e299-440b-9d0d-7746b30d13c2"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-7a3c4ae7-885e-4aac-b036-2bbfbf514cb5

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c6a99520d0174d9f83336ffa7ee5ae94
X-Fault-Key: 1a94ed98-3c2a-4d32-91a9-69880ca5df41
X-Fault: drop-response
X-Correlation-Id: qa-7a3c4ae7-885e-4aac-b036-2bbfbf514cb5
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 18 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-7a3c4ae7-885e-4aac-b036-2bbfbf514cb5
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
Location: /v1/credits/purchases/pur_1d27ea4d-0e9e-4dbc-8424-bbcf6093d65d
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_1d27ea4d-0e9e-4dbc-8424-bbcf6093d65d","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-25T09:11:13.481003698Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-b1bb1836-dd16-4078-8574-5a8fd7d08bdd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1bb1836-dd16-4078-8574-5a8fd7d08bdd
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-b1bb1836-dd16-4078-8574-5a8fd7d08bdd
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

{"items":[{"id":"led_1c537b0c-274f-4cd8-b7a6-0c1b5d397374","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-25T09:11:12.953765401Z"},{"id":"led_f14a8bbb-b97c-4b1c-aaa9-e3b353f0a5d9","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_1d27ea4d-0e9e-4dbc-8424-bbcf6093d65d","createdAt":"2026-12-25T09:11:13.481003698Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-740728a9-da17-4d0c-b9c6-a9317775c015

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-740728a9-da17-4d0c-b9c6-a9317775c015
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-740728a9-da17-4d0c-b9c6-a9317775c015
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
correlation: qa-b41b2298-adfe-4cb2-a26c-a6ff47aaccf5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b41b2298-adfe-4cb2-a26c-a6ff47aaccf5
Content-Type: application/json

--- request body ---
{"handle":"qa-ae4c4e334268","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b41b2298-adfe-4cb2-a26c-a6ff47aaccf5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b41b2298-adfe-4cb2-a26c-a6ff47aaccf5"}
```
