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
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-7c36cc5e-cd51-49a5-8f01-a711f0f28e10` |
| 2 | `POST /v1/auth/token` | 200 | 20 | `qa-5a76510e-4878-4336-8bc7-7a1d2af96541` |
| 3 | `POST /v1/credits/purchases` | 503 | 15 | `qa-5793ab13-5b83-4c43-a238-7e0e792ea439` |
| 4 | `POST /v1/credits/purchases` | 200 | 9 | `qa-88a44a3f-7f96-4abe-9bdf-dbd5a779ad32` |
| 5 | `GET /v1/credits/ledger` | 200 | 19 | `qa-62b6e6c3-205b-40d8-9ff8-7145e8c0e694` |
| 6 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-e58a7aba-d290-4748-a893-778957322388` |
| 7 | `POST /v1/auth/token` | 401 | 5 | `qa-e0de4571-c658-43c5-8f2c-d827e18440ab` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7c36cc5e-cd51-49a5-8f01-a711f0f28e10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c36cc5e-cd51-49a5-8f01-a711f0f28e10
Content-Type: application/json

--- request body ---
{"handle":"qa-f615d9961784","displayName":"QA f615d9961784","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c36cc5e-cd51-49a5-8f01-a711f0f28e10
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
Location: /v1/accounts/qa-f615d9961784
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b0c879fa-45ff-4d18-a0c7-70ce9561cc93","handle":"qa-f615d9961784","displayName":"QA f615d9961784","region":"eu","role":"user","createdAt":"2026-12-06T10:32:54.642089701Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-5a76510e-4878-4336-8bc7-7a1d2af96541

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a76510e-4878-4336-8bc7-7a1d2af96541
Content-Type: application/json

--- request body ---
{"handle":"qa-f615d9961784","password":"****"}

--- response: 200 in 20 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a76510e-4878-4336-8bc7-7a1d2af96541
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b0c879fa-45ff-4d18-a0c7-70ce9561cc93"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-5793ab13-5b83-4c43-a238-7e0e792ea439

--- request headers ---
Accept: application/json
X-Fault: drop-response
Idempotency-Key: qa-92c27b4506764235ac9d3da9a642bf77
X-Fault-Key: 87570ff6-3cc3-4960-bdbb-e69e32fcebf6
X-Correlation-Id: qa-5793ab13-5b83-4c43-a238-7e0e792ea439
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 15 ms ---
Date: Sun, 06 Dec 2026 10:32:54 GMT
Content-Type: application/problem+json;charset=utf-8
X-Correlation-Id: qa-5793ab13-5b83-4c43-a238-7e0e792ea439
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
Location: /v1/credits/purchases/pur_70cd76dd-7ec6-4318-b0a1-7466330baedb
Retry-After: 1
Content-Length: 285

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected: the request completed but the response was lost.","instance":"/v1/credits/purchases","correlationId":"qa-5793ab13-5b83-4c43-a238-7e0e792ea439"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-88a44a3f-7f96-4abe-9bdf-dbd5a779ad32

--- request headers ---
Accept: application/json
X-Fault: drop-response
Idempotency-Key: qa-92c27b4506764235ac9d3da9a642bf77
X-Fault-Key: 87570ff6-3cc3-4960-bdbb-e69e32fcebf6
X-Correlation-Id: qa-88a44a3f-7f96-4abe-9bdf-dbd5a779ad32
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 9 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-88a44a3f-7f96-4abe-9bdf-dbd5a779ad32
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
Location: /v1/credits/purchases/pur_70cd76dd-7ec6-4318-b0a1-7466330baedb
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_70cd76dd-7ec6-4318-b0a1-7466330baedb","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-06T10:32:54.742802450Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-62b6e6c3-205b-40d8-9ff8-7145e8c0e694

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-62b6e6c3-205b-40d8-9ff8-7145e8c0e694
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-62b6e6c3-205b-40d8-9ff8-7145e8c0e694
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

{"items":[{"id":"led_6957bcf9-41cf-4929-8689-9c70bdfba85b","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-06T10:32:54.642096871Z"},{"id":"led_fa26a1f5-ba4b-4154-93b8-c573ff2bb5ea","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_70cd76dd-7ec6-4318-b0a1-7466330baedb","createdAt":"2026-12-06T10:32:54.742802450Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e58a7aba-d290-4748-a893-778957322388

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e58a7aba-d290-4748-a893-778957322388
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e58a7aba-d290-4748-a893-778957322388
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
correlation: qa-e0de4571-c658-43c5-8f2c-d827e18440ab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0de4571-c658-43c5-8f2c-d827e18440ab
Content-Type: application/json

--- request body ---
{"handle":"qa-f615d9961784","password":"****"}

--- response: 401 in 5 ms ---
Date: Sun, 06 Dec 2026 10:32:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e0de4571-c658-43c5-8f2c-d827e18440ab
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e0de4571-c658-43c5-8f2c-d827e18440ab"}
```
