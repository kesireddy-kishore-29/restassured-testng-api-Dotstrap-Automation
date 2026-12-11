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
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-ff2f3e01-f818-4094-86ef-2eed1591c023` |
| 2 | `POST /v1/auth/token` | 200 | 9 | `qa-b32f5649-b215-4c03-95b4-ffb185705eef` |
| 3 | `POST /v1/credits/purchases` | 503 | 25 | `qa-8c1b2167-e1e4-4e9a-b996-0e920408fc39` |
| 4 | `POST /v1/credits/purchases` | 200 | 9 | `qa-b8784482-497a-40f9-9285-2e1c97d2aa42` |
| 5 | `GET /v1/credits/ledger` | 200 | 11 | `qa-5170ce80-a7c3-40c4-8c31-608506a67ef4` |
| 6 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-1069eef4-d959-4326-8585-65b070fb03d5` |
| 7 | `POST /v1/auth/token` | 401 | 6 | `qa-afbdd914-454b-4efe-983d-73a9163561e1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ff2f3e01-f818-4094-86ef-2eed1591c023

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff2f3e01-f818-4094-86ef-2eed1591c023
Content-Type: application/json

--- request body ---
{"handle":"qa-9e2ff4327f87","displayName":"QA 9e2ff4327f87","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff2f3e01-f818-4094-86ef-2eed1591c023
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
Location: /v1/accounts/qa-9e2ff4327f87
X-Served-Region: eu
Content-Length: 181

{"id":"acc_df273ba8-3531-4f17-b27c-245ed0bfbcce","handle":"qa-9e2ff4327f87","displayName":"QA 9e2ff4327f87","region":"eu","role":"user","createdAt":"2026-12-05T10:53:42.658102791Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-b32f5649-b215-4c03-95b4-ffb185705eef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b32f5649-b215-4c03-95b4-ffb185705eef
Content-Type: application/json

--- request body ---
{"handle":"qa-9e2ff4327f87","password":"****"}

--- response: 200 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-b32f5649-b215-4c03-95b4-ffb185705eef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_df273ba8-3531-4f17-b27c-245ed0bfbcce"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-8c1b2167-e1e4-4e9a-b996-0e920408fc39

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e508f0b4144845fa84bf2eb34297a361
X-Fault-Key: de231738-ef84-4e5d-8041-85abed0a1d2d
X-Fault: drop-response
X-Correlation-Id: qa-8c1b2167-e1e4-4e9a-b996-0e920408fc39
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 25 ms ---
Date: Sat, 05 Dec 2026 10:53:42 GMT
Content-Type: application/problem+json;charset=utf-8
X-Correlation-Id: qa-8c1b2167-e1e4-4e9a-b996-0e920408fc39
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
Location: /v1/credits/purchases/pur_6bf1f441-506f-4080-a85c-a234b692cdc9
Retry-After: 1
Content-Length: 285

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected: the request completed but the response was lost.","instance":"/v1/credits/purchases","correlationId":"qa-8c1b2167-e1e4-4e9a-b996-0e920408fc39"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b8784482-497a-40f9-9285-2e1c97d2aa42

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e508f0b4144845fa84bf2eb34297a361
X-Fault-Key: de231738-ef84-4e5d-8041-85abed0a1d2d
X-Fault: drop-response
X-Correlation-Id: qa-b8784482-497a-40f9-9285-2e1c97d2aa42
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-b8784482-497a-40f9-9285-2e1c97d2aa42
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
Location: /v1/credits/purchases/pur_6bf1f441-506f-4080-a85c-a234b692cdc9
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_6bf1f441-506f-4080-a85c-a234b692cdc9","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-05T10:53:42.704049242Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-5170ce80-a7c3-40c4-8c31-608506a67ef4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5170ce80-a7c3-40c4-8c31-608506a67ef4
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-5170ce80-a7c3-40c4-8c31-608506a67ef4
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

{"items":[{"id":"led_c1c4344b-1c59-4e4c-8c62-5e2061002c08","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-05T10:53:42.658119306Z"},{"id":"led_7c156551-3684-4c76-a32d-243550d19853","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_6bf1f441-506f-4080-a85c-a234b692cdc9","createdAt":"2026-12-05T10:53:42.704049242Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1069eef4-d959-4326-8585-65b070fb03d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1069eef4-d959-4326-8585-65b070fb03d5
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 05 Dec 2026 10:53:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1069eef4-d959-4326-8585-65b070fb03d5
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
correlation: qa-afbdd914-454b-4efe-983d-73a9163561e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afbdd914-454b-4efe-983d-73a9163561e1
Content-Type: application/json

--- request body ---
{"handle":"qa-9e2ff4327f87","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-afbdd914-454b-4efe-983d-73a9163561e1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-afbdd914-454b-4efe-983d-73a9163561e1"}
```
