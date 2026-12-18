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
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-c0314c67-4862-460b-997c-1e84aa8bf04d` |
| 2 | `POST /v1/auth/token` | 200 | 17 | `qa-da6ad3b0-aea1-45f1-9f5b-4aea95021819` |
| 3 | `POST /v1/credits/purchases` | 503 | 11 | `qa-7e132666-be20-4237-914b-0d9a1ac5cd01` |
| 4 | `POST /v1/credits/purchases` | 200 | 12 | `qa-b495f9bd-1e66-4206-a16e-ff3002194c51` |
| 5 | `GET /v1/credits/ledger` | 200 | 19 | `qa-3701eb41-8a83-4050-b455-cfe234684cc4` |
| 6 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-9a40410d-927a-4718-8a09-5fbd4c36229c` |
| 7 | `POST /v1/auth/token` | 401 | 4 | `qa-5bf48399-be9f-450b-92fe-884d677852f4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c0314c67-4862-460b-997c-1e84aa8bf04d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0314c67-4862-460b-997c-1e84aa8bf04d
Content-Type: application/json

--- request body ---
{"handle":"qa-33373a669170","displayName":"QA 33373a669170","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-c0314c67-4862-460b-997c-1e84aa8bf04d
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
Location: /v1/accounts/qa-33373a669170
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f01f5a63-9248-4581-8aba-c7668a4983bd","handle":"qa-33373a669170","displayName":"QA 33373a669170","region":"eu","role":"user","createdAt":"2026-12-12T17:00:00.632697567Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-da6ad3b0-aea1-45f1-9f5b-4aea95021819

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-da6ad3b0-aea1-45f1-9f5b-4aea95021819
Content-Type: application/json

--- request body ---
{"handle":"qa-33373a669170","password":"****"}

--- response: 200 in 17 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-da6ad3b0-aea1-45f1-9f5b-4aea95021819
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f01f5a63-9248-4581-8aba-c7668a4983bd"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-7e132666-be20-4237-914b-0d9a1ac5cd01

--- request headers ---
Accept: application/json
X-Fault: drop-response
X-Fault-Key: f3c7d51b-0c9f-4eb6-8231-3d0dec5a657c
Idempotency-Key: qa-3ea3ad1980a54e848a41f92ea3192051
X-Correlation-Id: qa-7e132666-be20-4237-914b-0d9a1ac5cd01
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 11 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/problem+json;charset=utf-8
X-Correlation-Id: qa-7e132666-be20-4237-914b-0d9a1ac5cd01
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
Location: /v1/credits/purchases/pur_e048ae8f-787c-4ce7-8575-cbd10e92a02f
Retry-After: 1
Content-Length: 285

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected: the request completed but the response was lost.","instance":"/v1/credits/purchases","correlationId":"qa-7e132666-be20-4237-914b-0d9a1ac5cd01"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b495f9bd-1e66-4206-a16e-ff3002194c51

--- request headers ---
Accept: application/json
X-Fault: drop-response
X-Fault-Key: f3c7d51b-0c9f-4eb6-8231-3d0dec5a657c
Idempotency-Key: qa-3ea3ad1980a54e848a41f92ea3192051
X-Correlation-Id: qa-b495f9bd-1e66-4206-a16e-ff3002194c51
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 12 ms ---
Date: Sat, 12 Dec 2026 17:00:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-b495f9bd-1e66-4206-a16e-ff3002194c51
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
Location: /v1/credits/purchases/pur_e048ae8f-787c-4ce7-8575-cbd10e92a02f
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_e048ae8f-787c-4ce7-8575-cbd10e92a02f","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-12T17:00:00.676690135Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-3701eb41-8a83-4050-b455-cfe234684cc4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3701eb41-8a83-4050-b455-cfe234684cc4
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-3701eb41-8a83-4050-b455-cfe234684cc4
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

{"items":[{"id":"led_78c7aef6-211e-4292-9b70-dbc117a90399","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-12T17:00:00.632709175Z"},{"id":"led_3fe2a401-ed15-475e-babb-12c3a0af60d6","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_e048ae8f-787c-4ce7-8575-cbd10e92a02f","createdAt":"2026-12-12T17:00:00.676690135Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9a40410d-927a-4718-8a09-5fbd4c36229c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9a40410d-927a-4718-8a09-5fbd4c36229c
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9a40410d-927a-4718-8a09-5fbd4c36229c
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
correlation: qa-5bf48399-be9f-450b-92fe-884d677852f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bf48399-be9f-450b-92fe-884d677852f4
Content-Type: application/json

--- request body ---
{"handle":"qa-33373a669170","password":"****"}

--- response: 401 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5bf48399-be9f-450b-92fe-884d677852f4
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5bf48399-be9f-450b-92fe-884d677852f4"}
```
