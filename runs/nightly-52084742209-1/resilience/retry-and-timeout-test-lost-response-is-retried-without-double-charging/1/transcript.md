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
| 1 | `POST /v1/accounts` | 201 | 431 | `qa-98a2974f-4ad3-42f3-8999-a6448938fa9f` |
| 2 | `POST /v1/auth/token` | 200 | 69 | `qa-39995429-d655-491e-b5a6-021e0f74b8d0` |
| 3 | `POST /v1/credits/purchases` | 503 | 100 | `qa-94e04e9e-5493-4826-8479-edc7dca232a5` |
| 4 | `POST /v1/credits/purchases` | 200 | 9 | `qa-8b8ca78e-f193-4dc8-b413-15e19aedc455` |
| 5 | `GET /v1/credits/ledger` | 200 | 21 | `qa-8a6a8e4f-4e42-4ae3-a464-baad8530db38` |
| 6 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-24b63593-f8a5-4571-87a6-7a06a8b37f44` |
| 7 | `POST /v1/auth/token` | 401 | 17 | `qa-314ccefe-d4e5-4772-b24a-17ea9379ecfb` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-98a2974f-4ad3-42f3-8999-a6448938fa9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98a2974f-4ad3-42f3-8999-a6448938fa9f
Content-Type: application/json

--- request body ---
{"handle":"qa-9581e46812bd","displayName":"QA 9581e46812bd","password":"****","region":"eu"}

--- response: 201 in 431 ms ---
Date: Sun, 27 Dec 2026 08:59:10 GMT
Content-Type: application/json
X-Correlation-Id: qa-98a2974f-4ad3-42f3-8999-a6448938fa9f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-9581e46812bd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cfec8be6-e6d1-4146-9c13-c102adcbc5d5","handle":"qa-9581e46812bd","displayName":"QA 9581e46812bd","region":"eu","role":"user","createdAt":"2026-12-27T08:59:10.897255146Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-39995429-d655-491e-b5a6-021e0f74b8d0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39995429-d655-491e-b5a6-021e0f74b8d0
Content-Type: application/json

--- request body ---
{"handle":"qa-9581e46812bd","password":"****"}

--- response: 200 in 69 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-39995429-d655-491e-b5a6-021e0f74b8d0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cfec8be6-e6d1-4146-9c13-c102adcbc5d5"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-94e04e9e-5493-4826-8479-edc7dca232a5

--- request headers ---
Accept: application/json
Idempotency-Key: qa-5dda8ed4317644a998e8e09fbcd1b252
X-Fault: drop-response
X-Fault-Key: 93e467a1-5b8e-4419-9610-7fcf8e6f1df6
X-Correlation-Id: qa-94e04e9e-5493-4826-8479-edc7dca232a5
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 100 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/problem+json;charset=utf-8
X-Correlation-Id: qa-94e04e9e-5493-4826-8479-edc7dca232a5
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
Location: /v1/credits/purchases/pur_dab84195-2700-47bd-ae03-3e23c75b4efb
Retry-After: 1
Content-Length: 285

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected: the request completed but the response was lost.","instance":"/v1/credits/purchases","correlationId":"qa-94e04e9e-5493-4826-8479-edc7dca232a5"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-8b8ca78e-f193-4dc8-b413-15e19aedc455

--- request headers ---
Accept: application/json
Idempotency-Key: qa-5dda8ed4317644a998e8e09fbcd1b252
X-Fault: drop-response
X-Fault-Key: 93e467a1-5b8e-4419-9610-7fcf8e6f1df6
X-Correlation-Id: qa-8b8ca78e-f193-4dc8-b413-15e19aedc455
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b8ca78e-f193-4dc8-b413-15e19aedc455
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
Location: /v1/credits/purchases/pur_dab84195-2700-47bd-ae03-3e23c75b4efb
Idempotent-Replayed: true
Content-Length: 141

{"id":"pur_dab84195-2700-47bd-ae03-3e23c75b4efb","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-27T08:59:11.458361Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-8a6a8e4f-4e42-4ae3-a464-baad8530db38

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a6a8e4f-4e42-4ae3-a464-baad8530db38
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Sun, 27 Dec 2026 08:59:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-8a6a8e4f-4e42-4ae3-a464-baad8530db38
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
Content-Length: 395

{"items":[{"id":"led_f931da07-72ab-4090-8b86-c94908758574","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-27T08:59:10.897277031Z"},{"id":"led_90cab170-c7eb-4436-8e38-32a12ef13c4e","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_dab84195-2700-47bd-ae03-3e23c75b4efb","createdAt":"2026-12-27T08:59:11.458361Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-24b63593-f8a5-4571-87a6-7a06a8b37f44

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-24b63593-f8a5-4571-87a6-7a06a8b37f44
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-24b63593-f8a5-4571-87a6-7a06a8b37f44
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
correlation: qa-314ccefe-d4e5-4772-b24a-17ea9379ecfb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-314ccefe-d4e5-4772-b24a-17ea9379ecfb
Content-Type: application/json

--- request body ---
{"handle":"qa-9581e46812bd","password":"****"}

--- response: 401 in 17 ms ---
Date: Sun, 27 Dec 2026 08:59:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-314ccefe-d4e5-4772-b24a-17ea9379ecfb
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-314ccefe-d4e5-4772-b24a-17ea9379ecfb"}
```
