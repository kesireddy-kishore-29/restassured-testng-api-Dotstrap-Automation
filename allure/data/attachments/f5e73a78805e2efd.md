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
| 1 | `POST /v1/accounts` | 201 | 291 | `qa-5b81a2b6-7348-4f43-8c0d-bda226103284` |
| 2 | `POST /v1/auth/token` | 200 | 74 | `qa-91dcaf33-c1ec-4e42-9b2f-49cb1f9a5b27` |
| 3 | `POST /v1/credits/purchases` | 503 | 56 | `qa-be214f5f-4ea0-471e-8c28-81a9104ba241` |
| 4 | `POST /v1/credits/purchases` | 200 | 7 | `qa-5a746677-f25d-4637-8498-906b8711955e` |
| 5 | `GET /v1/credits/ledger` | 200 | 9 | `qa-3801112f-c286-4d8f-8131-0509a8f29b9d` |
| 6 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-232d0d2a-54d7-4958-92c9-dd9ce039e383` |
| 7 | `POST /v1/auth/token` | 401 | 4 | `qa-f9ea02ff-bc07-451b-bdd0-d6dc79487827` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5b81a2b6-7348-4f43-8c0d-bda226103284

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b81a2b6-7348-4f43-8c0d-bda226103284
Content-Type: application/json

--- request body ---
{"handle":"qa-d580054f8e57","displayName":"QA d580054f8e57","password":"****","region":"eu"}

--- response: 201 in 291 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-5b81a2b6-7348-4f43-8c0d-bda226103284
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-d580054f8e57
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ac86e2f1-c882-444f-9a09-5f494648fdce","handle":"qa-d580054f8e57","displayName":"QA d580054f8e57","region":"eu","role":"user","createdAt":"2026-12-18T08:28:00.167070601Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-91dcaf33-c1ec-4e42-9b2f-49cb1f9a5b27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-91dcaf33-c1ec-4e42-9b2f-49cb1f9a5b27
Content-Type: application/json

--- request body ---
{"handle":"qa-d580054f8e57","password":"****"}

--- response: 200 in 74 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-91dcaf33-c1ec-4e42-9b2f-49cb1f9a5b27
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ac86e2f1-c882-444f-9a09-5f494648fdce"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-be214f5f-4ea0-471e-8c28-81a9104ba241

--- request headers ---
Accept: application/json
X-Fault: drop-response
X-Fault-Key: 34276c5e-e81a-441b-8d92-635d90b5bf16
Idempotency-Key: qa-b1f50dbd45f64c04a134f424ff7fcbdf
X-Correlation-Id: qa-be214f5f-4ea0-471e-8c28-81a9104ba241
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 56 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/problem+json;charset=utf-8
X-Correlation-Id: qa-be214f5f-4ea0-471e-8c28-81a9104ba241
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
Location: /v1/credits/purchases/pur_3f542947-624c-4170-901c-cde2cbe2467c
Retry-After: 1
Content-Length: 285

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected: the request completed but the response was lost.","instance":"/v1/credits/purchases","correlationId":"qa-be214f5f-4ea0-471e-8c28-81a9104ba241"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-5a746677-f25d-4637-8498-906b8711955e

--- request headers ---
Accept: application/json
X-Fault: drop-response
X-Fault-Key: 34276c5e-e81a-441b-8d92-635d90b5bf16
Idempotency-Key: qa-b1f50dbd45f64c04a134f424ff7fcbdf
X-Correlation-Id: qa-5a746677-f25d-4637-8498-906b8711955e
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a746677-f25d-4637-8498-906b8711955e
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
Location: /v1/credits/purchases/pur_3f542947-624c-4170-901c-cde2cbe2467c
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_3f542947-624c-4170-901c-cde2cbe2467c","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-18T08:28:00.655991677Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-3801112f-c286-4d8f-8131-0509a8f29b9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3801112f-c286-4d8f-8131-0509a8f29b9d
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-3801112f-c286-4d8f-8131-0509a8f29b9d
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

{"items":[{"id":"led_53518c59-4c08-4874-a62d-aa1b814872aa","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-18T08:28:00.167284139Z"},{"id":"led_fef3c1e4-6c1a-4db3-a473-9a43addbbc9e","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_3f542947-624c-4170-901c-cde2cbe2467c","createdAt":"2026-12-18T08:28:00.655991677Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-232d0d2a-54d7-4958-92c9-dd9ce039e383

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-232d0d2a-54d7-4958-92c9-dd9ce039e383
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-232d0d2a-54d7-4958-92c9-dd9ce039e383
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
correlation: qa-f9ea02ff-bc07-451b-bdd0-d6dc79487827

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9ea02ff-bc07-451b-bdd0-d6dc79487827
Content-Type: application/json

--- request body ---
{"handle":"qa-d580054f8e57","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f9ea02ff-bc07-451b-bdd0-d6dc79487827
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f9ea02ff-bc07-451b-bdd0-d6dc79487827"}
```
