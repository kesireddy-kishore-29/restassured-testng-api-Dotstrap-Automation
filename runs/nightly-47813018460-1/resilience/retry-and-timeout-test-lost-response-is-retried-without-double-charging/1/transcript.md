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
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-528792d7-e74e-45bb-9c61-04caddd93418` |
| 2 | `POST /v1/auth/token` | 200 | 28 | `qa-8779984a-6017-4b97-9ebe-7af3be671af6` |
| 3 | `POST /v1/credits/purchases` | 503 | 11 | `qa-a3e2a6dd-3674-4afb-bd95-c7a8830698e0` |
| 4 | `POST /v1/credits/purchases` | 200 | 5 | `qa-ae1a143d-ff68-4403-9f9c-d3db6c1b4fb9` |
| 5 | `GET /v1/credits/ledger` | 200 | 23 | `qa-ef3c050e-badb-46f0-ac3a-53af5e8ef554` |
| 6 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-90ec4109-13ce-4b02-b2be-a71286aa0c5d` |
| 7 | `POST /v1/auth/token` | 401 | 6 | `qa-540fc01e-28fc-45d0-8e90-5b841a823aed` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-528792d7-e74e-45bb-9c61-04caddd93418

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-528792d7-e74e-45bb-9c61-04caddd93418
Content-Type: application/json

--- request body ---
{"handle":"qa-018b37de2ac4","displayName":"QA 018b37de2ac4","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-528792d7-e74e-45bb-9c61-04caddd93418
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
Location: /v1/accounts/qa-018b37de2ac4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c92cae46-f3b7-43f7-80fd-865f3d1002f9","handle":"qa-018b37de2ac4","displayName":"QA 018b37de2ac4","region":"eu","role":"user","createdAt":"2026-12-07T11:44:45.919137167Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-8779984a-6017-4b97-9ebe-7af3be671af6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8779984a-6017-4b97-9ebe-7af3be671af6
Content-Type: application/json

--- request body ---
{"handle":"qa-018b37de2ac4","password":"****"}

--- response: 200 in 28 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-8779984a-6017-4b97-9ebe-7af3be671af6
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c92cae46-f3b7-43f7-80fd-865f3d1002f9"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a3e2a6dd-3674-4afb-bd95-c7a8830698e0

--- request headers ---
Accept: application/json
X-Fault-Key: 04a7e047-60e9-4819-bd36-f1f560c0a005
X-Fault: drop-response
Idempotency-Key: qa-2fffb423cefb45f19c9f34601d869a5f
X-Correlation-Id: qa-a3e2a6dd-3674-4afb-bd95-c7a8830698e0
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 11 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/problem+json;charset=utf-8
X-Correlation-Id: qa-a3e2a6dd-3674-4afb-bd95-c7a8830698e0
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
Location: /v1/credits/purchases/pur_9597acca-97d1-4c3a-a9b4-6673de0de29e
Retry-After: 1
Content-Length: 285

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected: the request completed but the response was lost.","instance":"/v1/credits/purchases","correlationId":"qa-a3e2a6dd-3674-4afb-bd95-c7a8830698e0"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ae1a143d-ff68-4403-9f9c-d3db6c1b4fb9

--- request headers ---
Accept: application/json
X-Fault-Key: 04a7e047-60e9-4819-bd36-f1f560c0a005
X-Fault: drop-response
Idempotency-Key: qa-2fffb423cefb45f19c9f34601d869a5f
X-Correlation-Id: qa-ae1a143d-ff68-4403-9f9c-d3db6c1b4fb9
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae1a143d-ff68-4403-9f9c-d3db6c1b4fb9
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
Location: /v1/credits/purchases/pur_9597acca-97d1-4c3a-a9b4-6673de0de29e
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_9597acca-97d1-4c3a-a9b4-6673de0de29e","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-07T11:44:45.996185843Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-ef3c050e-badb-46f0-ac3a-53af5e8ef554

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef3c050e-badb-46f0-ac3a-53af5e8ef554
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef3c050e-badb-46f0-ac3a-53af5e8ef554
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

{"items":[{"id":"led_8d1a8922-870c-402b-a9c2-eaad1dbce443","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-07T11:44:45.919148418Z"},{"id":"led_938b5a57-dba8-4008-bc2f-f8419bc977d2","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_9597acca-97d1-4c3a-a9b4-6673de0de29e","createdAt":"2026-12-07T11:44:45.996185843Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-90ec4109-13ce-4b02-b2be-a71286aa0c5d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-90ec4109-13ce-4b02-b2be-a71286aa0c5d
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: text/plain
X-Correlation-Id: qa-90ec4109-13ce-4b02-b2be-a71286aa0c5d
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
correlation: qa-540fc01e-28fc-45d0-8e90-5b841a823aed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-540fc01e-28fc-45d0-8e90-5b841a823aed
Content-Type: application/json

--- request body ---
{"handle":"qa-018b37de2ac4","password":"****"}

--- response: 401 in 6 ms ---
Date: Mon, 07 Dec 2026 11:44:47 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-540fc01e-28fc-45d0-8e90-5b841a823aed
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-540fc01e-28fc-45d0-8e90-5b841a823aed"}
```
