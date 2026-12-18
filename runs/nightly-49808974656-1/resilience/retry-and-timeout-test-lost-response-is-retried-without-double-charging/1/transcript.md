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
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-548ff1ca-be83-48c7-8a2f-4362e9f59292` |
| 2 | `POST /v1/auth/token` | 200 | 24 | `qa-0a18e820-c997-4212-9a36-6a1bd2aa6920` |
| 3 | `POST /v1/credits/purchases` | 503 | 10 | `qa-69d3150f-4142-4542-8f79-cd26b2f5b162` |
| 4 | `POST /v1/credits/purchases` | 200 | 10 | `qa-d53750ae-d943-44d0-a811-a1600589ee77` |
| 5 | `GET /v1/credits/ledger` | 200 | 21 | `qa-9f405e7f-19b5-43b9-a4cd-5c279289810f` |
| 6 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-650e8d8b-7c71-431c-9015-3297bfb82967` |
| 7 | `POST /v1/auth/token` | 401 | 8 | `qa-852f444c-5cac-432d-afb7-77a553c7bdb8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-548ff1ca-be83-48c7-8a2f-4362e9f59292

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-548ff1ca-be83-48c7-8a2f-4362e9f59292
Content-Type: application/json

--- request body ---
{"handle":"qa-347ef7d19201","displayName":"QA 347ef7d19201","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-548ff1ca-be83-48c7-8a2f-4362e9f59292
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Location: /v1/accounts/qa-347ef7d19201
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9593cd34-e105-49ba-8342-7af1568c5b89","handle":"qa-347ef7d19201","displayName":"QA 347ef7d19201","region":"eu","role":"user","createdAt":"2026-12-16T13:34:41.624138649Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-0a18e820-c997-4212-9a36-6a1bd2aa6920

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a18e820-c997-4212-9a36-6a1bd2aa6920
Content-Type: application/json

--- request body ---
{"handle":"qa-347ef7d19201","password":"****"}

--- response: 200 in 24 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a18e820-c997-4212-9a36-6a1bd2aa6920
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9593cd34-e105-49ba-8342-7af1568c5b89"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-69d3150f-4142-4542-8f79-cd26b2f5b162

--- request headers ---
Accept: application/json
X-Fault-Key: 47f3bd2e-8fcf-4e08-8bce-92793ae22ce7
X-Fault: drop-response
Idempotency-Key: qa-4321ea4eaa3449c78a8a00b1aa72ef80
X-Correlation-Id: qa-69d3150f-4142-4542-8f79-cd26b2f5b162
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 10 ms ---
Date: Wed, 16 Dec 2026 13:34:41 GMT
Content-Type: application/problem+json;charset=utf-8
X-Correlation-Id: qa-69d3150f-4142-4542-8f79-cd26b2f5b162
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
Location: /v1/credits/purchases/pur_224c3b06-842e-4ec8-a760-e12327eaccab
Retry-After: 1
Content-Length: 285

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected: the request completed but the response was lost.","instance":"/v1/credits/purchases","correlationId":"qa-69d3150f-4142-4542-8f79-cd26b2f5b162"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d53750ae-d943-44d0-a811-a1600589ee77

--- request headers ---
Accept: application/json
X-Fault-Key: 47f3bd2e-8fcf-4e08-8bce-92793ae22ce7
X-Fault: drop-response
Idempotency-Key: qa-4321ea4eaa3449c78a8a00b1aa72ef80
X-Correlation-Id: qa-d53750ae-d943-44d0-a811-a1600589ee77
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 10 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-d53750ae-d943-44d0-a811-a1600589ee77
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
Location: /v1/credits/purchases/pur_224c3b06-842e-4ec8-a760-e12327eaccab
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_224c3b06-842e-4ec8-a760-e12327eaccab","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-16T13:34:41.692245473Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-9f405e7f-19b5-43b9-a4cd-5c279289810f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f405e7f-19b5-43b9-a4cd-5c279289810f
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f405e7f-19b5-43b9-a4cd-5c279289810f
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

{"items":[{"id":"led_1bd3dddf-ebcf-4a33-a652-e53b289e2929","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-16T13:34:41.624148527Z"},{"id":"led_9871945f-f16c-40f8-b35b-e97cc42f72f0","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_224c3b06-842e-4ec8-a760-e12327eaccab","createdAt":"2026-12-16T13:34:41.692245473Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-650e8d8b-7c71-431c-9015-3297bfb82967

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-650e8d8b-7c71-431c-9015-3297bfb82967
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-650e8d8b-7c71-431c-9015-3297bfb82967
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
correlation: qa-852f444c-5cac-432d-afb7-77a553c7bdb8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-852f444c-5cac-432d-afb7-77a553c7bdb8
Content-Type: application/json

--- request body ---
{"handle":"qa-347ef7d19201","password":"****"}

--- response: 401 in 8 ms ---
Date: Wed, 16 Dec 2026 13:34:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-852f444c-5cac-432d-afb7-77a553c7bdb8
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-852f444c-5cac-432d-afb7-77a553c7bdb8"}
```
