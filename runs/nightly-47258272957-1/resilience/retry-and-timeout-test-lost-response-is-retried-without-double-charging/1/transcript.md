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
| 1 | `POST /v1/accounts` | 201 | 13 | `qa-608c96b7-8bbe-48d7-a267-67508ebc51fc` |
| 2 | `POST /v1/auth/token` | 200 | 8 | `qa-89632f33-0f20-48d8-a935-fd01045efe46` |
| 3 | `POST /v1/credits/purchases` | 503 | 19 | `qa-f13303f9-5867-464c-a7a8-e3b46caa4fcd` |
| 4 | `POST /v1/credits/purchases` | 200 | 6 | `qa-27a8b67b-cf2b-4949-a545-3cbf38e78eb0` |
| 5 | `GET /v1/credits/ledger` | 200 | 13 | `qa-8e511afd-df2f-4e51-aeab-3d127618d2dc` |
| 6 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-34f8beab-dfe7-49f4-a42d-55dffc5b3e6e` |
| 7 | `POST /v1/auth/token` | 401 | 4 | `qa-e5ff9538-6d18-40fb-a232-c20de0ea13c3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-608c96b7-8bbe-48d7-a267-67508ebc51fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-608c96b7-8bbe-48d7-a267-67508ebc51fc
Content-Type: application/json

--- request body ---
{"handle":"qa-8d08cc7a9470","displayName":"QA 8d08cc7a9470","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-608c96b7-8bbe-48d7-a267-67508ebc51fc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 10
Location: /v1/accounts/qa-8d08cc7a9470
X-Served-Region: eu
Content-Length: 181

{"id":"acc_36b65ae5-47cf-4e75-aefe-f965c946040b","handle":"qa-8d08cc7a9470","displayName":"QA 8d08cc7a9470","region":"eu","role":"user","createdAt":"2026-12-04T03:19:50.626992942Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-89632f33-0f20-48d8-a935-fd01045efe46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89632f33-0f20-48d8-a935-fd01045efe46
Content-Type: application/json

--- request body ---
{"handle":"qa-8d08cc7a9470","password":"****"}

--- response: 200 in 8 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-89632f33-0f20-48d8-a935-fd01045efe46
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_36b65ae5-47cf-4e75-aefe-f965c946040b"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-f13303f9-5867-464c-a7a8-e3b46caa4fcd

--- request headers ---
Accept: application/json
Idempotency-Key: qa-664859f1ad3f41e381c2be21c53a78ce
X-Fault-Key: 22805718-ddc4-42a1-a665-691cdee20910
X-Fault: drop-response
X-Correlation-Id: qa-f13303f9-5867-464c-a7a8-e3b46caa4fcd
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/problem+json;charset=utf-8
X-Correlation-Id: qa-f13303f9-5867-464c-a7a8-e3b46caa4fcd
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
Location: /v1/credits/purchases/pur_c408cff3-a71d-439c-8138-262ab53ff244
Retry-After: 1
Content-Length: 285

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected: the request completed but the response was lost.","instance":"/v1/credits/purchases","correlationId":"qa-f13303f9-5867-464c-a7a8-e3b46caa4fcd"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-27a8b67b-cf2b-4949-a545-3cbf38e78eb0

--- request headers ---
Accept: application/json
Idempotency-Key: qa-664859f1ad3f41e381c2be21c53a78ce
X-Fault-Key: 22805718-ddc4-42a1-a665-691cdee20910
X-Fault: drop-response
X-Correlation-Id: qa-27a8b67b-cf2b-4949-a545-3cbf38e78eb0
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 6 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-27a8b67b-cf2b-4949-a545-3cbf38e78eb0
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
Location: /v1/credits/purchases/pur_c408cff3-a71d-439c-8138-262ab53ff244
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_c408cff3-a71d-439c-8138-262ab53ff244","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-04T03:19:50.656696033Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-8e511afd-df2f-4e51-aeab-3d127618d2dc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e511afd-df2f-4e51-aeab-3d127618d2dc
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e511afd-df2f-4e51-aeab-3d127618d2dc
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

{"items":[{"id":"led_4f19caa2-5906-49ab-a42d-7fdd2c76b7ae","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-04T03:19:50.627001285Z"},{"id":"led_a343a454-c03f-45a2-aecf-9732df974372","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_c408cff3-a71d-439c-8138-262ab53ff244","createdAt":"2026-12-04T03:19:50.656696033Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-34f8beab-dfe7-49f4-a42d-55dffc5b3e6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34f8beab-dfe7-49f4-a42d-55dffc5b3e6e
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-34f8beab-dfe7-49f4-a42d-55dffc5b3e6e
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
correlation: qa-e5ff9538-6d18-40fb-a232-c20de0ea13c3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5ff9538-6d18-40fb-a232-c20de0ea13c3
Content-Type: application/json

--- request body ---
{"handle":"qa-8d08cc7a9470","password":"****"}

--- response: 401 in 4 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e5ff9538-6d18-40fb-a232-c20de0ea13c3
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e5ff9538-6d18-40fb-a232-c20de0ea13c3"}
```
