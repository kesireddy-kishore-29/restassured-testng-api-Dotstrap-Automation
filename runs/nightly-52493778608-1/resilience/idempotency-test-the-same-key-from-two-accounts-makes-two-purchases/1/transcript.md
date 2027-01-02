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
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-d17c2935-a94f-47e7-808d-3453a453b97c` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-5c201a5e-21e6-487d-ac0b-21997138be3c` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-d46be143-933a-4763-b946-987a72297569` |
| 4 | `POST /v1/credits/purchases` | 201 | 9 | `qa-7cb630ea-a4a6-443d-8c3c-7048ce9dbf36` |
| 5 | `POST /v1/auth/token` | 200 | 40 | `qa-568a5cba-c2a6-45c4-bc65-2a8e869c3265` |
| 6 | `POST /v1/credits/purchases` | 201 | 9 | `qa-a355890c-0f38-4ef7-9c92-2ef6943ef979` |
| 7 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-e4c8734f-272a-4e02-ac5b-a266546e175b` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-4661dc84-d592-4326-adc8-bb1d07cef0e2` |
| 9 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-f2bbf10d-665f-4d50-9dc9-cb7441db326e` |
| 10 | `POST /v1/auth/token` | 401 | 8 | `qa-5adb9b2d-c214-47a5-9374-196a0c869a8f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d17c2935-a94f-47e7-808d-3453a453b97c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d17c2935-a94f-47e7-808d-3453a453b97c
Content-Type: application/json

--- request body ---
{"handle":"qa-08d526df10d6","displayName":"QA 08d526df10d6","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-d17c2935-a94f-47e7-808d-3453a453b97c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 8
Location: /v1/accounts/qa-08d526df10d6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_58d1afe1-3940-4c4c-acae-116de18b93e4","handle":"qa-08d526df10d6","displayName":"QA 08d526df10d6","region":"eu","role":"user","createdAt":"2026-12-29T09:44:22.351096674Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5c201a5e-21e6-487d-ac0b-21997138be3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c201a5e-21e6-487d-ac0b-21997138be3c
Content-Type: application/json

--- request body ---
{"handle":"qa-600f97badb52","displayName":"QA 600f97badb52","password":"****","region":"us"}

--- response: 201 in 24 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c201a5e-21e6-487d-ac0b-21997138be3c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 8
Location: /v1/accounts/qa-600f97badb52
X-Served-Region: us
Content-Length: 181

{"id":"acc_67fcc17a-1cee-4c6e-9a84-98fd86872eab","handle":"qa-600f97badb52","displayName":"QA 600f97badb52","region":"us","role":"user","createdAt":"2026-12-29T09:44:22.386429054Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d46be143-933a-4763-b946-987a72297569

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d46be143-933a-4763-b946-987a72297569
Content-Type: application/json

--- request body ---
{"handle":"qa-08d526df10d6","password":"****"}

--- response: 200 in 21 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-d46be143-933a-4763-b946-987a72297569
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_58d1afe1-3940-4c4c-acae-116de18b93e4"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-7cb630ea-a4a6-443d-8c3c-7048ce9dbf36

--- request headers ---
Accept: application/json
Idempotency-Key: qa-671df09a96774ef8a035052851df6885
X-Correlation-Id: qa-7cb630ea-a4a6-443d-8c3c-7048ce9dbf36
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-7cb630ea-a4a6-443d-8c3c-7048ce9dbf36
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
Location: /v1/credits/purchases/pur_bb83e82c-f3f7-4b87-8771-faff465be764
Content-Length: 144

{"id":"pur_bb83e82c-f3f7-4b87-8771-faff465be764","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-29T09:44:22.440828597Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-568a5cba-c2a6-45c4-bc65-2a8e869c3265

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-568a5cba-c2a6-45c4-bc65-2a8e869c3265
Content-Type: application/json

--- request body ---
{"handle":"qa-600f97badb52","password":"****"}

--- response: 200 in 40 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-568a5cba-c2a6-45c4-bc65-2a8e869c3265
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_67fcc17a-1cee-4c6e-9a84-98fd86872eab"}
```

## 6. POST /v1/credits/purchases

```text
#6 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a355890c-0f38-4ef7-9c92-2ef6943ef979

--- request headers ---
Accept: application/json
Idempotency-Key: qa-671df09a96774ef8a035052851df6885
X-Correlation-Id: qa-a355890c-0f38-4ef7-9c92-2ef6943ef979
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-a355890c-0f38-4ef7-9c92-2ef6943ef979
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
Location: /v1/credits/purchases/pur_e680172c-bb2a-4b23-8a79-c66cf59a9d20
Content-Length: 144

{"id":"pur_e680172c-bb2a-4b23-8a79-c66cf59a9d20","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-29T09:44:22.521320807Z"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e4c8734f-272a-4e02-ac5b-a266546e175b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4c8734f-272a-4e02-ac5b-a266546e175b
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e4c8734f-272a-4e02-ac5b-a266546e175b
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
correlation: qa-4661dc84-d592-4326-adc8-bb1d07cef0e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4661dc84-d592-4326-adc8-bb1d07cef0e2
Content-Type: application/json

--- request body ---
{"handle":"qa-600f97badb52","password":"****"}

--- response: 401 in 11 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4661dc84-d592-4326-adc8-bb1d07cef0e2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4661dc84-d592-4326-adc8-bb1d07cef0e2"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f2bbf10d-665f-4d50-9dc9-cb7441db326e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2bbf10d-665f-4d50-9dc9-cb7441db326e
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f2bbf10d-665f-4d50-9dc9-cb7441db326e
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
correlation: qa-5adb9b2d-c214-47a5-9374-196a0c869a8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5adb9b2d-c214-47a5-9374-196a0c869a8f
Content-Type: application/json

--- request body ---
{"handle":"qa-08d526df10d6","password":"****"}

--- response: 401 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5adb9b2d-c214-47a5-9374-196a0c869a8f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5adb9b2d-c214-47a5-9374-196a0c869a8f"}
```
