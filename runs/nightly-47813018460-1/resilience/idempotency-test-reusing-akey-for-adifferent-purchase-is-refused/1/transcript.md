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
| 1 | `POST /v1/accounts` | 201 | 448 | `qa-7954a2a2-7561-4b80-989a-9049c84b3361` |
| 2 | `POST /v1/auth/token` | 200 | 69 | `qa-33edadf9-d5dc-438e-9ac9-1988a0d2bad5` |
| 3 | `POST /v1/credits/purchases` | 201 | 65 | `qa-0f414998-f2b2-44db-b3ba-0aa0dec887fe` |
| 4 | `POST /v1/credits/purchases` | 409 | 50 | `qa-83b2157c-806f-402d-a6c6-a565c3fcac85` |
| 5 | `GET /v1/credits/balance` | 200 | 12 | `qa-4642aecf-c124-4c29-a21f-65c921638234` |
| 6 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-95b6940a-7ef2-45e3-9aac-2321f1f9bd17` |
| 7 | `POST /v1/auth/token` | 401 | 9 | `qa-2fa40eee-0f25-4797-bca0-95ee9a75e854` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7954a2a2-7561-4b80-989a-9049c84b3361

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7954a2a2-7561-4b80-989a-9049c84b3361
Content-Type: application/json

--- request body ---
{"handle":"qa-4afa56e4a8e5","displayName":"QA 4afa56e4a8e5","password":"****","region":"eu"}

--- response: 201 in 448 ms ---
Date: Mon, 07 Dec 2026 11:44:44 GMT
Content-Type: application/json
X-Correlation-Id: qa-7954a2a2-7561-4b80-989a-9049c84b3361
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
Location: /v1/accounts/qa-4afa56e4a8e5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8028e574-ab60-4c59-b5f7-e21e9bd3277b","handle":"qa-4afa56e4a8e5","displayName":"QA 4afa56e4a8e5","region":"eu","role":"user","createdAt":"2026-12-07T11:44:44.701431858Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-33edadf9-d5dc-438e-9ac9-1988a0d2bad5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33edadf9-d5dc-438e-9ac9-1988a0d2bad5
Content-Type: application/json

--- request body ---
{"handle":"qa-4afa56e4a8e5","password":"****"}

--- response: 200 in 69 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-33edadf9-d5dc-438e-9ac9-1988a0d2bad5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8028e574-ab60-4c59-b5f7-e21e9bd3277b"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-0f414998-f2b2-44db-b3ba-0aa0dec887fe

--- request headers ---
Accept: application/json
Idempotency-Key: qa-f0d84efe5f184a90a035f993e4f7c558
X-Correlation-Id: qa-0f414998-f2b2-44db-b3ba-0aa0dec887fe
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 65 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f414998-f2b2-44db-b3ba-0aa0dec887fe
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
Location: /v1/credits/purchases/pur_52eae409-2d1e-465f-b00b-3de0029f0e8e
Content-Length: 144

{"id":"pur_52eae409-2d1e-465f-b00b-3de0029f0e8e","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-07T11:44:45.348804207Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-83b2157c-806f-402d-a6c6-a565c3fcac85

--- request headers ---
Accept: application/json
Idempotency-Key: qa-f0d84efe5f184a90a035f993e4f7c558
X-Correlation-Id: qa-83b2157c-806f-402d-a6c6-a565c3fcac85
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 409 in 50 ms ---
Date: Mon, 07 Dec 2026 11:44:45 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-83b2157c-806f-402d-a6c6-a565c3fcac85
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

{"type":"https://reference-service.example/problems/idempotency-key-reused","title":"Idempotency-Key reused with a different request","status":409,"detail":"This key already completed a different purchase. Use a new key for a new purchase.","instance":"/v1/credits/purchases","correlationId":"qa-83b2157c-806f-402d-a6c6-a565c3fcac85"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-4642aecf-c124-4c29-a21f-65c921638234

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4642aecf-c124-4c29-a21f-65c921638234
Content-Type: application/json

--- response: 200 in 12 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: application/json
X-Correlation-Id: qa-4642aecf-c124-4c29-a21f-65c921638234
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
Content-Length: 90

{"balance":15,"currency":"credits","accountId":"acc_8028e574-ab60-4c59-b5f7-e21e9bd3277b"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-95b6940a-7ef2-45e3-9aac-2321f1f9bd17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95b6940a-7ef2-45e3-9aac-2321f1f9bd17
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: text/plain
X-Correlation-Id: qa-95b6940a-7ef2-45e3-9aac-2321f1f9bd17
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
correlation: qa-2fa40eee-0f25-4797-bca0-95ee9a75e854

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fa40eee-0f25-4797-bca0-95ee9a75e854
Content-Type: application/json

--- request body ---
{"handle":"qa-4afa56e4a8e5","password":"****"}

--- response: 401 in 9 ms ---
Date: Mon, 07 Dec 2026 11:44:46 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2fa40eee-0f25-4797-bca0-95ee9a75e854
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2fa40eee-0f25-4797-bca0-95ee9a75e854"}
```
