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
| 1 | `POST /v1/accounts` | 201 | 275 | `qa-9cb2f5d5-9f9b-4a24-b33b-515831f1ab24` |
| 2 | `POST /v1/auth/token` | 200 | 42 | `qa-a84d0e4e-0f6f-4e72-8d48-842ff5aa9dae` |
| 3 | `POST /v1/credits/purchases` | 201 | 28 | `qa-00935ee0-d695-4935-8414-0d3cbc0d4871` |
| 4 | `POST /v1/credits/purchases` | 200 | 7 | `qa-a29a77e8-c3be-4535-a13d-58b3838e0027` |
| 5 | `GET /v1/credits/balance` | 200 | 25 | `qa-f4ea5a44-492b-4581-a2d4-8d9eabfff12f` |
| 6 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-6857d648-e40c-46da-8b51-251726637667` |
| 7 | `POST /v1/auth/token` | 401 | 6 | `qa-c90d70bf-27f8-4d69-b772-a11b05ca6d35` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9cb2f5d5-9f9b-4a24-b33b-515831f1ab24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9cb2f5d5-9f9b-4a24-b33b-515831f1ab24
Content-Type: application/json

--- request body ---
{"handle":"qa-09d26e5b818b","displayName":"QA 09d26e5b818b","password":"****","region":"eu"}

--- response: 201 in 275 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-9cb2f5d5-9f9b-4a24-b33b-515831f1ab24
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-09d26e5b818b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5afc33c1-ccfb-4343-98b9-9b287eaf358d","handle":"qa-09d26e5b818b","displayName":"QA 09d26e5b818b","region":"eu","role":"user","createdAt":"2026-12-01T19:31:27.448226652Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-a84d0e4e-0f6f-4e72-8d48-842ff5aa9dae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a84d0e4e-0f6f-4e72-8d48-842ff5aa9dae
Content-Type: application/json

--- request body ---
{"handle":"qa-09d26e5b818b","password":"****"}

--- response: 200 in 42 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-a84d0e4e-0f6f-4e72-8d48-842ff5aa9dae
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5afc33c1-ccfb-4343-98b9-9b287eaf358d"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-00935ee0-d695-4935-8414-0d3cbc0d4871

--- request headers ---
Accept: application/json
Idempotency-Key: qa-837bb188c4fc41c6b4817541533b0628
X-Correlation-Id: qa-00935ee0-d695-4935-8414-0d3cbc0d4871
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 28 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-00935ee0-d695-4935-8414-0d3cbc0d4871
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
Location: /v1/credits/purchases/pur_b646350d-2efc-49aa-9406-caffd6960522
Content-Length: 144

{"id":"pur_b646350d-2efc-49aa-9406-caffd6960522","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-01T19:31:27.796041428Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a29a77e8-c3be-4535-a13d-58b3838e0027

--- request headers ---
Accept: application/json
Idempotency-Key: qa-837bb188c4fc41c6b4817541533b0628
X-Correlation-Id: qa-a29a77e8-c3be-4535-a13d-58b3838e0027
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 200 in 7 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-a29a77e8-c3be-4535-a13d-58b3838e0027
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
Location: /v1/credits/purchases/pur_b646350d-2efc-49aa-9406-caffd6960522
Idempotent-Replayed: true
Content-Length: 144

{"id":"pur_b646350d-2efc-49aa-9406-caffd6960522","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-01T19:31:27.796041428Z"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-f4ea5a44-492b-4581-a2d4-8d9eabfff12f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4ea5a44-492b-4581-a2d4-8d9eabfff12f
Content-Type: application/json

--- response: 200 in 25 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: application/json
X-Correlation-Id: qa-f4ea5a44-492b-4581-a2d4-8d9eabfff12f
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

{"balance":15,"currency":"credits","accountId":"acc_5afc33c1-ccfb-4343-98b9-9b287eaf358d"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6857d648-e40c-46da-8b51-251726637667

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6857d648-e40c-46da-8b51-251726637667
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:27 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6857d648-e40c-46da-8b51-251726637667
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
correlation: qa-c90d70bf-27f8-4d69-b772-a11b05ca6d35

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c90d70bf-27f8-4d69-b772-a11b05ca6d35
Content-Type: application/json

--- request body ---
{"handle":"qa-09d26e5b818b","password":"****"}

--- response: 401 in 6 ms ---
Date: Tue, 01 Dec 2026 19:31:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c90d70bf-27f8-4d69-b772-a11b05ca6d35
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c90d70bf-27f8-4d69-b772-a11b05ca6d35"}
```
