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
| 1 | `POST /v1/accounts` | 201 | 13 | `qa-3b7bb989-7dde-4961-88aa-6f30f933a9a2` |
| 2 | `POST /v1/auth/token` | 200 | 12 | `qa-84f7638c-83df-4342-8c5d-2a5503a04f72` |
| 3 | `POST /v1/credits/purchases` | 201 | 8 | `qa-7ab88366-42b6-4599-8db7-5f6800dd25e7` |
| 4 | `POST /v1/credits/purchases` | 200 | 9 | `qa-50496924-c79d-4af6-bfb9-1075c25c8b74` |
| 5 | `GET /v1/credits/balance` | 200 | 7 | `qa-de8bb2a1-23d6-4482-bb5b-889fe567dbfe` |
| 6 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-426713b0-d24a-4e24-95f6-b08ba44642de` |
| 7 | `POST /v1/auth/token` | 401 | 7 | `qa-04571030-19f8-460b-9944-dec7f77afbb3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3b7bb989-7dde-4961-88aa-6f30f933a9a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b7bb989-7dde-4961-88aa-6f30f933a9a2
Content-Type: application/json

--- request body ---
{"handle":"qa-59c403fd1170","displayName":"QA 59c403fd1170","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-3b7bb989-7dde-4961-88aa-6f30f933a9a2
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
Location: /v1/accounts/qa-59c403fd1170
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d5db9327-3d47-48d9-b234-de5d9a24fef6","handle":"qa-59c403fd1170","displayName":"QA 59c403fd1170","region":"eu","role":"user","createdAt":"2026-12-29T09:44:21.452122561Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-84f7638c-83df-4342-8c5d-2a5503a04f72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84f7638c-83df-4342-8c5d-2a5503a04f72
Content-Type: application/json

--- request body ---
{"handle":"qa-59c403fd1170","password":"****"}

--- response: 200 in 12 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-84f7638c-83df-4342-8c5d-2a5503a04f72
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d5db9327-3d47-48d9-b234-de5d9a24fef6"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-7ab88366-42b6-4599-8db7-5f6800dd25e7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-9f4724537c7f45b88ca70d5f41b0f4f9
X-Correlation-Id: qa-7ab88366-42b6-4599-8db7-5f6800dd25e7
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ab88366-42b6-4599-8db7-5f6800dd25e7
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
Location: /v1/credits/purchases/pur_46044c6d-36a6-4664-ac41-7de8a412dbe1
Content-Length: 144

{"id":"pur_46044c6d-36a6-4664-ac41-7de8a412dbe1","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-29T09:44:21.489961002Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-50496924-c79d-4af6-bfb9-1075c25c8b74

--- request headers ---
Accept: application/json
Idempotency-Key: qa-9f4724537c7f45b88ca70d5f41b0f4f9
X-Correlation-Id: qa-50496924-c79d-4af6-bfb9-1075c25c8b74
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 9 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-50496924-c79d-4af6-bfb9-1075c25c8b74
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
Location: /v1/credits/purchases/pur_46044c6d-36a6-4664-ac41-7de8a412dbe1
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_46044c6d-36a6-4664-ac41-7de8a412dbe1","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-29T09:44:21.489961002Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-de8bb2a1-23d6-4482-bb5b-889fe567dbfe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de8bb2a1-23d6-4482-bb5b-889fe567dbfe
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-de8bb2a1-23d6-4482-bb5b-889fe567dbfe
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

{"balance":15,"currency":"credits","accountId":"acc_d5db9327-3d47-48d9-b234-de5d9a24fef6"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-426713b0-d24a-4e24-95f6-b08ba44642de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-426713b0-d24a-4e24-95f6-b08ba44642de
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-426713b0-d24a-4e24-95f6-b08ba44642de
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
correlation: qa-04571030-19f8-460b-9944-dec7f77afbb3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04571030-19f8-460b-9944-dec7f77afbb3
Content-Type: application/json

--- request body ---
{"handle":"qa-59c403fd1170","password":"****"}

--- response: 401 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-04571030-19f8-460b-9944-dec7f77afbb3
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-04571030-19f8-460b-9944-dec7f77afbb3"}
```
