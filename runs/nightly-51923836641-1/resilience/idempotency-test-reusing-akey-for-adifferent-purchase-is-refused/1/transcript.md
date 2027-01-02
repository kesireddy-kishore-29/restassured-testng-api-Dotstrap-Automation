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
| 1 | `POST /v1/accounts` | 201 | 6 | `qa-cad4477a-13e2-429e-b911-52d73857fc77` |
| 2 | `POST /v1/auth/token` | 200 | 6 | `qa-4dfdc86c-6ea9-4484-a100-36c83f550ce5` |
| 3 | `POST /v1/credits/purchases` | 201 | 4 | `qa-573181a2-bab5-4905-9917-82fce2705642` |
| 4 | `POST /v1/credits/purchases` | 409 | 4 | `qa-ced54419-dec0-4a10-bd6d-02d005152c69` |
| 5 | `GET /v1/credits/balance` | 200 | 8 | `qa-dd8c9328-0d14-428b-a34a-c3a86fa8e836` |
| 6 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-c8858226-cf21-45a5-969a-8591a312d4ac` |
| 7 | `POST /v1/auth/token` | 401 | 6 | `qa-d0d9de1b-6f13-4169-9afe-68873157c199` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cad4477a-13e2-429e-b911-52d73857fc77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cad4477a-13e2-429e-b911-52d73857fc77
Content-Type: application/json

--- request body ---
{"handle":"qa-38cb11af6738","displayName":"QA 38cb11af6738","password":"****","region":"eu"}

--- response: 201 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-cad4477a-13e2-429e-b911-52d73857fc77
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Location: /v1/accounts/qa-38cb11af6738
X-Served-Region: eu
Content-Length: 181

{"id":"acc_68ae04d6-f24c-4f7f-902f-d1550ca23011","handle":"qa-38cb11af6738","displayName":"QA 38cb11af6738","region":"eu","role":"user","createdAt":"2026-12-26T08:47:55.904454303Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-4dfdc86c-6ea9-4484-a100-36c83f550ce5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4dfdc86c-6ea9-4484-a100-36c83f550ce5
Content-Type: application/json

--- request body ---
{"handle":"qa-38cb11af6738","password":"****"}

--- response: 200 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-4dfdc86c-6ea9-4484-a100-36c83f550ce5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_68ae04d6-f24c-4f7f-902f-d1550ca23011"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-573181a2-bab5-4905-9917-82fce2705642

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ce3f6f8fa23d4861a8445df96b9731d2
X-Correlation-Id: qa-573181a2-bab5-4905-9917-82fce2705642
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 4 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-573181a2-bab5-4905-9917-82fce2705642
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
Location: /v1/credits/purchases/pur_dc12cfc1-6249-4238-b8f4-12ec292b30eb
Content-Length: 144

{"id":"pur_dc12cfc1-6249-4238-b8f4-12ec292b30eb","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-26T08:47:55.922684673Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ced54419-dec0-4a10-bd6d-02d005152c69

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ce3f6f8fa23d4861a8445df96b9731d2
X-Correlation-Id: qa-ced54419-dec0-4a10-bd6d-02d005152c69
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 409 in 4 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ced54419-dec0-4a10-bd6d-02d005152c69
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

{"type":"https://reference-service.example/problems/idempotency-key-reused","title":"Idempotency-Key reused with a different request","status":409,"detail":"This key already completed a different purchase. Use a new key for a new purchase.","instance":"/v1/credits/purchases","correlationId":"qa-ced54419-dec0-4a10-bd6d-02d005152c69"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-dd8c9328-0d14-428b-a34a-c3a86fa8e836

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd8c9328-0d14-428b-a34a-c3a86fa8e836
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-dd8c9328-0d14-428b-a34a-c3a86fa8e836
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

{"balance":15,"currency":"credits","accountId":"acc_68ae04d6-f24c-4f7f-902f-d1550ca23011"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c8858226-cf21-45a5-969a-8591a312d4ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8858226-cf21-45a5-969a-8591a312d4ac
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c8858226-cf21-45a5-969a-8591a312d4ac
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
correlation: qa-d0d9de1b-6f13-4169-9afe-68873157c199

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0d9de1b-6f13-4169-9afe-68873157c199
Content-Type: application/json

--- request body ---
{"handle":"qa-38cb11af6738","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d0d9de1b-6f13-4169-9afe-68873157c199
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d0d9de1b-6f13-4169-9afe-68873157c199"}
```
