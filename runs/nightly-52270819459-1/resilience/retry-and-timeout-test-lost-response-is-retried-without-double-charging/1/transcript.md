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
| 1 | `POST /v1/accounts` | 201 | 335 | `qa-176c6c2b-8836-4ce4-bbe0-c29d5055a233` |
| 2 | `POST /v1/auth/token` | 200 | 65 | `qa-71d16426-6db8-4309-9226-4c3e480e5599` |
| 3 | `POST /v1/credits/purchases` | 503 | 80 | `qa-9e3cdab2-501b-4af8-9cea-6b249f7e268e` |
| 4 | `POST /v1/credits/purchases` | 200 | 8 | `qa-acc528b3-7b81-4dc5-80c6-311fc1786509` |
| 5 | `GET /v1/credits/ledger` | 200 | 11 | `qa-b1aca194-74fb-493f-acc6-70a92bedb8be` |
| 6 | `DELETE /v1/accounts/me` | 204 | 2 | `qa-50e6c7ca-5a56-4908-8c22-f1907e954743` |
| 7 | `POST /v1/auth/token` | 401 | 2 | `qa-8ed2a6e3-ced9-4cbb-bf05-34a215382fc4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-176c6c2b-8836-4ce4-bbe0-c29d5055a233

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-176c6c2b-8836-4ce4-bbe0-c29d5055a233
Content-Type: application/json

--- request body ---
{"handle":"qa-f6947a708787","displayName":"QA f6947a708787","password":"****","region":"eu"}

--- response: 201 in 335 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-176c6c2b-8836-4ce4-bbe0-c29d5055a233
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
Location: /v1/accounts/qa-f6947a708787
X-Served-Region: eu
Content-Length: 181

{"id":"acc_18b91a03-f3bb-40d7-9d7a-9db1b51a32a1","handle":"qa-f6947a708787","displayName":"QA f6947a708787","region":"eu","role":"user","createdAt":"2026-12-28T09:57:29.072212040Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-71d16426-6db8-4309-9226-4c3e480e5599

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71d16426-6db8-4309-9226-4c3e480e5599
Content-Type: application/json

--- request body ---
{"handle":"qa-f6947a708787","password":"****"}

--- response: 200 in 65 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-71d16426-6db8-4309-9226-4c3e480e5599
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_18b91a03-f3bb-40d7-9d7a-9db1b51a32a1"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9e3cdab2-501b-4af8-9cea-6b249f7e268e

--- request headers ---
Accept: application/json
X-Fault: drop-response
X-Fault-Key: 2035cfff-7730-46cf-89b3-ed3c7f025934
Idempotency-Key: qa-bb1eaf9c9d784be4815151cd24baf1c1
X-Correlation-Id: qa-9e3cdab2-501b-4af8-9cea-6b249f7e268e
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 503 in 80 ms ---
Date: Mon, 28 Dec 2026 09:57:29 GMT
Content-Type: application/problem+json;charset=utf-8
X-Correlation-Id: qa-9e3cdab2-501b-4af8-9cea-6b249f7e268e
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
Location: /v1/credits/purchases/pur_2b9d0ee5-ec11-4f26-89fe-83c776aa5550
Retry-After: 1
Content-Length: 285

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected: the request completed but the response was lost.","instance":"/v1/credits/purchases","correlationId":"qa-9e3cdab2-501b-4af8-9cea-6b249f7e268e"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-acc528b3-7b81-4dc5-80c6-311fc1786509

--- request headers ---
Accept: application/json
X-Fault: drop-response
X-Fault-Key: 2035cfff-7730-46cf-89b3-ed3c7f025934
Idempotency-Key: qa-bb1eaf9c9d784be4815151cd24baf1c1
X-Correlation-Id: qa-acc528b3-7b81-4dc5-80c6-311fc1786509
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 8 ms ---
Date: Mon, 28 Dec 2026 09:57:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-acc528b3-7b81-4dc5-80c6-311fc1786509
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
Location: /v1/credits/purchases/pur_2b9d0ee5-ec11-4f26-89fe-83c776aa5550
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_2b9d0ee5-ec11-4f26-89fe-83c776aa5550","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-28T09:57:29.604683491Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-b1aca194-74fb-493f-acc6-70a92bedb8be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b1aca194-74fb-493f-acc6-70a92bedb8be
Content-Type: application/json

--- response: 200 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:30 GMT
Content-Type: application/json
X-Correlation-Id: qa-b1aca194-74fb-493f-acc6-70a92bedb8be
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

{"items":[{"id":"led_1996c19c-7e11-4952-a3fa-0cff8e5b0c1e","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-28T09:57:29.072227138Z"},{"id":"led_7da3138c-9350-4ab7-9fd6-328136c5ddbf","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_2b9d0ee5-ec11-4f26-89fe-83c776aa5550","createdAt":"2026-12-28T09:57:29.604683491Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-50e6c7ca-5a56-4908-8c22-f1907e954743

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50e6c7ca-5a56-4908-8c22-f1907e954743
Content-Type: application/json

--- response: 204 in 2 ms ---
Date: Mon, 28 Dec 2026 09:57:30 GMT
Content-Type: text/plain
X-Correlation-Id: qa-50e6c7ca-5a56-4908-8c22-f1907e954743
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
correlation: qa-8ed2a6e3-ced9-4cbb-bf05-34a215382fc4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ed2a6e3-ced9-4cbb-bf05-34a215382fc4
Content-Type: application/json

--- request body ---
{"handle":"qa-f6947a708787","password":"****"}

--- response: 401 in 2 ms ---
Date: Mon, 28 Dec 2026 09:57:30 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8ed2a6e3-ced9-4cbb-bf05-34a215382fc4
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8ed2a6e3-ced9-4cbb-bf05-34a215382fc4"}
```
