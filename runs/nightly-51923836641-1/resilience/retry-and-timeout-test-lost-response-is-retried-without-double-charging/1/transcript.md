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
| 1 | `POST /v1/accounts` | 201 | 335 | `qa-d0495908-ee31-4f51-a334-8debc2920bd4` |
| 2 | `POST /v1/auth/token` | 200 | 73 | `qa-bc3a9ce9-7a05-4512-b8d8-6e20d0b429e7` |
| 3 | `POST /v1/credits/purchases` | 503 | 63 | `qa-75c28f87-b940-45f3-9562-0bf5e3d090d4` |
| 4 | `POST /v1/credits/purchases` | 200 | 7 | `qa-c1b21728-6459-4b27-850f-575483869c12` |
| 5 | `GET /v1/credits/ledger` | 200 | 18 | `qa-d6869943-4161-41a5-ad16-fd3fe2686410` |
| 6 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-13d9a0e6-a792-460c-bfe9-64fb5cdf51ea` |
| 7 | `POST /v1/auth/token` | 401 | 3 | `qa-5a286a90-aa5b-4012-92f0-e5ec9ee4b41f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d0495908-ee31-4f51-a334-8debc2920bd4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0495908-ee31-4f51-a334-8debc2920bd4
Content-Type: application/json

--- request body ---
{"handle":"qa-61362a53c4f5","displayName":"QA 61362a53c4f5","password":"****","region":"eu"}

--- response: 201 in 335 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0495908-ee31-4f51-a334-8debc2920bd4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-61362a53c4f5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d3c19817-2420-451b-a66e-d463bfbb00e8","handle":"qa-61362a53c4f5","displayName":"QA 61362a53c4f5","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.087603253Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-bc3a9ce9-7a05-4512-b8d8-6e20d0b429e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc3a9ce9-7a05-4512-b8d8-6e20d0b429e7
Content-Type: application/json

--- request body ---
{"handle":"qa-61362a53c4f5","password":"****"}

--- response: 200 in 73 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc3a9ce9-7a05-4512-b8d8-6e20d0b429e7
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d3c19817-2420-451b-a66e-d463bfbb00e8"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-75c28f87-b940-45f3-9562-0bf5e3d090d4

--- request headers ---
Accept: application/json
X-Fault: drop-response
Idempotency-Key: qa-02da3d874bfb416a84b0eeb00b548040
X-Fault-Key: 6fbb3752-fda1-426a-b86c-2d0156ac35b8
X-Correlation-Id: qa-75c28f87-b940-45f3-9562-0bf5e3d090d4
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 63 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json;charset=utf-8
X-Correlation-Id: qa-75c28f87-b940-45f3-9562-0bf5e3d090d4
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
Location: /v1/credits/purchases/pur_d930c6b6-1a5b-45ca-a86d-0c05ef71a9f5
Retry-After: 1
Content-Length: 285

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected: the request completed but the response was lost.","instance":"/v1/credits/purchases","correlationId":"qa-75c28f87-b940-45f3-9562-0bf5e3d090d4"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c1b21728-6459-4b27-850f-575483869c12

--- request headers ---
Accept: application/json
X-Fault: drop-response
Idempotency-Key: qa-02da3d874bfb416a84b0eeb00b548040
X-Fault-Key: 6fbb3752-fda1-426a-b86c-2d0156ac35b8
X-Correlation-Id: qa-c1b21728-6459-4b27-850f-575483869c12
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-c1b21728-6459-4b27-850f-575483869c12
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
Location: /v1/credits/purchases/pur_d930c6b6-1a5b-45ca-a86d-0c05ef71a9f5
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_d930c6b6-1a5b-45ca-a86d-0c05ef71a9f5","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-26T08:47:55.608303692Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-d6869943-4161-41a5-ad16-fd3fe2686410

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6869943-4161-41a5-ad16-fd3fe2686410
Content-Type: application/json

--- response: 200 in 18 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6869943-4161-41a5-ad16-fd3fe2686410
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

{"items":[{"id":"led_bb5335fb-b4e3-4012-a505-60e3f9d7f383","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-26T08:47:55.087824904Z"},{"id":"led_889fdcf8-9861-44ea-9e9a-59973ebebb1f","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_d930c6b6-1a5b-45ca-a86d-0c05ef71a9f5","createdAt":"2026-12-26T08:47:55.608303692Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-13d9a0e6-a792-460c-bfe9-64fb5cdf51ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13d9a0e6-a792-460c-bfe9-64fb5cdf51ea
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-13d9a0e6-a792-460c-bfe9-64fb5cdf51ea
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
correlation: qa-5a286a90-aa5b-4012-92f0-e5ec9ee4b41f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a286a90-aa5b-4012-92f0-e5ec9ee4b41f
Content-Type: application/json

--- request body ---
{"handle":"qa-61362a53c4f5","password":"****"}

--- response: 401 in 3 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5a286a90-aa5b-4012-92f0-e5ec9ee4b41f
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5a286a90-aa5b-4012-92f0-e5ec9ee4b41f"}
```
