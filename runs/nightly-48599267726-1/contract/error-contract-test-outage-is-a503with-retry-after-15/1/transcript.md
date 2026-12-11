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
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-c7bcd63b-cbed-4b97-9895-a77cbdf07089` |
| 2 | `POST /v1/accounts` | 201 | 14 | `qa-4f7bbc30-b6cf-4313-b8d2-25892d82a973` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-a7bc2bc6-8424-4a31-acc3-4526ca890df0` |
| 4 | `POST /v1/conversations` | 201 | 38 | `qa-f836cd4e-0723-4165-a5e9-6468efb3ea47` |
| 5 | `POST /v1/credits/purchases` | 503 | 10 | `qa-d5c5a6dc-fd9f-4188-a30e-4db34226289d` |
| 6 | `POST /v1/auth/token` | 200 | 49 | `qa-7e05e0d8-57b2-4e1c-be90-ee3331263f41` |
| 7 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-1e7579aa-c03d-47b1-9b9b-7bc7d806914e` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-5625f7a3-6ee6-4ebe-9ec0-0312cb93914b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-bcac1a8a-f7c8-40d0-81c2-4a85527a678a` |
| 10 | `POST /v1/auth/token` | 401 | 8 | `qa-6b8492bb-d7e5-4221-a33b-966c27659918` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c7bcd63b-cbed-4b97-9895-a77cbdf07089

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7bcd63b-cbed-4b97-9895-a77cbdf07089
Content-Type: application/json

--- request body ---
{"handle":"qa-bb5e6dff5db3","displayName":"QA bb5e6dff5db3","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-c7bcd63b-cbed-4b97-9895-a77cbdf07089
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 361
RateLimit-Reset: 6
Location: /v1/accounts/qa-bb5e6dff5db3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_41e233d1-0c7c-4576-a416-cfa49c449d32","handle":"qa-bb5e6dff5db3","displayName":"QA bb5e6dff5db3","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.589568593Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4f7bbc30-b6cf-4313-b8d2-25892d82a973

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f7bbc30-b6cf-4313-b8d2-25892d82a973
Content-Type: application/json

--- request body ---
{"handle":"qa-bae21bc50cd0","displayName":"QA bae21bc50cd0","password":"****","region":"eu"}

--- response: 201 in 14 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-4f7bbc30-b6cf-4313-b8d2-25892d82a973
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 356
RateLimit-Reset: 6
Location: /v1/accounts/qa-bae21bc50cd0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_023c3278-99b7-4e79-b5ca-eeb9f0c91e5c","handle":"qa-bae21bc50cd0","displayName":"QA bae21bc50cd0","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.619384690Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a7bc2bc6-8424-4a31-acc3-4526ca890df0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a7bc2bc6-8424-4a31-acc3-4526ca890df0
Content-Type: application/json

--- request body ---
{"handle":"qa-bb5e6dff5db3","password":"****"}

--- response: 200 in 37 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-a7bc2bc6-8424-4a31-acc3-4526ca890df0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 349
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_41e233d1-0c7c-4576-a416-cfa49c449d32"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f836cd4e-0723-4165-a5e9-6468efb3ea47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f836cd4e-0723-4165-a5e9-6468efb3ea47
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-bae21bc50cd0","subject":"Error contract","message":"Hi"}

--- response: 201 in 38 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-f836cd4e-0723-4165-a5e9-6468efb3ea47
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
Location: /v1/conversations/cnv_fc1ba82d-39b1-4c1d-891b-8be55134495f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_fc1ba82d-39b1-4c1d-891b-8be55134495f","subject":"Error contract","status":"open","region":"eu","participants":["qa-bb5e6dff5db3","qa-bae21bc50cd0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:22.719680485Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d5c5a6dc-fd9f-4188-a30e-4db34226289d

--- request headers ---
Accept: application/json
X-Fault-Key: 2563e400-5770-4fb3-99d3-afdde9100dca
X-Fault: unavailable-once
Idempotency-Key: qa-290c515021d9465dbb0f046ae30f3759
X-Correlation-Id: qa-d5c5a6dc-fd9f-4188-a30e-4db34226289d
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 10 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d5c5a6dc-fd9f-4188-a30e-4db34226289d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 265

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/purchases","correlationId":"qa-d5c5a6dc-fd9f-4188-a30e-4db34226289d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7e05e0d8-57b2-4e1c-be90-ee3331263f41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7e05e0d8-57b2-4e1c-be90-ee3331263f41
Content-Type: application/json

--- request body ---
{"handle":"qa-bae21bc50cd0","password":"****"}

--- response: 200 in 49 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-7e05e0d8-57b2-4e1c-be90-ee3331263f41
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 339
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_023c3278-99b7-4e79-b5ca-eeb9f0c91e5c"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1e7579aa-c03d-47b1-9b9b-7bc7d806914e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e7579aa-c03d-47b1-9b9b-7bc7d806914e
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1e7579aa-c03d-47b1-9b9b-7bc7d806914e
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
correlation: qa-5625f7a3-6ee6-4ebe-9ec0-0312cb93914b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5625f7a3-6ee6-4ebe-9ec0-0312cb93914b
Content-Type: application/json

--- request body ---
{"handle":"qa-bae21bc50cd0","password":"****"}

--- response: 401 in 14 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5625f7a3-6ee6-4ebe-9ec0-0312cb93914b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 331
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5625f7a3-6ee6-4ebe-9ec0-0312cb93914b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bcac1a8a-f7c8-40d0-81c2-4a85527a678a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcac1a8a-f7c8-40d0-81c2-4a85527a678a
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bcac1a8a-f7c8-40d0-81c2-4a85527a678a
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
correlation: qa-6b8492bb-d7e5-4221-a33b-966c27659918

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b8492bb-d7e5-4221-a33b-966c27659918
Content-Type: application/json

--- request body ---
{"handle":"qa-bb5e6dff5db3","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6b8492bb-d7e5-4221-a33b-966c27659918
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 324
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6b8492bb-d7e5-4221-a33b-966c27659918"}
```
