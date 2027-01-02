# Transcript: Same key + same body replays the original purchase

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.IdempotencyTest#replayReturnsTheOriginalAndChargesOnce` |
| Features | FEAT-IDEMP-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 7 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-cce75a96-5aac-4ca8-9c28-7d6c87441fdd` |
| 2 | `POST /v1/auth/token` | 200 | 12 | `qa-22e2be0b-3960-4203-8fa1-340f86f8e6a1` |
| 3 | `POST /v1/credits/purchases` | 201 | 9 | `qa-e48b36c4-2f1c-4347-8673-b62ab1f1d851` |
| 4 | `POST /v1/credits/purchases` | 200 | 7 | `qa-5f3779fc-b153-447b-9869-ac12f02ad291` |
| 5 | `GET /v1/credits/balance` | 200 | 8 | `qa-f785cdd1-4a11-4e2e-9188-776000a9681f` |
| 6 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-3f77bae8-bb8f-4d2f-91bb-dc2bcc72b528` |
| 7 | `POST /v1/auth/token` | 401 | 6 | `qa-c559ae03-890d-4ddf-b312-9f986aef0bae` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cce75a96-5aac-4ca8-9c28-7d6c87441fdd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cce75a96-5aac-4ca8-9c28-7d6c87441fdd
Content-Type: application/json

--- request body ---
{"handle":"qa-186702b2cdf9","displayName":"QA 186702b2cdf9","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-cce75a96-5aac-4ca8-9c28-7d6c87441fdd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 9
Location: /v1/accounts/qa-186702b2cdf9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4eb8979c-5f6c-4dca-80d3-62b8feab5c82","handle":"qa-186702b2cdf9","displayName":"QA 186702b2cdf9","region":"eu","role":"user","createdAt":"2026-12-27T08:59:11.791902714Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-22e2be0b-3960-4203-8fa1-340f86f8e6a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22e2be0b-3960-4203-8fa1-340f86f8e6a1
Content-Type: application/json

--- request body ---
{"handle":"qa-186702b2cdf9","password":"****"}

--- response: 200 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-22e2be0b-3960-4203-8fa1-340f86f8e6a1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 583
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4eb8979c-5f6c-4dca-80d3-62b8feab5c82"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e48b36c4-2f1c-4347-8673-b62ab1f1d851

--- request headers ---
Accept: application/json
Idempotency-Key: qa-67309e86acdf4032bb2496a058046291
X-Correlation-Id: qa-e48b36c4-2f1c-4347-8673-b62ab1f1d851
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 9 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-e48b36c4-2f1c-4347-8673-b62ab1f1d851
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
Location: /v1/credits/purchases/pur_c51cbf56-0bf3-4825-9c61-3733394b96c7
Content-Length: 144

{"id":"pur_c51cbf56-0bf3-4825-9c61-3733394b96c7","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-27T08:59:11.834181677Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-5f3779fc-b153-447b-9869-ac12f02ad291

--- request headers ---
Accept: application/json
Idempotency-Key: qa-67309e86acdf4032bb2496a058046291
X-Correlation-Id: qa-5f3779fc-b153-447b-9869-ac12f02ad291
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f3779fc-b153-447b-9869-ac12f02ad291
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
Location: /v1/credits/purchases/pur_c51cbf56-0bf3-4825-9c61-3733394b96c7
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_c51cbf56-0bf3-4825-9c61-3733394b96c7","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-27T08:59:11.834181677Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-f785cdd1-4a11-4e2e-9188-776000a9681f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f785cdd1-4a11-4e2e-9188-776000a9681f
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-f785cdd1-4a11-4e2e-9188-776000a9681f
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

{"balance":15,"currency":"credits","accountId":"acc_4eb8979c-5f6c-4dca-80d3-62b8feab5c82"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3f77bae8-bb8f-4d2f-91bb-dc2bcc72b528

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f77bae8-bb8f-4d2f-91bb-dc2bcc72b528
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3f77bae8-bb8f-4d2f-91bb-dc2bcc72b528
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
correlation: qa-c559ae03-890d-4ddf-b312-9f986aef0bae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c559ae03-890d-4ddf-b312-9f986aef0bae
Content-Type: application/json

--- request body ---
{"handle":"qa-186702b2cdf9","password":"****"}

--- response: 401 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c559ae03-890d-4ddf-b312-9f986aef0bae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c559ae03-890d-4ddf-b312-9f986aef0bae"}
```
