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
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-24df8850-c1b6-45cb-8632-512b0f595e6b` |
| 2 | `POST /v1/auth/token` | 200 | 33 | `qa-48e38b9b-c798-426e-942a-c6caffed0c83` |
| 3 | `POST /v1/credits/purchases` | 503 | 13 | `qa-cef4d92d-313c-404e-bb7a-e4b088d81f0f` |
| 4 | `POST /v1/credits/purchases` | 200 | 10 | `qa-253afac8-f63e-4b15-b2b9-e4554f5da4be` |
| 5 | `GET /v1/credits/ledger` | 200 | 29 | `qa-1e64e3b7-80ba-49e0-99ef-8d9537151b7b` |
| 6 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-ad588ceb-bcd9-4839-b59b-e5a20f14fb7e` |
| 7 | `POST /v1/auth/token` | 401 | 6 | `qa-be0f5975-bad5-46dc-99be-885845b13d19` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-24df8850-c1b6-45cb-8632-512b0f595e6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24df8850-c1b6-45cb-8632-512b0f595e6b
Content-Type: application/json

--- request body ---
{"handle":"qa-6d79a123d049","displayName":"QA 6d79a123d049","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-24df8850-c1b6-45cb-8632-512b0f595e6b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Location: /v1/accounts/qa-6d79a123d049
X-Served-Region: eu
Content-Length: 181

{"id":"acc_689b8931-3bdc-4a86-9a32-c86f8c1b175b","handle":"qa-6d79a123d049","displayName":"QA 6d79a123d049","region":"eu","role":"user","createdAt":"2026-12-17T08:35:45.925607740Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-48e38b9b-c798-426e-942a-c6caffed0c83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48e38b9b-c798-426e-942a-c6caffed0c83
Content-Type: application/json

--- request body ---
{"handle":"qa-6d79a123d049","password":"****"}

--- response: 200 in 33 ms ---
Date: Thu, 17 Dec 2026 08:35:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-48e38b9b-c798-426e-942a-c6caffed0c83
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_689b8931-3bdc-4a86-9a32-c86f8c1b175b"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-cef4d92d-313c-404e-bb7a-e4b088d81f0f

--- request headers ---
Accept: application/json
X-Fault: drop-response
Idempotency-Key: qa-3babf64f8bb5490695af58a8f8a4ee86
X-Fault-Key: bd926e47-540d-47d2-a73a-ef5d1dc3932a
X-Correlation-Id: qa-cef4d92d-313c-404e-bb7a-e4b088d81f0f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 13 ms ---
Date: Thu, 17 Dec 2026 08:35:46 GMT
Content-Type: application/problem+json;charset=utf-8
X-Correlation-Id: qa-cef4d92d-313c-404e-bb7a-e4b088d81f0f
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
Location: /v1/credits/purchases/pur_2bcafdb0-82e7-4c35-8c5f-4db5f30df5d0
Retry-After: 1
Content-Length: 285

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected: the request completed but the response was lost.","instance":"/v1/credits/purchases","correlationId":"qa-cef4d92d-313c-404e-bb7a-e4b088d81f0f"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-253afac8-f63e-4b15-b2b9-e4554f5da4be

--- request headers ---
Accept: application/json
X-Fault: drop-response
Idempotency-Key: qa-3babf64f8bb5490695af58a8f8a4ee86
X-Fault-Key: bd926e47-540d-47d2-a73a-ef5d1dc3932a
X-Correlation-Id: qa-253afac8-f63e-4b15-b2b9-e4554f5da4be
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 10 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-253afac8-f63e-4b15-b2b9-e4554f5da4be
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
Location: /v1/credits/purchases/pur_2bcafdb0-82e7-4c35-8c5f-4db5f30df5d0
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_2bcafdb0-82e7-4c35-8c5f-4db5f30df5d0","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-17T08:35:46.005821836Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-1e64e3b7-80ba-49e0-99ef-8d9537151b7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e64e3b7-80ba-49e0-99ef-8d9537151b7b
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-1e64e3b7-80ba-49e0-99ef-8d9537151b7b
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

{"items":[{"id":"led_1471c89f-1a99-4665-beee-5567fa8b26d8","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-17T08:35:45.925623609Z"},{"id":"led_9f1c81bf-0eac-498c-a950-0ab3f7403e22","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_2bcafdb0-82e7-4c35-8c5f-4db5f30df5d0","createdAt":"2026-12-17T08:35:46.005821836Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ad588ceb-bcd9-4839-b59b-e5a20f14fb7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad588ceb-bcd9-4839-b59b-e5a20f14fb7e
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ad588ceb-bcd9-4839-b59b-e5a20f14fb7e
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
correlation: qa-be0f5975-bad5-46dc-99be-885845b13d19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be0f5975-bad5-46dc-99be-885845b13d19
Content-Type: application/json

--- request body ---
{"handle":"qa-6d79a123d049","password":"****"}

--- response: 401 in 6 ms ---
Date: Thu, 17 Dec 2026 08:35:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-be0f5975-bad5-46dc-99be-885845b13d19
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-be0f5975-bad5-46dc-99be-885845b13d19"}
```
