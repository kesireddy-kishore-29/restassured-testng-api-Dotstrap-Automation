# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/credits/purchases]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[15]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 57 | `qa-1cf839a9-1a19-48b9-a160-827dba675464` |
| 2 | `POST /v1/accounts` | 201 | 56 | `qa-2c9aaea6-85ec-4de5-b087-bb66e726182d` |
| 3 | `POST /v1/auth/token` | 200 | 42 | `qa-8affd1a4-9663-4864-aa39-7789a24bf7e1` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-176ed8a7-a850-44c0-8d16-d5034d567af5` |
| 5 | `POST /v1/credits/purchases` | 503 | 22 | `qa-2c55c432-477b-483f-893f-0678fa653b43` |
| 6 | `POST /v1/auth/token` | 200 | 36 | `qa-a664061a-417d-4b1d-b22c-da1456c61d91` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-847d058a-166a-4947-8898-16cc54c9fe30` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-ecc87848-1af7-414f-9d83-203c1367720e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-1c236ceb-b0b6-45c7-88b2-f84706acdbd6` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-fc9b3a28-ca4c-4835-ba7d-266c37a1ddb9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1cf839a9-1a19-48b9-a160-827dba675464

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1cf839a9-1a19-48b9-a160-827dba675464
Content-Type: application/json

--- request body ---
{"handle":"qa-9af201baae7b","displayName":"QA 9af201baae7b","password":"****","region":"eu"}

--- response: 201 in 57 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-1cf839a9-1a19-48b9-a160-827dba675464
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 354
RateLimit-Reset: 6
Location: /v1/accounts/qa-9af201baae7b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_275d55ec-41d0-4805-b5da-ca716f1f9e35","handle":"qa-9af201baae7b","displayName":"QA 9af201baae7b","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.170359289Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2c9aaea6-85ec-4de5-b087-bb66e726182d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2c9aaea6-85ec-4de5-b087-bb66e726182d
Content-Type: application/json

--- request body ---
{"handle":"qa-7b41d1e358f2","displayName":"QA 7b41d1e358f2","password":"****","region":"eu"}

--- response: 201 in 56 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-2c9aaea6-85ec-4de5-b087-bb66e726182d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 347
RateLimit-Reset: 6
Location: /v1/accounts/qa-7b41d1e358f2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_99747ea6-8f58-41a3-ae47-c1185e949b13","handle":"qa-7b41d1e358f2","displayName":"QA 7b41d1e358f2","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.246099137Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8affd1a4-9663-4864-aa39-7789a24bf7e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8affd1a4-9663-4864-aa39-7789a24bf7e1
Content-Type: application/json

--- request body ---
{"handle":"qa-9af201baae7b","password":"****"}

--- response: 200 in 42 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-8affd1a4-9663-4864-aa39-7789a24bf7e1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 341
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_275d55ec-41d0-4805-b5da-ca716f1f9e35"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-176ed8a7-a850-44c0-8d16-d5034d567af5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-176ed8a7-a850-44c0-8d16-d5034d567af5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7b41d1e358f2","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-176ed8a7-a850-44c0-8d16-d5034d567af5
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
Location: /v1/conversations/cnv_75a1ed8e-81b0-491a-86db-3303c615f7b8
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_75a1ed8e-81b0-491a-86db-3303c615f7b8","subject":"Error contract","status":"open","region":"eu","participants":["qa-9af201baae7b","qa-7b41d1e358f2"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:43.320631207Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-2c55c432-477b-483f-893f-0678fa653b43

--- request headers ---
Accept: application/json
X-Fault-Key: 775e3298-2dc2-4c8c-af63-e2d66037ed96
Idempotency-Key: qa-c2e55f5704ad4c5f824895ff9e617d13
X-Fault: unavailable-once
X-Correlation-Id: qa-2c55c432-477b-483f-893f-0678fa653b43
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 22 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2c55c432-477b-483f-893f-0678fa653b43
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 265

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/purchases","correlationId":"qa-2c55c432-477b-483f-893f-0678fa653b43"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a664061a-417d-4b1d-b22c-da1456c61d91

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a664061a-417d-4b1d-b22c-da1456c61d91
Content-Type: application/json

--- request body ---
{"handle":"qa-7b41d1e358f2","password":"****"}

--- response: 200 in 36 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-a664061a-417d-4b1d-b22c-da1456c61d91
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 329
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_99747ea6-8f58-41a3-ae47-c1185e949b13"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-847d058a-166a-4947-8898-16cc54c9fe30

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-847d058a-166a-4947-8898-16cc54c9fe30
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-847d058a-166a-4947-8898-16cc54c9fe30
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
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-ecc87848-1af7-414f-9d83-203c1367720e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecc87848-1af7-414f-9d83-203c1367720e
Content-Type: application/json

--- request body ---
{"handle":"qa-7b41d1e358f2","password":"****"}

--- response: 401 in 11 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ecc87848-1af7-414f-9d83-203c1367720e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 320
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ecc87848-1af7-414f-9d83-203c1367720e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1c236ceb-b0b6-45c7-88b2-f84706acdbd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c236ceb-b0b6-45c7-88b2-f84706acdbd6
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1c236ceb-b0b6-45c7-88b2-f84706acdbd6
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
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-fc9b3a28-ca4c-4835-ba7d-266c37a1ddb9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc9b3a28-ca4c-4835-ba7d-266c37a1ddb9
Content-Type: application/json

--- request body ---
{"handle":"qa-9af201baae7b","password":"****"}

--- response: 401 in 14 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fc9b3a28-ca4c-4835-ba7d-266c37a1ddb9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 312
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fc9b3a28-ca4c-4835-ba7d-266c37a1ddb9"}
```
