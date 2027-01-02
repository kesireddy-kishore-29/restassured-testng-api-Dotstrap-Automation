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
| 1 | `POST /v1/accounts` | 201 | 25 | `qa-98849c91-77af-4644-a43a-6e741ea8f812` |
| 2 | `POST /v1/auth/token` | 200 | 29 | `qa-0640401a-4a3b-4b24-b7d7-3be6f6e9f207` |
| 3 | `POST /v1/credits/purchases` | 503 | 10 | `qa-54adc0e7-f8bf-44f2-914b-4cab5e2f64b7` |
| 4 | `POST /v1/credits/purchases` | 200 | 8 | `qa-d833f4b5-2708-4009-92cd-77d458ee4e46` |
| 5 | `GET /v1/credits/ledger` | 200 | 15 | `qa-674a63ce-4698-4261-a551-1f1dc95e949e` |
| 6 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-87a19e47-6a01-4f6d-b238-789e2f4cd7b3` |
| 7 | `POST /v1/auth/token` | 401 | 5 | `qa-be787ee6-e16b-453a-aec7-159c879b9033` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-98849c91-77af-4644-a43a-6e741ea8f812

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98849c91-77af-4644-a43a-6e741ea8f812
Content-Type: application/json

--- request body ---
{"handle":"qa-03a650799e1b","displayName":"QA 03a650799e1b","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-98849c91-77af-4644-a43a-6e741ea8f812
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
Location: /v1/accounts/qa-03a650799e1b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f89540ad-d5b6-4b94-a8e5-cdd761899071","handle":"qa-03a650799e1b","displayName":"QA 03a650799e1b","region":"eu","role":"user","createdAt":"2026-12-31T09:35:28.935302746Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-0640401a-4a3b-4b24-b7d7-3be6f6e9f207

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0640401a-4a3b-4b24-b7d7-3be6f6e9f207
Content-Type: application/json

--- request body ---
{"handle":"qa-03a650799e1b","password":"****"}

--- response: 200 in 29 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-0640401a-4a3b-4b24-b7d7-3be6f6e9f207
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f89540ad-d5b6-4b94-a8e5-cdd761899071"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-54adc0e7-f8bf-44f2-914b-4cab5e2f64b7

--- request headers ---
Accept: application/json
X-Fault-Key: 95ce4e35-3ec2-4855-a687-3a1d88710900
Idempotency-Key: qa-c6e75800f0594a51b5f20934a69ac365
X-Fault: drop-response
X-Correlation-Id: qa-54adc0e7-f8bf-44f2-914b-4cab5e2f64b7
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 10 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json;charset=utf-8
X-Correlation-Id: qa-54adc0e7-f8bf-44f2-914b-4cab5e2f64b7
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
Location: /v1/credits/purchases/pur_5048d171-c88a-4b13-84c8-d39ff188d6a5
Retry-After: 1
Content-Length: 285

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected: the request completed but the response was lost.","instance":"/v1/credits/purchases","correlationId":"qa-54adc0e7-f8bf-44f2-914b-4cab5e2f64b7"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d833f4b5-2708-4009-92cd-77d458ee4e46

--- request headers ---
Accept: application/json
X-Fault-Key: 95ce4e35-3ec2-4855-a687-3a1d88710900
Idempotency-Key: qa-c6e75800f0594a51b5f20934a69ac365
X-Fault: drop-response
X-Correlation-Id: qa-d833f4b5-2708-4009-92cd-77d458ee4e46
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-d833f4b5-2708-4009-92cd-77d458ee4e46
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
Location: /v1/credits/purchases/pur_5048d171-c88a-4b13-84c8-d39ff188d6a5
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_5048d171-c88a-4b13-84c8-d39ff188d6a5","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-31T09:35:28.998268833Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-674a63ce-4698-4261-a551-1f1dc95e949e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-674a63ce-4698-4261-a551-1f1dc95e949e
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Thu, 31 Dec 2026 09:35:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-674a63ce-4698-4261-a551-1f1dc95e949e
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

{"items":[{"id":"led_2e406613-0085-4c58-ae52-3a6ce95f5c43","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-31T09:35:28.935317252Z"},{"id":"led_0ba985bf-9072-46ac-8cd6-43e6ec9fe8de","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_5048d171-c88a-4b13-84c8-d39ff188d6a5","createdAt":"2026-12-31T09:35:28.998268833Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-87a19e47-6a01-4f6d-b238-789e2f4cd7b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87a19e47-6a01-4f6d-b238-789e2f4cd7b3
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:30 GMT
Content-Type: text/plain
X-Correlation-Id: qa-87a19e47-6a01-4f6d-b238-789e2f4cd7b3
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
correlation: qa-be787ee6-e16b-453a-aec7-159c879b9033

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be787ee6-e16b-453a-aec7-159c879b9033
Content-Type: application/json

--- request body ---
{"handle":"qa-03a650799e1b","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 31 Dec 2026 09:35:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-be787ee6-e16b-453a-aec7-159c879b9033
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-be787ee6-e16b-453a-aec7-159c879b9033"}
```
