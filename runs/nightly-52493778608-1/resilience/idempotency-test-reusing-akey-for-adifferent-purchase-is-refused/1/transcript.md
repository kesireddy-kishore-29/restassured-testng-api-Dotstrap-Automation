# Transcript: Same key + different body is a 409 and charges nothing

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.IdempotencyTest#reusingAKeyForADifferentPurchaseIsRefused` |
| Features | FEAT-IDEMP-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 7 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 10 | `qa-5435c49d-f70a-4d45-afe5-4c25ff6f2e4f` |
| 2 | `POST /v1/auth/token` | 200 | 11 | `qa-ee22ca21-a4d0-406b-8e25-e01671e53907` |
| 3 | `POST /v1/credits/purchases` | 201 | 7 | `qa-a73dad37-152e-4fd4-a892-265eebb56bbb` |
| 4 | `POST /v1/credits/purchases` | 409 | 8 | `qa-48708680-e07e-42f1-af3e-dbc032833f08` |
| 5 | `GET /v1/credits/balance` | 200 | 10 | `qa-a64327c3-c2f1-41fa-b4a3-9bbe8425d7d1` |
| 6 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-661262ac-dca9-45f8-a96f-a72e0615e1c9` |
| 7 | `POST /v1/auth/token` | 401 | 29 | `qa-c1f58efb-2800-46fb-92b1-701662ec9e16` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5435c49d-f70a-4d45-afe5-4c25ff6f2e4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5435c49d-f70a-4d45-afe5-4c25ff6f2e4f
Content-Type: application/json

--- request body ---
{"handle":"qa-03f43edc020d","displayName":"QA 03f43edc020d","password":"****","region":"eu"}

--- response: 201 in 10 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-5435c49d-f70a-4d45-afe5-4c25ff6f2e4f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Location: /v1/accounts/qa-03f43edc020d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_54ac117f-3d3f-4e38-be6f-e648019ad77d","handle":"qa-03f43edc020d","displayName":"QA 03f43edc020d","region":"eu","role":"user","createdAt":"2026-12-29T09:44:21.582875005Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ee22ca21-a4d0-406b-8e25-e01671e53907

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee22ca21-a4d0-406b-8e25-e01671e53907
Content-Type: application/json

--- request body ---
{"handle":"qa-03f43edc020d","password":"****"}

--- response: 200 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee22ca21-a4d0-406b-8e25-e01671e53907
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_54ac117f-3d3f-4e38-be6f-e648019ad77d"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a73dad37-152e-4fd4-a892-265eebb56bbb

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ba31109a28ec4e6ab623ab46983a51a8
X-Correlation-Id: qa-a73dad37-152e-4fd4-a892-265eebb56bbb
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-a73dad37-152e-4fd4-a892-265eebb56bbb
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
Location: /v1/credits/purchases/pur_ee0ae2fb-ccb9-498a-b9b6-8a0627bbed76
Content-Length: 144

{"id":"pur_ee0ae2fb-ccb9-498a-b9b6-8a0627bbed76","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-29T09:44:21.616053662Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-48708680-e07e-42f1-af3e-dbc032833f08

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ba31109a28ec4e6ab623ab46983a51a8
X-Correlation-Id: qa-48708680-e07e-42f1-af3e-dbc032833f08
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 409 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-48708680-e07e-42f1-af3e-dbc032833f08
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 334

{"type":"https://reference-service.example/problems/idempotency-key-reused","title":"Idempotency-Key reused with a different request","status":409,"detail":"This key already completed a different purchase. Use a new key for a new purchase.","instance":"/v1/credits/purchases","correlationId":"qa-48708680-e07e-42f1-af3e-dbc032833f08"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-a64327c3-c2f1-41fa-b4a3-9bbe8425d7d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a64327c3-c2f1-41fa-b4a3-9bbe8425d7d1
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-a64327c3-c2f1-41fa-b4a3-9bbe8425d7d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
Content-Length: 90

{"balance":15,"currency":"credits","accountId":"acc_54ac117f-3d3f-4e38-be6f-e648019ad77d"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-661262ac-dca9-45f8-a96f-a72e0615e1c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-661262ac-dca9-45f8-a96f-a72e0615e1c9
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-661262ac-dca9-45f8-a96f-a72e0615e1c9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 56
RateLimit-Reset: 10
X-Served-Region: eu
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-c1f58efb-2800-46fb-92b1-701662ec9e16

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1f58efb-2800-46fb-92b1-701662ec9e16
Content-Type: application/json

--- request body ---
{"handle":"qa-03f43edc020d","password":"****"}

--- response: 401 in 29 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c1f58efb-2800-46fb-92b1-701662ec9e16
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c1f58efb-2800-46fb-92b1-701662ec9e16"}
```
