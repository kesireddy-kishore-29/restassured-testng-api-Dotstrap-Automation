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
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-747c020c-d573-4961-97f1-cebf075a316c` |
| 2 | `POST /v1/auth/token` | 200 | 12 | `qa-8b2526a4-5a93-4fbc-b01f-4be1cdb03173` |
| 3 | `POST /v1/credits/purchases` | 503 | 13 | `qa-1dbb56fb-76eb-4eaa-b379-dd60f5567e0b` |
| 4 | `POST /v1/credits/purchases` | 200 | 11 | `qa-9f5991bd-c6cb-438f-b18a-815ddeb4f1a6` |
| 5 | `GET /v1/credits/ledger` | 200 | 20 | `qa-076a2e19-d43d-4941-9596-b7df966b84e3` |
| 6 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-870f6184-e8ab-441b-a678-67a50ce52e28` |
| 7 | `POST /v1/auth/token` | 401 | 8 | `qa-9526f79a-87eb-44a2-9a85-8c19129756da` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-747c020c-d573-4961-97f1-cebf075a316c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-747c020c-d573-4961-97f1-cebf075a316c
Content-Type: application/json

--- request body ---
{"handle":"qa-b1ebbaa5d6d7","displayName":"QA b1ebbaa5d6d7","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-747c020c-d573-4961-97f1-cebf075a316c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Location: /v1/accounts/qa-b1ebbaa5d6d7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_29d58aac-09ea-473f-96a5-6f03a5a9416e","handle":"qa-b1ebbaa5d6d7","displayName":"QA b1ebbaa5d6d7","region":"eu","role":"user","createdAt":"2026-12-14T17:40:33.455315553Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-8b2526a4-5a93-4fbc-b01f-4be1cdb03173

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b2526a4-5a93-4fbc-b01f-4be1cdb03173
Content-Type: application/json

--- request body ---
{"handle":"qa-b1ebbaa5d6d7","password":"****"}

--- response: 200 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b2526a4-5a93-4fbc-b01f-4be1cdb03173
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_29d58aac-09ea-473f-96a5-6f03a5a9416e"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-1dbb56fb-76eb-4eaa-b379-dd60f5567e0b

--- request headers ---
Accept: application/json
X-Fault-Key: e023b6d9-7faa-4b0d-87e2-a5b1eacd8260
Idempotency-Key: qa-3008da46e07e4cb99e2ff13e1f8f412f
X-Fault: drop-response
X-Correlation-Id: qa-1dbb56fb-76eb-4eaa-b379-dd60f5567e0b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/problem+json;charset=utf-8
X-Correlation-Id: qa-1dbb56fb-76eb-4eaa-b379-dd60f5567e0b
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
Location: /v1/credits/purchases/pur_d6fd079c-6c8a-47ce-a219-5cbfddc55239
Retry-After: 1
Content-Length: 285

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected: the request completed but the response was lost.","instance":"/v1/credits/purchases","correlationId":"qa-1dbb56fb-76eb-4eaa-b379-dd60f5567e0b"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9f5991bd-c6cb-438f-b18a-815ddeb4f1a6

--- request headers ---
Accept: application/json
X-Fault-Key: e023b6d9-7faa-4b0d-87e2-a5b1eacd8260
Idempotency-Key: qa-3008da46e07e4cb99e2ff13e1f8f412f
X-Fault: drop-response
X-Correlation-Id: qa-9f5991bd-c6cb-438f-b18a-815ddeb4f1a6
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f5991bd-c6cb-438f-b18a-815ddeb4f1a6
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
Location: /v1/credits/purchases/pur_d6fd079c-6c8a-47ce-a219-5cbfddc55239
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_d6fd079c-6c8a-47ce-a219-5cbfddc55239","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-14T17:40:33.509863947Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-076a2e19-d43d-4941-9596-b7df966b84e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-076a2e19-d43d-4941-9596-b7df966b84e3
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Mon, 14 Dec 2026 17:40:34 GMT
Content-Type: application/json
X-Correlation-Id: qa-076a2e19-d43d-4941-9596-b7df966b84e3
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

{"items":[{"id":"led_8477bee1-df52-4f1d-be75-0a946be4cc9d","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-14T17:40:33.455323094Z"},{"id":"led_8cf94b02-8219-49a3-8a80-e4928b7c91ac","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_d6fd079c-6c8a-47ce-a219-5cbfddc55239","createdAt":"2026-12-14T17:40:33.509863947Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-870f6184-e8ab-441b-a678-67a50ce52e28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-870f6184-e8ab-441b-a678-67a50ce52e28
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Mon, 14 Dec 2026 17:40:34 GMT
Content-Type: text/plain
X-Correlation-Id: qa-870f6184-e8ab-441b-a678-67a50ce52e28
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
correlation: qa-9526f79a-87eb-44a2-9a85-8c19129756da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9526f79a-87eb-44a2-9a85-8c19129756da
Content-Type: application/json

--- request body ---
{"handle":"qa-b1ebbaa5d6d7","password":"****"}

--- response: 401 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:34 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9526f79a-87eb-44a2-9a85-8c19129756da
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9526f79a-87eb-44a2-9a85-8c19129756da"}
```
