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
| 1 | `POST /v1/accounts` | 201 | 455 | `qa-61cd4a1f-b009-4406-bb4b-a4b7f00fdcf4` |
| 2 | `POST /v1/auth/token` | 200 | 80 | `qa-aff8ba95-2f4f-458a-b40c-7b24b8c2bc08` |
| 3 | `POST /v1/credits/purchases` | 201 | 53 | `qa-dedf5fee-208a-4edb-a456-ec25bbf97e5a` |
| 4 | `POST /v1/credits/purchases` | 200 | 19 | `qa-9e3386ad-766b-4fea-be32-fbe325d99ae0` |
| 5 | `GET /v1/credits/balance` | 200 | 39 | `qa-9be78154-ddc6-4c4f-8d3e-4e03f86672ce` |
| 6 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-d5379e40-cfab-4fb8-88f0-2d4c957d9e96` |
| 7 | `POST /v1/auth/token` | 401 | 16 | `qa-fa49b7ed-b17c-415d-ae17-3558d04b4c69` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-61cd4a1f-b009-4406-bb4b-a4b7f00fdcf4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-61cd4a1f-b009-4406-bb4b-a4b7f00fdcf4
Content-Type: application/json

--- request body ---
{"handle":"qa-5e7f4131114f","displayName":"QA 5e7f4131114f","password":"****","region":"eu"}

--- response: 201 in 455 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-61cd4a1f-b009-4406-bb4b-a4b7f00fdcf4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 599
RateLimit-Reset: 10
Location: /v1/accounts/qa-5e7f4131114f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bd0eb60a-ec6a-4739-a70c-1c98844d54ad","handle":"qa-5e7f4131114f","displayName":"QA 5e7f4131114f","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.439082974Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-aff8ba95-2f4f-458a-b40c-7b24b8c2bc08

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aff8ba95-2f4f-458a-b40c-7b24b8c2bc08
Content-Type: application/json

--- request body ---
{"handle":"qa-5e7f4131114f","password":"****"}

--- response: 200 in 80 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-aff8ba95-2f4f-458a-b40c-7b24b8c2bc08
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bd0eb60a-ec6a-4739-a70c-1c98844d54ad"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-dedf5fee-208a-4edb-a456-ec25bbf97e5a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ae5de7a3c7f14d91ac3daf20242fb1c0
X-Correlation-Id: qa-dedf5fee-208a-4edb-a456-ec25bbf97e5a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 53 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-dedf5fee-208a-4edb-a456-ec25bbf97e5a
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
Location: /v1/credits/purchases/pur_6406db4c-2b3f-4285-ad34-6ec6f3a046da
Content-Length: 144

{"id":"pur_6406db4c-2b3f-4285-ad34-6ec6f3a046da","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-08T13:25:18.088141495Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-9e3386ad-766b-4fea-be32-fbe325d99ae0

--- request headers ---
Accept: application/json
Idempotency-Key: qa-ae5de7a3c7f14d91ac3daf20242fb1c0
X-Correlation-Id: qa-9e3386ad-766b-4fea-be32-fbe325d99ae0
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e3386ad-766b-4fea-be32-fbe325d99ae0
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
Location: /v1/credits/purchases/pur_6406db4c-2b3f-4285-ad34-6ec6f3a046da
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_6406db4c-2b3f-4285-ad34-6ec6f3a046da","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-08T13:25:18.088141495Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-9be78154-ddc6-4c4f-8d3e-4e03f86672ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9be78154-ddc6-4c4f-8d3e-4e03f86672ce
Content-Type: application/json

--- response: 200 in 39 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-9be78154-ddc6-4c4f-8d3e-4e03f86672ce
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

{"balance":15,"currency":"credits","accountId":"acc_bd0eb60a-ec6a-4739-a70c-1c98844d54ad"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d5379e40-cfab-4fb8-88f0-2d4c957d9e96

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d5379e40-cfab-4fb8-88f0-2d4c957d9e96
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d5379e40-cfab-4fb8-88f0-2d4c957d9e96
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
correlation: qa-fa49b7ed-b17c-415d-ae17-3558d04b4c69

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa49b7ed-b17c-415d-ae17-3558d04b4c69
Content-Type: application/json

--- request body ---
{"handle":"qa-5e7f4131114f","password":"****"}

--- response: 401 in 16 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fa49b7ed-b17c-415d-ae17-3558d04b4c69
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fa49b7ed-b17c-415d-ae17-3558d04b4c69"}
```
