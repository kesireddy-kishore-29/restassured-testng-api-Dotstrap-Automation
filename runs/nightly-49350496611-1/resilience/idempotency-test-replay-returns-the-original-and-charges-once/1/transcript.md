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
| 1 | `POST /v1/accounts` | 201 | 452 | `qa-c80082aa-d224-454e-a884-803c8f8553e9` |
| 2 | `POST /v1/auth/token` | 200 | 70 | `qa-a24db086-1355-4df5-994a-da536fd62e5b` |
| 3 | `POST /v1/credits/purchases` | 201 | 57 | `qa-7344ba16-517f-453f-92de-4b6206081265` |
| 4 | `POST /v1/credits/purchases` | 200 | 27 | `qa-86372a47-da97-4944-8bfc-ee474f9c6906` |
| 5 | `GET /v1/credits/balance` | 200 | 29 | `qa-2f8ab08e-3fba-4fb3-9233-e104ee8c4dec` |
| 6 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-3e2aacb9-34e0-4373-b273-8e4b46807cfe` |
| 7 | `POST /v1/auth/token` | 401 | 21 | `qa-36f0836b-9d4e-4e7f-be01-72aa6b6fdd7b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c80082aa-d224-454e-a884-803c8f8553e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c80082aa-d224-454e-a884-803c8f8553e9
Content-Type: application/json

--- request body ---
{"handle":"qa-8995fae34f52","displayName":"QA 8995fae34f52","password":"****","region":"eu"}

--- response: 201 in 452 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-c80082aa-d224-454e-a884-803c8f8553e9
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
Location: /v1/accounts/qa-8995fae34f52
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bc7ad267-73cc-4ff1-8f30-46365b0de82a","handle":"qa-8995fae34f52","displayName":"QA 8995fae34f52","region":"eu","role":"user","createdAt":"2026-12-14T17:40:32.235440939Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-a24db086-1355-4df5-994a-da536fd62e5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a24db086-1355-4df5-994a-da536fd62e5b
Content-Type: application/json

--- request body ---
{"handle":"qa-8995fae34f52","password":"****"}

--- response: 200 in 70 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-a24db086-1355-4df5-994a-da536fd62e5b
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bc7ad267-73cc-4ff1-8f30-46365b0de82a"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-7344ba16-517f-453f-92de-4b6206081265

--- request headers ---
Accept: application/json
Idempotency-Key: qa-eaaa9150831247d1afafc80f6055c296
X-Correlation-Id: qa-7344ba16-517f-453f-92de-4b6206081265
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 57 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-7344ba16-517f-453f-92de-4b6206081265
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
Location: /v1/credits/purchases/pur_3876d471-2371-4382-838d-cab059c0786d
Content-Length: 144

{"id":"pur_3876d471-2371-4382-838d-cab059c0786d","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-14T17:40:32.868291825Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-86372a47-da97-4944-8bfc-ee474f9c6906

--- request headers ---
Accept: application/json
Idempotency-Key: qa-eaaa9150831247d1afafc80f6055c296
X-Correlation-Id: qa-86372a47-da97-4944-8bfc-ee474f9c6906
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 27 ms ---
Date: Mon, 14 Dec 2026 17:40:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-86372a47-da97-4944-8bfc-ee474f9c6906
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
Location: /v1/credits/purchases/pur_3876d471-2371-4382-838d-cab059c0786d
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_3876d471-2371-4382-838d-cab059c0786d","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-14T17:40:32.868291825Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-2f8ab08e-3fba-4fb3-9233-e104ee8c4dec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f8ab08e-3fba-4fb3-9233-e104ee8c4dec
Content-Type: application/json

--- response: 200 in 29 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/json
X-Correlation-Id: qa-2f8ab08e-3fba-4fb3-9233-e104ee8c4dec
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

{"balance":15,"currency":"credits","accountId":"acc_bc7ad267-73cc-4ff1-8f30-46365b0de82a"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3e2aacb9-34e0-4373-b273-8e4b46807cfe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e2aacb9-34e0-4373-b273-8e4b46807cfe
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3e2aacb9-34e0-4373-b273-8e4b46807cfe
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
correlation: qa-36f0836b-9d4e-4e7f-be01-72aa6b6fdd7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-36f0836b-9d4e-4e7f-be01-72aa6b6fdd7b
Content-Type: application/json

--- request body ---
{"handle":"qa-8995fae34f52","password":"****"}

--- response: 401 in 21 ms ---
Date: Mon, 14 Dec 2026 17:40:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-36f0836b-9d4e-4e7f-be01-72aa6b6fdd7b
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-36f0836b-9d4e-4e7f-be01-72aa6b6fdd7b"}
```
