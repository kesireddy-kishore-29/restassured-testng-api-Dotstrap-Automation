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
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-26d9c469-e10a-429f-9b1a-6cd3a0649744` |
| 2 | `POST /v1/auth/token` | 200 | 22 | `qa-52978716-edea-40a3-a6b9-57532ef1bcd3` |
| 3 | `POST /v1/credits/purchases` | 503 | 9 | `qa-8af008be-1bab-4be2-a344-62b9a3c3d3d0` |
| 4 | `POST /v1/credits/purchases` | 200 | 10 | `qa-fc7c4e2c-4a13-4cfd-8be0-e470670c7049` |
| 5 | `GET /v1/credits/ledger` | 200 | 21 | `qa-1c083be1-e11e-43a6-a9ae-8842255e70c9` |
| 6 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-fe55e51d-8862-4703-a6ab-bb98a4809c3e` |
| 7 | `POST /v1/auth/token` | 401 | 5 | `qa-f3421c4a-e4d1-4457-b357-ec9e901f62f7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-26d9c469-e10a-429f-9b1a-6cd3a0649744

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26d9c469-e10a-429f-9b1a-6cd3a0649744
Content-Type: application/json

--- request body ---
{"handle":"qa-1dd2a4957722","displayName":"QA 1dd2a4957722","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-26d9c469-e10a-429f-9b1a-6cd3a0649744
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
Location: /v1/accounts/qa-1dd2a4957722
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4cf68d82-f012-4d49-9d33-7e15a9439bae","handle":"qa-1dd2a4957722","displayName":"QA 1dd2a4957722","region":"eu","role":"user","createdAt":"2026-12-10T16:58:23.590615404Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-52978716-edea-40a3-a6b9-57532ef1bcd3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52978716-edea-40a3-a6b9-57532ef1bcd3
Content-Type: application/json

--- request body ---
{"handle":"qa-1dd2a4957722","password":"****"}

--- response: 200 in 22 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-52978716-edea-40a3-a6b9-57532ef1bcd3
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4cf68d82-f012-4d49-9d33-7e15a9439bae"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-8af008be-1bab-4be2-a344-62b9a3c3d3d0

--- request headers ---
Accept: application/json
X-Fault: drop-response
Idempotency-Key: qa-da6e687f5df54b5ab9a24f4dbd796db5
X-Fault-Key: b7e89a1e-443b-4f04-a484-53e238128a56
X-Correlation-Id: qa-8af008be-1bab-4be2-a344-62b9a3c3d3d0
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 9 ms ---
Date: Thu, 10 Dec 2026 16:58:23 GMT
Content-Type: application/problem+json;charset=utf-8
X-Correlation-Id: qa-8af008be-1bab-4be2-a344-62b9a3c3d3d0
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
Location: /v1/credits/purchases/pur_f913c7b3-03c4-4370-a702-188ba20310ab
Retry-After: 1
Content-Length: 285

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected: the request completed but the response was lost.","instance":"/v1/credits/purchases","correlationId":"qa-8af008be-1bab-4be2-a344-62b9a3c3d3d0"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-fc7c4e2c-4a13-4cfd-8be0-e470670c7049

--- request headers ---
Accept: application/json
X-Fault: drop-response
Idempotency-Key: qa-da6e687f5df54b5ab9a24f4dbd796db5
X-Fault-Key: b7e89a1e-443b-4f04-a484-53e238128a56
X-Correlation-Id: qa-fc7c4e2c-4a13-4cfd-8be0-e470670c7049
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc7c4e2c-4a13-4cfd-8be0-e470670c7049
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
Location: /v1/credits/purchases/pur_f913c7b3-03c4-4370-a702-188ba20310ab
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_f913c7b3-03c4-4370-a702-188ba20310ab","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-10T16:58:23.659603281Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-1c083be1-e11e-43a6-a9ae-8842255e70c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c083be1-e11e-43a6-a9ae-8842255e70c9
Content-Type: application/json

--- response: 200 in 21 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c083be1-e11e-43a6-a9ae-8842255e70c9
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

{"items":[{"id":"led_948cc575-f955-4a55-aa9f-3bc4e967ccdf","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-10T16:58:23.590625954Z"},{"id":"led_2a8b7207-d3a3-4965-a3f7-c1d55450c730","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_f913c7b3-03c4-4370-a702-188ba20310ab","createdAt":"2026-12-10T16:58:23.659603281Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fe55e51d-8862-4703-a6ab-bb98a4809c3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe55e51d-8862-4703-a6ab-bb98a4809c3e
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fe55e51d-8862-4703-a6ab-bb98a4809c3e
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
correlation: qa-f3421c4a-e4d1-4457-b357-ec9e901f62f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3421c4a-e4d1-4457-b357-ec9e901f62f7
Content-Type: application/json

--- request body ---
{"handle":"qa-1dd2a4957722","password":"****"}

--- response: 401 in 5 ms ---
Date: Thu, 10 Dec 2026 16:58:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f3421c4a-e4d1-4457-b357-ec9e901f62f7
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f3421c4a-e4d1-4457-b357-ec9e901f62f7"}
```
