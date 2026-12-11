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
| 1 | `POST /v1/accounts` | 201 | 310 | `qa-b0a55368-8ad2-4fef-b07f-9a2086f701cf` |
| 2 | `POST /v1/auth/token` | 200 | 47 | `qa-b7f2133b-dbb9-4f0d-94cb-2dcd21a622b1` |
| 3 | `POST /v1/credits/purchases` | 201 | 44 | `qa-d239e70d-b944-4c39-b298-84a80bb311ef` |
| 4 | `POST /v1/credits/purchases` | 200 | 6 | `qa-6a6d6647-8f88-4d19-8bf3-ea539459bc17` |
| 5 | `GET /v1/credits/balance` | 200 | 26 | `qa-df9ae854-aa37-4794-83f2-269fcf33791e` |
| 6 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-e7b4e8ff-ff06-43ae-ac0c-d341e4335e47` |
| 7 | `POST /v1/auth/token` | 401 | 3 | `qa-87e40ecf-c3c7-43eb-bf14-c9269160492f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b0a55368-8ad2-4fef-b07f-9a2086f701cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0a55368-8ad2-4fef-b07f-9a2086f701cf
Content-Type: application/json

--- request body ---
{"handle":"qa-4ca3d8802e62","displayName":"QA 4ca3d8802e62","password":"****","region":"eu"}

--- response: 201 in 310 ms ---
Date: Fri, 04 Dec 2026 03:19:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-b0a55368-8ad2-4fef-b07f-9a2086f701cf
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
Location: /v1/accounts/qa-4ca3d8802e62
X-Served-Region: eu
Content-Length: 181

{"id":"acc_479445b3-e64e-4658-97ac-5c2a28c1d760","handle":"qa-4ca3d8802e62","displayName":"QA 4ca3d8802e62","region":"eu","role":"user","createdAt":"2026-12-04T03:19:49.790352836Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-b7f2133b-dbb9-4f0d-94cb-2dcd21a622b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7f2133b-dbb9-4f0d-94cb-2dcd21a622b1
Content-Type: application/json

--- request body ---
{"handle":"qa-4ca3d8802e62","password":"****"}

--- response: 200 in 47 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-b7f2133b-dbb9-4f0d-94cb-2dcd21a622b1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 590
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_479445b3-e64e-4658-97ac-5c2a28c1d760"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d239e70d-b944-4c39-b298-84a80bb311ef

--- request headers ---
Accept: application/json
Idempotency-Key: qa-8e725848aa5f46b9a7d8984d70725b78
X-Correlation-Id: qa-d239e70d-b944-4c39-b298-84a80bb311ef
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 44 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-d239e70d-b944-4c39-b298-84a80bb311ef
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
Location: /v1/credits/purchases/pur_8ff79d7c-f6bb-4e12-aeb3-3ada1b59e3b1
Content-Length: 144

{"id":"pur_8ff79d7c-f6bb-4e12-aeb3-3ada1b59e3b1","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-04T03:19:50.239920267Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6a6d6647-8f88-4d19-8bf3-ea539459bc17

--- request headers ---
Accept: application/json
Idempotency-Key: qa-8e725848aa5f46b9a7d8984d70725b78
X-Correlation-Id: qa-6a6d6647-8f88-4d19-8bf3-ea539459bc17
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 6 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-6a6d6647-8f88-4d19-8bf3-ea539459bc17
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
Location: /v1/credits/purchases/pur_8ff79d7c-f6bb-4e12-aeb3-3ada1b59e3b1
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_8ff79d7c-f6bb-4e12-aeb3-3ada1b59e3b1","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-04T03:19:50.239920267Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-df9ae854-aa37-4794-83f2-269fcf33791e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df9ae854-aa37-4794-83f2-269fcf33791e
Content-Type: application/json

--- response: 200 in 26 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-df9ae854-aa37-4794-83f2-269fcf33791e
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

{"balance":15,"currency":"credits","accountId":"acc_479445b3-e64e-4658-97ac-5c2a28c1d760"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e7b4e8ff-ff06-43ae-ac0c-d341e4335e47

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7b4e8ff-ff06-43ae-ac0c-d341e4335e47
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e7b4e8ff-ff06-43ae-ac0c-d341e4335e47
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
correlation: qa-87e40ecf-c3c7-43eb-bf14-c9269160492f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87e40ecf-c3c7-43eb-bf14-c9269160492f
Content-Type: application/json

--- request body ---
{"handle":"qa-4ca3d8802e62","password":"****"}

--- response: 401 in 3 ms ---
Date: Fri, 04 Dec 2026 03:19:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-87e40ecf-c3c7-43eb-bf14-c9269160492f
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-87e40ecf-c3c7-43eb-bf14-c9269160492f"}
```
