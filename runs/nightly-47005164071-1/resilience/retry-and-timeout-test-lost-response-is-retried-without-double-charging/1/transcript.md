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
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-45fb3969-3cad-4a86-ab12-d92e956665bf` |
| 2 | `POST /v1/auth/token` | 200 | 28 | `qa-32cfef96-26a2-4b50-9c09-b379b04562cc` |
| 3 | `POST /v1/credits/purchases` | 503 | 17 | `qa-8b8e9abc-1a36-4b02-9141-d711dfc6d38e` |
| 4 | `POST /v1/credits/purchases` | 200 | 9 | `qa-e548a171-03ed-436a-9aaa-1e8cfc0c6e4a` |
| 5 | `GET /v1/credits/ledger` | 200 | 12 | `qa-cc1bb559-f154-4eb7-b4ce-325d90fb8c95` |
| 6 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-ad2d6f8c-5bae-41bb-937c-b08ca6d96426` |
| 7 | `POST /v1/auth/token` | 401 | 5 | `qa-38711134-9acd-4ff2-b3c4-513c4cc7d62b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-45fb3969-3cad-4a86-ab12-d92e956665bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45fb3969-3cad-4a86-ab12-d92e956665bf
Content-Type: application/json

--- request body ---
{"handle":"qa-409d98a2787f","displayName":"QA 409d98a2787f","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-45fb3969-3cad-4a86-ab12-d92e956665bf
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
Location: /v1/accounts/qa-409d98a2787f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_20a0aab8-8cb3-49d0-885c-a9fb8cb1d307","handle":"qa-409d98a2787f","displayName":"QA 409d98a2787f","region":"eu","role":"user","createdAt":"2026-12-03T00:40:47.926165550Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-32cfef96-26a2-4b50-9c09-b379b04562cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-32cfef96-26a2-4b50-9c09-b379b04562cc
Content-Type: application/json

--- request body ---
{"handle":"qa-409d98a2787f","password":"****"}

--- response: 200 in 28 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-32cfef96-26a2-4b50-9c09-b379b04562cc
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_20a0aab8-8cb3-49d0-885c-a9fb8cb1d307"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-8b8e9abc-1a36-4b02-9141-d711dfc6d38e

--- request headers ---
Accept: application/json
X-Fault: drop-response
Idempotency-Key: qa-05941ae1cfd641d6bc8e04e16afe5d14
X-Fault-Key: e6fc189d-69a1-4d26-a343-6ad5fbf7e021
X-Correlation-Id: qa-8b8e9abc-1a36-4b02-9141-d711dfc6d38e
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 17 ms ---
Date: Thu, 03 Dec 2026 00:40:47 GMT
Content-Type: application/problem+json;charset=utf-8
X-Correlation-Id: qa-8b8e9abc-1a36-4b02-9141-d711dfc6d38e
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
Location: /v1/credits/purchases/pur_5445f4b0-9a8d-4bae-a47f-e7921c545e3e
Retry-After: 1
Content-Length: 285

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected: the request completed but the response was lost.","instance":"/v1/credits/purchases","correlationId":"qa-8b8e9abc-1a36-4b02-9141-d711dfc6d38e"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e548a171-03ed-436a-9aaa-1e8cfc0c6e4a

--- request headers ---
Accept: application/json
X-Fault: drop-response
Idempotency-Key: qa-05941ae1cfd641d6bc8e04e16afe5d14
X-Fault-Key: e6fc189d-69a1-4d26-a343-6ad5fbf7e021
X-Correlation-Id: qa-e548a171-03ed-436a-9aaa-1e8cfc0c6e4a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-e548a171-03ed-436a-9aaa-1e8cfc0c6e4a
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
Location: /v1/credits/purchases/pur_5445f4b0-9a8d-4bae-a47f-e7921c545e3e
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_5445f4b0-9a8d-4bae-a47f-e7921c545e3e","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-03T00:40:47.995105261Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-cc1bb559-f154-4eb7-b4ce-325d90fb8c95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc1bb559-f154-4eb7-b4ce-325d90fb8c95
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc1bb559-f154-4eb7-b4ce-325d90fb8c95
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

{"items":[{"id":"led_5c0db511-3ddb-4198-b778-328c2b662345","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-03T00:40:47.926174693Z"},{"id":"led_7e52f775-22a1-4817-bfd6-1dd14942aa32","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_5445f4b0-9a8d-4bae-a47f-e7921c545e3e","createdAt":"2026-12-03T00:40:47.995105261Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ad2d6f8c-5bae-41bb-937c-b08ca6d96426

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad2d6f8c-5bae-41bb-937c-b08ca6d96426
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ad2d6f8c-5bae-41bb-937c-b08ca6d96426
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
correlation: qa-38711134-9acd-4ff2-b3c4-513c4cc7d62b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-38711134-9acd-4ff2-b3c4-513c4cc7d62b
Content-Type: application/json

--- request body ---
{"handle":"qa-409d98a2787f","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-38711134-9acd-4ff2-b3c4-513c4cc7d62b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-38711134-9acd-4ff2-b3c4-513c4cc7d62b"}
```
