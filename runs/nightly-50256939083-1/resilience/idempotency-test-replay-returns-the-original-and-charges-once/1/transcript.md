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
| 1 | `POST /v1/accounts` | 201 | 10 | `qa-c3d578d2-8861-451d-8890-9e9636d53327` |
| 2 | `POST /v1/auth/token` | 200 | 9 | `qa-e815ef30-90cb-44d2-9dd2-6e5110ca256c` |
| 3 | `POST /v1/credits/purchases` | 201 | 5 | `qa-c9e8f6b2-2179-4a85-9708-4347756b457a` |
| 4 | `POST /v1/credits/purchases` | 200 | 8 | `qa-57e89d78-f9af-4cb1-a73d-a9ebe232087e` |
| 5 | `GET /v1/credits/balance` | 200 | 5 | `qa-60b53758-bdc3-473d-a869-c660fe870774` |
| 6 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-ec38ec68-a3d4-4746-b383-ae70d4dae78c` |
| 7 | `POST /v1/auth/token` | 401 | 5 | `qa-603037c2-1103-48cb-8897-56355a1dd203` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c3d578d2-8861-451d-8890-9e9636d53327

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3d578d2-8861-451d-8890-9e9636d53327
Content-Type: application/json

--- request body ---
{"handle":"qa-9f792bb5e95a","displayName":"QA 9f792bb5e95a","password":"****","region":"eu"}

--- response: 201 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-c3d578d2-8861-451d-8890-9e9636d53327
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 584
RateLimit-Reset: 10
Location: /v1/accounts/qa-9f792bb5e95a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_614d42b2-35bb-43e3-a86f-fe62fc09924f","handle":"qa-9f792bb5e95a","displayName":"QA 9f792bb5e95a","region":"eu","role":"user","createdAt":"2026-12-18T08:28:00.878827869Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-e815ef30-90cb-44d2-9dd2-6e5110ca256c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e815ef30-90cb-44d2-9dd2-6e5110ca256c
Content-Type: application/json

--- request body ---
{"handle":"qa-9f792bb5e95a","password":"****"}

--- response: 200 in 9 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-e815ef30-90cb-44d2-9dd2-6e5110ca256c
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_614d42b2-35bb-43e3-a86f-fe62fc09924f"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-c9e8f6b2-2179-4a85-9708-4347756b457a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-9df1597769904d90b494e1998660f164
X-Correlation-Id: qa-c9e8f6b2-2179-4a85-9708-4347756b457a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-c9e8f6b2-2179-4a85-9708-4347756b457a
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
Location: /v1/credits/purchases/pur_1e405a58-19b1-498e-b574-e1135c2a188c
Content-Length: 144

{"id":"pur_1e405a58-19b1-498e-b574-e1135c2a188c","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-18T08:28:00.903750008Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-57e89d78-f9af-4cb1-a73d-a9ebe232087e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-9df1597769904d90b494e1998660f164
X-Correlation-Id: qa-57e89d78-f9af-4cb1-a73d-a9ebe232087e
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-57e89d78-f9af-4cb1-a73d-a9ebe232087e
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
Location: /v1/credits/purchases/pur_1e405a58-19b1-498e-b574-e1135c2a188c
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_1e405a58-19b1-498e-b574-e1135c2a188c","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-18T08:28:00.903750008Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-60b53758-bdc3-473d-a869-c660fe870774

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-60b53758-bdc3-473d-a869-c660fe870774
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-60b53758-bdc3-473d-a869-c660fe870774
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

{"balance":15,"currency":"credits","accountId":"acc_614d42b2-35bb-43e3-a86f-fe62fc09924f"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ec38ec68-a3d4-4746-b383-ae70d4dae78c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec38ec68-a3d4-4746-b383-ae70d4dae78c
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ec38ec68-a3d4-4746-b383-ae70d4dae78c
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
correlation: qa-603037c2-1103-48cb-8897-56355a1dd203

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-603037c2-1103-48cb-8897-56355a1dd203
Content-Type: application/json

--- request body ---
{"handle":"qa-9f792bb5e95a","password":"****"}

--- response: 401 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-603037c2-1103-48cb-8897-56355a1dd203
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-603037c2-1103-48cb-8897-56355a1dd203"}
```
