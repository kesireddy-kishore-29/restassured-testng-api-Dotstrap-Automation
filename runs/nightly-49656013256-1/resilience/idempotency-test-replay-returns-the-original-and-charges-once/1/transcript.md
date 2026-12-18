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
| 1 | `POST /v1/accounts` | 201 | 468 | `qa-ea8ca936-6731-4694-887c-9ba3e4175619` |
| 2 | `POST /v1/auth/token` | 200 | 63 | `qa-bbbb958f-7e21-4490-bc08-bf4c15879b36` |
| 3 | `POST /v1/credits/purchases` | 201 | 63 | `qa-613543e5-50b4-443b-9186-96e23d4e5455` |
| 4 | `POST /v1/credits/purchases` | 200 | 18 | `qa-76d3c05f-ee2a-4481-ad65-b4cd261bace9` |
| 5 | `GET /v1/credits/balance` | 200 | 38 | `qa-199588fd-f286-47e8-b61d-f2ddbe274c8e` |
| 6 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-0ab50cf5-11e2-43e6-80ad-f955cc36cde3` |
| 7 | `POST /v1/auth/token` | 401 | 9 | `qa-1a6ebb7c-1d96-4465-8b88-f305025621ac` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ea8ca936-6731-4694-887c-9ba3e4175619

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea8ca936-6731-4694-887c-9ba3e4175619
Content-Type: application/json

--- request body ---
{"handle":"qa-0e69bd4cf300","displayName":"QA 0e69bd4cf300","password":"****","region":"eu"}

--- response: 201 in 468 ms ---
Date: Tue, 15 Dec 2026 21:50:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-ea8ca936-6731-4694-887c-9ba3e4175619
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
Location: /v1/accounts/qa-0e69bd4cf300
X-Served-Region: eu
Content-Length: 181

{"id":"acc_29f4aad5-ec5a-43b5-8df6-7c79e774a3e4","handle":"qa-0e69bd4cf300","displayName":"QA 0e69bd4cf300","region":"eu","role":"user","createdAt":"2026-12-15T21:50:23.828417723Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-bbbb958f-7e21-4490-bc08-bf4c15879b36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbbb958f-7e21-4490-bc08-bf4c15879b36
Content-Type: application/json

--- request body ---
{"handle":"qa-0e69bd4cf300","password":"****"}

--- response: 200 in 63 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-bbbb958f-7e21-4490-bc08-bf4c15879b36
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_29f4aad5-ec5a-43b5-8df6-7c79e774a3e4"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-613543e5-50b4-443b-9186-96e23d4e5455

--- request headers ---
Accept: application/json
Idempotency-Key: qa-163d4dc72f454770828d7fd0b28dfe11
X-Correlation-Id: qa-613543e5-50b4-443b-9186-96e23d4e5455
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 63 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-613543e5-50b4-443b-9186-96e23d4e5455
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
Location: /v1/credits/purchases/pur_f8dc6a3f-bdb0-43f9-b9a0-a394b9eeac90
Content-Length: 144

{"id":"pur_f8dc6a3f-bdb0-43f9-b9a0-a394b9eeac90","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-15T21:50:24.417450597Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-76d3c05f-ee2a-4481-ad65-b4cd261bace9

--- request headers ---
Accept: application/json
Idempotency-Key: qa-163d4dc72f454770828d7fd0b28dfe11
X-Correlation-Id: qa-76d3c05f-ee2a-4481-ad65-b4cd261bace9
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-76d3c05f-ee2a-4481-ad65-b4cd261bace9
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
Location: /v1/credits/purchases/pur_f8dc6a3f-bdb0-43f9-b9a0-a394b9eeac90
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_f8dc6a3f-bdb0-43f9-b9a0-a394b9eeac90","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-15T21:50:24.417450597Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-199588fd-f286-47e8-b61d-f2ddbe274c8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-199588fd-f286-47e8-b61d-f2ddbe274c8e
Content-Type: application/json

--- response: 200 in 38 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-199588fd-f286-47e8-b61d-f2ddbe274c8e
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

{"balance":15,"currency":"credits","accountId":"acc_29f4aad5-ec5a-43b5-8df6-7c79e774a3e4"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0ab50cf5-11e2-43e6-80ad-f955cc36cde3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ab50cf5-11e2-43e6-80ad-f955cc36cde3
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0ab50cf5-11e2-43e6-80ad-f955cc36cde3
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
correlation: qa-1a6ebb7c-1d96-4465-8b88-f305025621ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a6ebb7c-1d96-4465-8b88-f305025621ac
Content-Type: application/json

--- request body ---
{"handle":"qa-0e69bd4cf300","password":"****"}

--- response: 401 in 9 ms ---
Date: Tue, 15 Dec 2026 21:50:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1a6ebb7c-1d96-4465-8b88-f305025621ac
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1a6ebb7c-1d96-4465-8b88-f305025621ac"}
```
