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
| 1 | `POST /v1/accounts` | 201 | 17 | `qa-5151275e-93f7-4646-88ac-51f981fdf751` |
| 2 | `POST /v1/auth/token` | 200 | 16 | `qa-d4689143-be92-4861-a40e-6de0dcba1285` |
| 3 | `POST /v1/credits/purchases` | 503 | 12 | `qa-c4e53239-cd20-4524-a296-11dc01531f7c` |
| 4 | `POST /v1/credits/purchases` | 200 | 14 | `qa-677f8678-73c5-446a-8fbb-70092bb07119` |
| 5 | `GET /v1/credits/ledger` | 200 | 13 | `qa-b585bc80-fe1e-4abd-9802-9b6d0dca2f8b` |
| 6 | `DELETE /v1/accounts/me` | 204 | 3 | `qa-ff7fd219-ed34-4b66-9444-5cd84163091f` |
| 7 | `POST /v1/auth/token` | 401 | 3 | `qa-b853bcd5-66e1-41bc-9b96-4b650ed9371e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5151275e-93f7-4646-88ac-51f981fdf751

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5151275e-93f7-4646-88ac-51f981fdf751
Content-Type: application/json

--- request body ---
{"handle":"qa-0083ce2b87a1","displayName":"QA 0083ce2b87a1","password":"****","region":"eu"}

--- response: 201 in 17 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-5151275e-93f7-4646-88ac-51f981fdf751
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
Location: /v1/accounts/qa-0083ce2b87a1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_71b5b667-6637-4838-aff2-6faf6d8f6046","handle":"qa-0083ce2b87a1","displayName":"QA 0083ce2b87a1","region":"eu","role":"user","createdAt":"2026-12-13T16:11:28.956450878Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-d4689143-be92-4861-a40e-6de0dcba1285

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d4689143-be92-4861-a40e-6de0dcba1285
Content-Type: application/json

--- request body ---
{"handle":"qa-0083ce2b87a1","password":"****"}

--- response: 200 in 16 ms ---
Date: Sun, 13 Dec 2026 16:11:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-d4689143-be92-4861-a40e-6de0dcba1285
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_71b5b667-6637-4838-aff2-6faf6d8f6046"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c4e53239-cd20-4524-a296-11dc01531f7c

--- request headers ---
Accept: application/json
X-Fault: drop-response
Idempotency-Key: qa-15f78cf2936c4aebb31cebe93cc8e9f6
X-Fault-Key: b6c8247d-dc31-45c5-8e39-9018d6a7e07b
X-Correlation-Id: qa-c4e53239-cd20-4524-a296-11dc01531f7c
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 12 ms ---
Date: Sun, 13 Dec 2026 16:11:29 GMT
Content-Type: application/problem+json;charset=utf-8
X-Correlation-Id: qa-c4e53239-cd20-4524-a296-11dc01531f7c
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
Location: /v1/credits/purchases/pur_014db5ac-60c3-4626-9d43-6a513fdff863
Retry-After: 1
Content-Length: 285

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected: the request completed but the response was lost.","instance":"/v1/credits/purchases","correlationId":"qa-c4e53239-cd20-4524-a296-11dc01531f7c"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-677f8678-73c5-446a-8fbb-70092bb07119

--- request headers ---
Accept: application/json
X-Fault: drop-response
Idempotency-Key: qa-15f78cf2936c4aebb31cebe93cc8e9f6
X-Fault-Key: b6c8247d-dc31-45c5-8e39-9018d6a7e07b
X-Correlation-Id: qa-677f8678-73c5-446a-8fbb-70092bb07119
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 14 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-677f8678-73c5-446a-8fbb-70092bb07119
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
Location: /v1/credits/purchases/pur_014db5ac-60c3-4626-9d43-6a513fdff863
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_014db5ac-60c3-4626-9d43-6a513fdff863","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-13T16:11:29.014866149Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-b585bc80-fe1e-4abd-9802-9b6d0dca2f8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b585bc80-fe1e-4abd-9802-9b6d0dca2f8b
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-b585bc80-fe1e-4abd-9802-9b6d0dca2f8b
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

{"items":[{"id":"led_322f6395-6978-40ad-b50a-c9de36ef5c90","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-13T16:11:28.956460469Z"},{"id":"led_e079ac15-7611-4e3c-9759-faf995396218","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_014db5ac-60c3-4626-9d43-6a513fdff863","createdAt":"2026-12-13T16:11:29.014866149Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ff7fd219-ed34-4b66-9444-5cd84163091f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff7fd219-ed34-4b66-9444-5cd84163091f
Content-Type: application/json

--- response: 204 in 3 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ff7fd219-ed34-4b66-9444-5cd84163091f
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
correlation: qa-b853bcd5-66e1-41bc-9b96-4b650ed9371e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b853bcd5-66e1-41bc-9b96-4b650ed9371e
Content-Type: application/json

--- request body ---
{"handle":"qa-0083ce2b87a1","password":"****"}

--- response: 401 in 3 ms ---
Date: Sun, 13 Dec 2026 16:11:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b853bcd5-66e1-41bc-9b96-4b650ed9371e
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b853bcd5-66e1-41bc-9b96-4b650ed9371e"}
```
