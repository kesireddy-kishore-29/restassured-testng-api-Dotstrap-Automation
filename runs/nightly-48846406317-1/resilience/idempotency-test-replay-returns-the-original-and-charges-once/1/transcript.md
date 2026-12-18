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
| 1 | `POST /v1/accounts` | 201 | 447 | `qa-58999587-357d-4764-ac9b-d0481fe65f10` |
| 2 | `POST /v1/auth/token` | 200 | 72 | `qa-56082d15-c0bb-4e7a-9f24-ec747cf9b8e2` |
| 3 | `POST /v1/credits/purchases` | 201 | 56 | `qa-e01c937b-4916-43dd-bc0c-e59d0fb2992e` |
| 4 | `POST /v1/credits/purchases` | 200 | 22 | `qa-3f3a2754-f0ce-4e1e-bb5a-3c8e7168866b` |
| 5 | `GET /v1/credits/balance` | 200 | 38 | `qa-f48c846f-6784-4a6b-a464-7140dbb35844` |
| 6 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-08d99c5f-8167-45eb-af4b-6a4d86c36ed3` |
| 7 | `POST /v1/auth/token` | 401 | 13 | `qa-365e14e2-ef08-4009-bd50-2fcc00254c9f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-58999587-357d-4764-ac9b-d0481fe65f10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-58999587-357d-4764-ac9b-d0481fe65f10
Content-Type: application/json

--- request body ---
{"handle":"qa-780a226ae791","displayName":"QA 780a226ae791","password":"****","region":"eu"}

--- response: 201 in 447 ms ---
Date: Fri, 11 Dec 2026 18:22:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-58999587-357d-4764-ac9b-d0481fe65f10
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 11
Location: /v1/accounts/qa-780a226ae791
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a778ff8a-679a-4531-9feb-050f257da1f2","handle":"qa-780a226ae791","displayName":"QA 780a226ae791","region":"eu","role":"user","createdAt":"2026-12-11T18:22:14.864753357Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-56082d15-c0bb-4e7a-9f24-ec747cf9b8e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56082d15-c0bb-4e7a-9f24-ec747cf9b8e2
Content-Type: application/json

--- request body ---
{"handle":"qa-780a226ae791","password":"****"}

--- response: 200 in 72 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-56082d15-c0bb-4e7a-9f24-ec747cf9b8e2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 589
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a778ff8a-679a-4531-9feb-050f257da1f2"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e01c937b-4916-43dd-bc0c-e59d0fb2992e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-7b338c7278164a6ca4923eb054d895d7
X-Correlation-Id: qa-e01c937b-4916-43dd-bc0c-e59d0fb2992e
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 56 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-e01c937b-4916-43dd-bc0c-e59d0fb2992e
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
Location: /v1/credits/purchases/pur_eea645e8-09cb-46da-ac13-17e82c618d2f
Content-Length: 144

{"id":"pur_eea645e8-09cb-46da-ac13-17e82c618d2f","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-11T18:22:15.426438017Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-3f3a2754-f0ce-4e1e-bb5a-3c8e7168866b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-7b338c7278164a6ca4923eb054d895d7
X-Correlation-Id: qa-3f3a2754-f0ce-4e1e-bb5a-3c8e7168866b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-3f3a2754-f0ce-4e1e-bb5a-3c8e7168866b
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
Location: /v1/credits/purchases/pur_eea645e8-09cb-46da-ac13-17e82c618d2f
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_eea645e8-09cb-46da-ac13-17e82c618d2f","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-11T18:22:15.426438017Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-f48c846f-6784-4a6b-a464-7140dbb35844

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f48c846f-6784-4a6b-a464-7140dbb35844
Content-Type: application/json

--- response: 200 in 38 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-f48c846f-6784-4a6b-a464-7140dbb35844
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

{"balance":15,"currency":"credits","accountId":"acc_a778ff8a-679a-4531-9feb-050f257da1f2"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-08d99c5f-8167-45eb-af4b-6a4d86c36ed3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-08d99c5f-8167-45eb-af4b-6a4d86c36ed3
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-08d99c5f-8167-45eb-af4b-6a4d86c36ed3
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
correlation: qa-365e14e2-ef08-4009-bd50-2fcc00254c9f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-365e14e2-ef08-4009-bd50-2fcc00254c9f
Content-Type: application/json

--- request body ---
{"handle":"qa-780a226ae791","password":"****"}

--- response: 401 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-365e14e2-ef08-4009-bd50-2fcc00254c9f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-365e14e2-ef08-4009-bd50-2fcc00254c9f"}
```
