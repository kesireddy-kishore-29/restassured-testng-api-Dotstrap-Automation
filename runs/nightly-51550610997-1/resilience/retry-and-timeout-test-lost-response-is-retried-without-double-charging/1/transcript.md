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
| 1 | `POST /v1/accounts` | 201 | 372 | `qa-a8732115-8b11-4927-867e-ae74080545fe` |
| 2 | `POST /v1/auth/token` | 200 | 76 | `qa-33ec0ad8-4a37-41b6-a828-0060d96a23bc` |
| 3 | `POST /v1/credits/purchases` | 503 | 69 | `qa-d9d989a2-7750-4f82-9e93-c8130a1c3637` |
| 4 | `POST /v1/credits/purchases` | 200 | 10 | `qa-6175d237-2306-4544-842a-44b391d3a5fc` |
| 5 | `GET /v1/credits/ledger` | 200 | 29 | `qa-2fd5021c-a69e-4d09-8e4a-bf027cf0347d` |
| 6 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-e7076e7c-ae9f-4e33-8542-2c444e5eee27` |
| 7 | `POST /v1/auth/token` | 401 | 3 | `qa-40a4ee00-9f02-4d2c-9fd3-23bb5200a83f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a8732115-8b11-4927-867e-ae74080545fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8732115-8b11-4927-867e-ae74080545fe
Content-Type: application/json

--- request body ---
{"handle":"qa-18fbadc9c3d3","displayName":"QA 18fbadc9c3d3","password":"****","region":"eu"}

--- response: 201 in 372 ms ---
Date: Thu, 24 Dec 2026 08:59:09 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8732115-8b11-4927-867e-ae74080545fe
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
Location: /v1/accounts/qa-18fbadc9c3d3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1df040db-f313-40ed-a7f8-cc71a69f70dd","handle":"qa-18fbadc9c3d3","displayName":"QA 18fbadc9c3d3","region":"eu","role":"user","createdAt":"2026-12-24T08:59:09.981892598Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-33ec0ad8-4a37-41b6-a828-0060d96a23bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33ec0ad8-4a37-41b6-a828-0060d96a23bc
Content-Type: application/json

--- request body ---
{"handle":"qa-18fbadc9c3d3","password":"****"}

--- response: 200 in 76 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-33ec0ad8-4a37-41b6-a828-0060d96a23bc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 588
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1df040db-f313-40ed-a7f8-cc71a69f70dd"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d9d989a2-7750-4f82-9e93-c8130a1c3637

--- request headers ---
Accept: application/json
X-Fault: drop-response
Idempotency-Key: qa-afaec7274e6640bd89fca6c188dbeaf1
X-Fault-Key: cd4e16f1-5c28-4b76-bf3b-1b4074fc9b37
X-Correlation-Id: qa-d9d989a2-7750-4f82-9e93-c8130a1c3637
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 69 ms ---
Date: Thu, 24 Dec 2026 08:59:10 GMT
Content-Type: application/problem+json;charset=utf-8
X-Correlation-Id: qa-d9d989a2-7750-4f82-9e93-c8130a1c3637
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
Location: /v1/credits/purchases/pur_058325e2-ee53-470c-9cd8-2b1206006fbd
Retry-After: 1
Content-Length: 285

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected: the request completed but the response was lost.","instance":"/v1/credits/purchases","correlationId":"qa-d9d989a2-7750-4f82-9e93-c8130a1c3637"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6175d237-2306-4544-842a-44b391d3a5fc

--- request headers ---
Accept: application/json
X-Fault: drop-response
Idempotency-Key: qa-afaec7274e6640bd89fca6c188dbeaf1
X-Fault-Key: cd4e16f1-5c28-4b76-bf3b-1b4074fc9b37
X-Correlation-Id: qa-6175d237-2306-4544-842a-44b391d3a5fc
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-6175d237-2306-4544-842a-44b391d3a5fc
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
Location: /v1/credits/purchases/pur_058325e2-ee53-470c-9cd8-2b1206006fbd
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_058325e2-ee53-470c-9cd8-2b1206006fbd","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-24T08:59:10.476833363Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-2fd5021c-a69e-4d09-8e4a-bf027cf0347d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fd5021c-a69e-4d09-8e4a-bf027cf0347d
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Thu, 24 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-2fd5021c-a69e-4d09-8e4a-bf027cf0347d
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

{"items":[{"id":"led_22106aff-98ff-4f9a-914d-d40f6b256d4d","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-24T08:59:09.981914817Z"},{"id":"led_0a5e8e30-208e-4ba2-bc1e-1ab72a976002","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_058325e2-ee53-470c-9cd8-2b1206006fbd","createdAt":"2026-12-24T08:59:10.476833363Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e7076e7c-ae9f-4e33-8542-2c444e5eee27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7076e7c-ae9f-4e33-8542-2c444e5eee27
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Thu, 24 Dec 2026 08:59:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e7076e7c-ae9f-4e33-8542-2c444e5eee27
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
correlation: qa-40a4ee00-9f02-4d2c-9fd3-23bb5200a83f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40a4ee00-9f02-4d2c-9fd3-23bb5200a83f
Content-Type: application/json

--- request body ---
{"handle":"qa-18fbadc9c3d3","password":"****"}

--- response: 401 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-40a4ee00-9f02-4d2c-9fd3-23bb5200a83f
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-40a4ee00-9f02-4d2c-9fd3-23bb5200a83f"}
```
