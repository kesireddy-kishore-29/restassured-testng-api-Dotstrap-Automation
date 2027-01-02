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
| 1 | `POST /v1/accounts` | 201 | 9 | `qa-06f97a28-4442-41ca-bd24-d14cef14ec5e` |
| 2 | `POST /v1/auth/token` | 200 | 9 | `qa-2ee7dd6d-57e5-4969-bd9f-7a327679334f` |
| 3 | `POST /v1/credits/purchases` | 201 | 9 | `qa-a4aae3aa-0e00-4d63-9dec-4621bb278a7d` |
| 4 | `POST /v1/credits/purchases` | 409 | 6 | `qa-921c297d-994e-4b3f-9395-bed3962dbb75` |
| 5 | `GET /v1/credits/balance` | 200 | 4 | `qa-a270d5d6-ee8c-43fa-9a62-0028cd97fb21` |
| 6 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-388674d9-df49-450d-9cf7-07b12519b423` |
| 7 | `POST /v1/auth/token` | 401 | 9 | `qa-c3c411c7-2fcc-4885-859c-839291611ce5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-06f97a28-4442-41ca-bd24-d14cef14ec5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-06f97a28-4442-41ca-bd24-d14cef14ec5e
Content-Type: application/json

--- request body ---
{"handle":"qa-74664520625c","displayName":"QA 74664520625c","password":"****","region":"eu"}

--- response: 201 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-06f97a28-4442-41ca-bd24-d14cef14ec5e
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
Location: /v1/accounts/qa-74664520625c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_748e4f6b-5066-4a7a-822f-40ef9f9a4042","handle":"qa-74664520625c","displayName":"QA 74664520625c","region":"eu","role":"user","createdAt":"2026-12-30T09:31:21.806032860Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-2ee7dd6d-57e5-4969-bd9f-7a327679334f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ee7dd6d-57e5-4969-bd9f-7a327679334f
Content-Type: application/json

--- request body ---
{"handle":"qa-74664520625c","password":"****"}

--- response: 200 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ee7dd6d-57e5-4969-bd9f-7a327679334f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_748e4f6b-5066-4a7a-822f-40ef9f9a4042"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a4aae3aa-0e00-4d63-9dec-4621bb278a7d

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b5c2713f72c9429c9e21397e0e3beba9
X-Correlation-Id: qa-a4aae3aa-0e00-4d63-9dec-4621bb278a7d
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4aae3aa-0e00-4d63-9dec-4621bb278a7d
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
Location: /v1/credits/purchases/pur_cd1fe921-e043-439d-b2b3-90c6272cfce7
Content-Length: 144

{"id":"pur_cd1fe921-e043-439d-b2b3-90c6272cfce7","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-30T09:31:21.838515162Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-921c297d-994e-4b3f-9395-bed3962dbb75

--- request headers ---
Accept: application/json
Idempotency-Key: qa-b5c2713f72c9429c9e21397e0e3beba9
X-Correlation-Id: qa-921c297d-994e-4b3f-9395-bed3962dbb75
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 409 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-921c297d-994e-4b3f-9395-bed3962dbb75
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

{"type":"https://reference-service.example/problems/idempotency-key-reused","title":"Idempotency-Key reused with a different request","status":409,"detail":"This key already completed a different purchase. Use a new key for a new purchase.","instance":"/v1/credits/purchases","correlationId":"qa-921c297d-994e-4b3f-9395-bed3962dbb75"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-a270d5d6-ee8c-43fa-9a62-0028cd97fb21

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a270d5d6-ee8c-43fa-9a62-0028cd97fb21
Content-Type: application/json

--- response: 200 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-a270d5d6-ee8c-43fa-9a62-0028cd97fb21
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

{"balance":15,"currency":"credits","accountId":"acc_748e4f6b-5066-4a7a-822f-40ef9f9a4042"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-388674d9-df49-450d-9cf7-07b12519b423

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-388674d9-df49-450d-9cf7-07b12519b423
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-388674d9-df49-450d-9cf7-07b12519b423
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
correlation: qa-c3c411c7-2fcc-4885-859c-839291611ce5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3c411c7-2fcc-4885-859c-839291611ce5
Content-Type: application/json

--- request body ---
{"handle":"qa-74664520625c","password":"****"}

--- response: 401 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c3c411c7-2fcc-4885-859c-839291611ce5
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c3c411c7-2fcc-4885-859c-839291611ce5"}
```
