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
| 1 | `POST /v1/accounts` | 201 | 485 | `qa-122dccff-1f6a-4dd7-b301-98fdd41075ed` |
| 2 | `POST /v1/auth/token` | 200 | 99 | `qa-020913f5-1193-4c9e-9976-c7ad6712b9da` |
| 3 | `POST /v1/credits/purchases` | 503 | 81 | `qa-6ecb6bb0-ae1b-4737-b539-093568ec0b4f` |
| 4 | `POST /v1/credits/purchases` | 200 | 10 | `qa-82149805-c74d-49f8-93de-b3cb95eb7554` |
| 5 | `GET /v1/credits/ledger` | 200 | 20 | `qa-43dfdb68-74d4-4f2f-8090-38b029b6db8d` |
| 6 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-bd437671-7921-471d-9c9d-2358235292cf` |
| 7 | `POST /v1/auth/token` | 401 | 17 | `qa-56776b41-e188-4556-bfd9-3392957b85d0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-122dccff-1f6a-4dd7-b301-98fdd41075ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-122dccff-1f6a-4dd7-b301-98fdd41075ed
Content-Type: application/json

--- request body ---
{"handle":"qa-9b8a792b3e1d","displayName":"QA 9b8a792b3e1d","password":"****","region":"eu"}

--- response: 201 in 485 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-122dccff-1f6a-4dd7-b301-98fdd41075ed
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
Location: /v1/accounts/qa-9b8a792b3e1d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6ccfc1b9-7549-4ffe-9a91-2b46435a20e8","handle":"qa-9b8a792b3e1d","displayName":"QA 9b8a792b3e1d","region":"eu","role":"user","createdAt":"2026-12-29T09:44:20.277256470Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-020913f5-1193-4c9e-9976-c7ad6712b9da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-020913f5-1193-4c9e-9976-c7ad6712b9da
Content-Type: application/json

--- request body ---
{"handle":"qa-9b8a792b3e1d","password":"****"}

--- response: 200 in 99 ms ---
Date: Tue, 29 Dec 2026 09:44:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-020913f5-1193-4c9e-9976-c7ad6712b9da
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6ccfc1b9-7549-4ffe-9a91-2b46435a20e8"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6ecb6bb0-ae1b-4737-b539-093568ec0b4f

--- request headers ---
Accept: application/json
X-Fault: drop-response
X-Fault-Key: 381f454c-a4a1-476b-a718-2b7425f95b9f
Idempotency-Key: qa-b5b5c4eb63304502972baefb571f96b1
X-Correlation-Id: qa-6ecb6bb0-ae1b-4737-b539-093568ec0b4f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 81 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json;charset=utf-8
X-Correlation-Id: qa-6ecb6bb0-ae1b-4737-b539-093568ec0b4f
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
Location: /v1/credits/purchases/pur_6640142e-cf56-4735-9c14-597d600295b9
Retry-After: 1
Content-Length: 285

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected: the request completed but the response was lost.","instance":"/v1/credits/purchases","correlationId":"qa-6ecb6bb0-ae1b-4737-b539-093568ec0b4f"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-82149805-c74d-49f8-93de-b3cb95eb7554

--- request headers ---
Accept: application/json
X-Fault: drop-response
X-Fault-Key: 381f454c-a4a1-476b-a718-2b7425f95b9f
Idempotency-Key: qa-b5b5c4eb63304502972baefb571f96b1
X-Correlation-Id: qa-82149805-c74d-49f8-93de-b3cb95eb7554
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 10 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-82149805-c74d-49f8-93de-b3cb95eb7554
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
Location: /v1/credits/purchases/pur_6640142e-cf56-4735-9c14-597d600295b9
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_6640142e-cf56-4735-9c14-597d600295b9","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-29T09:44:21.104759870Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-43dfdb68-74d4-4f2f-8090-38b029b6db8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-43dfdb68-74d4-4f2f-8090-38b029b6db8d
Content-Type: application/json

--- response: 200 in 20 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-43dfdb68-74d4-4f2f-8090-38b029b6db8d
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

{"items":[{"id":"led_2d817995-c07a-4c32-aab9-7c974eebe18a","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-29T09:44:20.277263733Z"},{"id":"led_63ba6d87-17ba-4281-9a58-53c7b7e630a2","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_6640142e-cf56-4735-9c14-597d600295b9","createdAt":"2026-12-29T09:44:21.104759870Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bd437671-7921-471d-9c9d-2358235292cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd437671-7921-471d-9c9d-2358235292cf
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bd437671-7921-471d-9c9d-2358235292cf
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
correlation: qa-56776b41-e188-4556-bfd9-3392957b85d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56776b41-e188-4556-bfd9-3392957b85d0
Content-Type: application/json

--- request body ---
{"handle":"qa-9b8a792b3e1d","password":"****"}

--- response: 401 in 17 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-56776b41-e188-4556-bfd9-3392957b85d0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-56776b41-e188-4556-bfd9-3392957b85d0"}
```
