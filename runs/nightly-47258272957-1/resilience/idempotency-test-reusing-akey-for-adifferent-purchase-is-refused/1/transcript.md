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
| 1 | `POST /v1/accounts` | 201 | 310 | `qa-b0389ab3-2d85-41e6-8256-110236959dca` |
| 2 | `POST /v1/auth/token` | 200 | 49 | `qa-2902549c-4fc6-4bfb-acd6-adea975486ae` |
| 3 | `POST /v1/credits/purchases` | 201 | 44 | `qa-85514483-f8b0-4d05-811e-2a5c23bae7d7` |
| 4 | `POST /v1/credits/purchases` | 409 | 25 | `qa-702511ba-b1a7-432b-9e9a-ac50a6939582` |
| 5 | `GET /v1/credits/balance` | 200 | 5 | `qa-6aa38dd9-6dbd-45e0-942b-3f41aefdba97` |
| 6 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-0e81b7e0-81e2-4b79-8803-2a5f89685142` |
| 7 | `POST /v1/auth/token` | 401 | 5 | `qa-9fc48335-775b-43bd-9d65-ecbef3240b2e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b0389ab3-2d85-41e6-8256-110236959dca

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0389ab3-2d85-41e6-8256-110236959dca
Content-Type: application/json

--- request body ---
{"handle":"qa-073ab2a3e95c","displayName":"QA 073ab2a3e95c","password":"****","region":"eu"}

--- response: 201 in 310 ms ---
Date: Fri, 04 Dec 2026 03:19:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-b0389ab3-2d85-41e6-8256-110236959dca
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
Location: /v1/accounts/qa-073ab2a3e95c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ee9d078a-7d00-43ef-b71b-44c66dddade3","handle":"qa-073ab2a3e95c","displayName":"QA 073ab2a3e95c","region":"eu","role":"user","createdAt":"2026-12-04T03:19:49.793570230Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-2902549c-4fc6-4bfb-acd6-adea975486ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2902549c-4fc6-4bfb-acd6-adea975486ae
Content-Type: application/json

--- request body ---
{"handle":"qa-073ab2a3e95c","password":"****"}

--- response: 200 in 49 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-2902549c-4fc6-4bfb-acd6-adea975486ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ee9d078a-7d00-43ef-b71b-44c66dddade3"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-85514483-f8b0-4d05-811e-2a5c23bae7d7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-408ec10c91fa45cfaa228c690486e200
X-Correlation-Id: qa-85514483-f8b0-4d05-811e-2a5c23bae7d7
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 44 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-85514483-f8b0-4d05-811e-2a5c23bae7d7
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
Location: /v1/credits/purchases/pur_1fb76168-07be-4e28-a4a2-9885b85f64ee
Content-Length: 144

{"id":"pur_1fb76168-07be-4e28-a4a2-9885b85f64ee","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-04T03:19:50.239174915Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-702511ba-b1a7-432b-9e9a-ac50a6939582

--- request headers ---
Accept: application/json
Idempotency-Key: qa-408ec10c91fa45cfaa228c690486e200
X-Correlation-Id: qa-702511ba-b1a7-432b-9e9a-ac50a6939582
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 409 in 25 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-702511ba-b1a7-432b-9e9a-ac50a6939582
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

{"type":"https://reference-service.example/problems/idempotency-key-reused","title":"Idempotency-Key reused with a different request","status":409,"detail":"This key already completed a different purchase. Use a new key for a new purchase.","instance":"/v1/credits/purchases","correlationId":"qa-702511ba-b1a7-432b-9e9a-ac50a6939582"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-6aa38dd9-6dbd-45e0-942b-3f41aefdba97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6aa38dd9-6dbd-45e0-942b-3f41aefdba97
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-6aa38dd9-6dbd-45e0-942b-3f41aefdba97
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

{"balance":15,"currency":"credits","accountId":"acc_ee9d078a-7d00-43ef-b71b-44c66dddade3"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0e81b7e0-81e2-4b79-8803-2a5f89685142

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e81b7e0-81e2-4b79-8803-2a5f89685142
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0e81b7e0-81e2-4b79-8803-2a5f89685142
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
correlation: qa-9fc48335-775b-43bd-9d65-ecbef3240b2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9fc48335-775b-43bd-9d65-ecbef3240b2e
Content-Type: application/json

--- request body ---
{"handle":"qa-073ab2a3e95c","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9fc48335-775b-43bd-9d65-ecbef3240b2e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9fc48335-775b-43bd-9d65-ecbef3240b2e"}
```
