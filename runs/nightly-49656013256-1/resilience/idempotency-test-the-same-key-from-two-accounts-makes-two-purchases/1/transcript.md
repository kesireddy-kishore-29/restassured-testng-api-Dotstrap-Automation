# Transcript: Keys are scoped per account

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.IdempotencyTest#theSameKeyFromTwoAccountsMakesTwoPurchases` |
| Features | FEAT-IDEMP-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 469 | `qa-656115a0-a695-4f97-8525-4ea8f9d39791` |
| 2 | `POST /v1/accounts` | 201 | 70 | `qa-baef6173-cd2a-4bd0-9329-08cd306ea99b` |
| 3 | `POST /v1/auth/token` | 200 | 24 | `qa-9d060ab9-572c-43c4-9083-ba445a75f875` |
| 4 | `POST /v1/credits/purchases` | 201 | 56 | `qa-c065d2d3-5539-4d76-a3d4-6d3fb19e6eb8` |
| 5 | `POST /v1/auth/token` | 200 | 27 | `qa-0179b8ab-0b8f-4d8f-8ebf-890e5b9c60de` |
| 6 | `POST /v1/credits/purchases` | 201 | 10 | `qa-4520186e-2ab8-44fb-85d6-2c028ae2980f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 35 | `qa-1ae99200-7e9d-4abc-9831-1dd3145a0168` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-cab3f1e0-8bba-4be6-a536-31cb4b717748` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-8606ac58-5f83-4f2f-822f-3f4e66f9d6a8` |
| 10 | `POST /v1/auth/token` | 401 | 29 | `qa-e0afca30-bcd8-4135-b7cb-ff0296e7d538` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-656115a0-a695-4f97-8525-4ea8f9d39791

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-656115a0-a695-4f97-8525-4ea8f9d39791
Content-Type: application/json

--- request body ---
{"handle":"qa-a3de007128ac","displayName":"QA a3de007128ac","password":"****","region":"eu"}

--- response: 201 in 469 ms ---
Date: Tue, 15 Dec 2026 21:50:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-656115a0-a695-4f97-8525-4ea8f9d39791
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-a3de007128ac
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1691857f-6519-4783-9e6a-d6723fb2c17a","handle":"qa-a3de007128ac","displayName":"QA a3de007128ac","region":"eu","role":"user","createdAt":"2026-12-15T21:50:23.843304212Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-baef6173-cd2a-4bd0-9329-08cd306ea99b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-baef6173-cd2a-4bd0-9329-08cd306ea99b
Content-Type: application/json

--- request body ---
{"handle":"qa-8bb0eebf22be","displayName":"QA 8bb0eebf22be","password":"****","region":"us"}

--- response: 201 in 70 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-baef6173-cd2a-4bd0-9329-08cd306ea99b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 595
RateLimit-Reset: 10
Location: /v1/accounts/qa-8bb0eebf22be
X-Served-Region: us
Content-Length: 181

{"id":"acc_016aa28c-edb0-447b-9f6a-93e1a3646aab","handle":"qa-8bb0eebf22be","displayName":"QA 8bb0eebf22be","region":"us","role":"user","createdAt":"2026-12-15T21:50:24.266518577Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9d060ab9-572c-43c4-9083-ba445a75f875

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d060ab9-572c-43c4-9083-ba445a75f875
Content-Type: application/json

--- request body ---
{"handle":"qa-a3de007128ac","password":"****"}

--- response: 200 in 24 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d060ab9-572c-43c4-9083-ba445a75f875
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1691857f-6519-4783-9e6a-d6723fb2c17a"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c065d2d3-5539-4d76-a3d4-6d3fb19e6eb8

--- request headers ---
Accept: application/json
Idempotency-Key: qa-daa382ff06b2413ba57589c9a3a3f7e8
X-Correlation-Id: qa-c065d2d3-5539-4d76-a3d4-6d3fb19e6eb8
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 56 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-c065d2d3-5539-4d76-a3d4-6d3fb19e6eb8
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
Location: /v1/credits/purchases/pur_c3c925cf-496d-4fb1-8760-b613c18f98c8
Content-Length: 144

{"id":"pur_c3c925cf-496d-4fb1-8760-b613c18f98c8","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-15T21:50:24.418124870Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-0179b8ab-0b8f-4d8f-8ebf-890e5b9c60de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0179b8ab-0b8f-4d8f-8ebf-890e5b9c60de
Content-Type: application/json

--- request body ---
{"handle":"qa-8bb0eebf22be","password":"****"}

--- response: 200 in 27 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-0179b8ab-0b8f-4d8f-8ebf-890e5b9c60de
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_016aa28c-edb0-447b-9f6a-93e1a3646aab"}
```

## 6. POST /v1/credits/purchases

```text
#6 POST http://localhost:7070/v1/credits/purchases
correlation: qa-4520186e-2ab8-44fb-85d6-2c028ae2980f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-daa382ff06b2413ba57589c9a3a3f7e8
X-Correlation-Id: qa-4520186e-2ab8-44fb-85d6-2c028ae2980f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-4520186e-2ab8-44fb-85d6-2c028ae2980f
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
X-Served-Region: us
Location: /v1/credits/purchases/pur_4bf37980-7fc4-445c-90b6-54a42f7075c9
Content-Length: 144

{"id":"pur_4bf37980-7fc4-445c-90b6-54a42f7075c9","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-15T21:50:24.518616705Z"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1ae99200-7e9d-4abc-9831-1dd3145a0168

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ae99200-7e9d-4abc-9831-1dd3145a0168
Content-Type: application/json

--- response: 204 in 35 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1ae99200-7e9d-4abc-9831-1dd3145a0168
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
X-Served-Region: us
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-cab3f1e0-8bba-4be6-a536-31cb4b717748

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cab3f1e0-8bba-4be6-a536-31cb4b717748
Content-Type: application/json

--- request body ---
{"handle":"qa-8bb0eebf22be","password":"****"}

--- response: 401 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cab3f1e0-8bba-4be6-a536-31cb4b717748
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cab3f1e0-8bba-4be6-a536-31cb4b717748"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8606ac58-5f83-4f2f-822f-3f4e66f9d6a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8606ac58-5f83-4f2f-822f-3f4e66f9d6a8
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8606ac58-5f83-4f2f-822f-3f4e66f9d6a8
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
correlation: qa-e0afca30-bcd8-4135-b7cb-ff0296e7d538

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0afca30-bcd8-4135-b7cb-ff0296e7d538
Content-Type: application/json

--- request body ---
{"handle":"qa-a3de007128ac","password":"****"}

--- response: 401 in 29 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e0afca30-bcd8-4135-b7cb-ff0296e7d538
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e0afca30-bcd8-4135-b7cb-ff0296e7d538"}
```
