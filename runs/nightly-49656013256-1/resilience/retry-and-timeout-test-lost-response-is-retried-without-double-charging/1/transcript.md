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
| 1 | `POST /v1/accounts` | 201 | 29 | `qa-4b76c2dd-c7da-4fe0-bce5-1dd9f2a8668d` |
| 2 | `POST /v1/auth/token` | 200 | 32 | `qa-07a1b15e-4d38-42d5-9657-fe8a33bcfea1` |
| 3 | `POST /v1/credits/purchases` | 503 | 17 | `qa-753ed838-f611-49cc-ac7f-55935afb0613` |
| 4 | `POST /v1/credits/purchases` | 200 | 12 | `qa-623ecaa2-8de1-4059-8383-d90b85bea429` |
| 5 | `GET /v1/credits/ledger` | 200 | 17 | `qa-e675de02-c4ea-4697-af3c-c271fc473a1e` |
| 6 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-42dcb20c-937a-43ea-8d3d-1ae89f6397c5` |
| 7 | `POST /v1/auth/token` | 401 | 5 | `qa-a987711f-0e3d-4371-a20f-1495cf1ef20f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4b76c2dd-c7da-4fe0-bce5-1dd9f2a8668d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b76c2dd-c7da-4fe0-bce5-1dd9f2a8668d
Content-Type: application/json

--- request body ---
{"handle":"qa-97ca2ed68930","displayName":"QA 97ca2ed68930","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b76c2dd-c7da-4fe0-bce5-1dd9f2a8668d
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
Location: /v1/accounts/qa-97ca2ed68930
X-Served-Region: eu
Content-Length: 181

{"id":"acc_559b8669-cc31-4127-b8ea-101764f0fe16","handle":"qa-97ca2ed68930","displayName":"QA 97ca2ed68930","region":"eu","role":"user","createdAt":"2026-12-15T21:50:24.968640010Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-07a1b15e-4d38-42d5-9657-fe8a33bcfea1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07a1b15e-4d38-42d5-9657-fe8a33bcfea1
Content-Type: application/json

--- request body ---
{"handle":"qa-97ca2ed68930","password":"****"}

--- response: 200 in 32 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-07a1b15e-4d38-42d5-9657-fe8a33bcfea1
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_559b8669-cc31-4127-b8ea-101764f0fe16"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-753ed838-f611-49cc-ac7f-55935afb0613

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ab8b1d41abc6445f85636d74b4b85703
X-Fault-Key: 66a9a218-5137-4a4a-b122-3d2d4780f374
X-Fault: drop-response
X-Correlation-Id: qa-753ed838-f611-49cc-ac7f-55935afb0613
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 17 ms ---
Date: Tue, 15 Dec 2026 21:50:25 GMT
Content-Type: application/problem+json;charset=utf-8
X-Correlation-Id: qa-753ed838-f611-49cc-ac7f-55935afb0613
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
Location: /v1/credits/purchases/pur_b8c85926-905a-48a4-8194-1921fe23a8e6
Retry-After: 1
Content-Length: 285

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected: the request completed but the response was lost.","instance":"/v1/credits/purchases","correlationId":"qa-753ed838-f611-49cc-ac7f-55935afb0613"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-623ecaa2-8de1-4059-8383-d90b85bea429

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ab8b1d41abc6445f85636d74b4b85703
X-Fault-Key: 66a9a218-5137-4a4a-b122-3d2d4780f374
X-Fault: drop-response
X-Correlation-Id: qa-623ecaa2-8de1-4059-8383-d90b85bea429
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-623ecaa2-8de1-4059-8383-d90b85bea429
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
Location: /v1/credits/purchases/pur_b8c85926-905a-48a4-8194-1921fe23a8e6
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_b8c85926-905a-48a4-8194-1921fe23a8e6","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-15T21:50:25.072901878Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-e675de02-c4ea-4697-af3c-c271fc473a1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e675de02-c4ea-4697-af3c-c271fc473a1e
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-e675de02-c4ea-4697-af3c-c271fc473a1e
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

{"items":[{"id":"led_13872bbf-f79a-4d83-9900-cc070ce5fbd5","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-15T21:50:24.968651291Z"},{"id":"led_d117ab60-4c2a-49d9-b823-a3f05ef1fc1d","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_b8c85926-905a-48a4-8194-1921fe23a8e6","createdAt":"2026-12-15T21:50:25.072901878Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-42dcb20c-937a-43ea-8d3d-1ae89f6397c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42dcb20c-937a-43ea-8d3d-1ae89f6397c5
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-42dcb20c-937a-43ea-8d3d-1ae89f6397c5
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
correlation: qa-a987711f-0e3d-4371-a20f-1495cf1ef20f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a987711f-0e3d-4371-a20f-1495cf1ef20f
Content-Type: application/json

--- request body ---
{"handle":"qa-97ca2ed68930","password":"****"}

--- response: 401 in 5 ms ---
Date: Tue, 15 Dec 2026 21:50:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a987711f-0e3d-4371-a20f-1495cf1ef20f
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a987711f-0e3d-4371-a20f-1495cf1ef20f"}
```
