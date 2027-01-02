# Transcript: Balance, ledger and purchase match their schemas

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ContractTest#creditResourcesMatchTheirContracts` |
| Features | FEAT-CONTRACT-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 7 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-66790e53-9746-4763-98fc-4d5c1b1e5c13` |
| 2 | `POST /v1/auth/token` | 200 | 14 | `qa-ed4a69b4-a124-4e7a-a473-a968aa171a4d` |
| 3 | `GET /v1/credits/balance` | 200 | 9 | `qa-b678df88-f419-44ce-8b09-ed0d25736c7a` |
| 4 | `POST /v1/credits/purchases` | 201 | 21 | `qa-4685123d-2564-4f09-b98c-014a01f54059` |
| 5 | `GET /v1/credits/ledger` | 200 | 3 | `qa-87c4f8a5-a9fc-4559-81f6-6f62dd92704a` |
| 6 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-b0bc7d5a-0011-4ecf-ada3-7055604bf8b0` |
| 7 | `POST /v1/auth/token` | 401 | 3 | `qa-f84ddbb3-fec1-4c58-81d9-834dfad497c7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-66790e53-9746-4763-98fc-4d5c1b1e5c13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66790e53-9746-4763-98fc-4d5c1b1e5c13
Content-Type: application/json

--- request body ---
{"handle":"qa-dde9bebd60fe","displayName":"QA dde9bebd60fe","password":"****","region":"in"}

--- response: 201 in 22 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-66790e53-9746-4763-98fc-4d5c1b1e5c13
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 282
RateLimit-Reset: 7
Location: /v1/accounts/qa-dde9bebd60fe
X-Served-Region: in
Content-Length: 181

{"id":"acc_5c2049f2-4fda-44db-89cd-e7768671f303","handle":"qa-dde9bebd60fe","displayName":"QA dde9bebd60fe","region":"in","role":"user","createdAt":"2026-12-30T09:31:20.029680020Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ed4a69b4-a124-4e7a-a473-a968aa171a4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed4a69b4-a124-4e7a-a473-a968aa171a4d
Content-Type: application/json

--- request body ---
{"handle":"qa-dde9bebd60fe","password":"****"}

--- response: 200 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-ed4a69b4-a124-4e7a-a473-a968aa171a4d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 280
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5c2049f2-4fda-44db-89cd-e7768671f303"}
```

## 3. GET /v1/credits/balance

```text
#3 GET http://localhost:7070/v1/credits/balance
correlation: qa-b678df88-f419-44ce-8b09-ed0d25736c7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b678df88-f419-44ce-8b09-ed0d25736c7a
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b678df88-f419-44ce-8b09-ed0d25736c7a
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
X-Served-Region: in
Content-Length: 89

{"balance":5,"currency":"credits","accountId":"acc_5c2049f2-4fda-44db-89cd-e7768671f303"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-4685123d-2564-4f09-b98c-014a01f54059

--- request headers ---
Accept: application/json
Idempotency-Key: qa-07f7c813d2b34eb1bf73efee16bc2daf
X-Correlation-Id: qa-4685123d-2564-4f09-b98c-014a01f54059
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 21 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-4685123d-2564-4f09-b98c-014a01f54059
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
X-Served-Region: in
Location: /v1/credits/purchases/pur_9c1490dd-bf99-459e-a676-3bada1b370e5
Content-Length: 144

{"id":"pur_9c1490dd-bf99-459e-a676-3bada1b370e5","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-30T09:31:20.084917861Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-87c4f8a5-a9fc-4559-81f6-6f62dd92704a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87c4f8a5-a9fc-4559-81f6-6f62dd92704a
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-87c4f8a5-a9fc-4559-81f6-6f62dd92704a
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
X-Served-Region: in
Content-Length: 398

{"items":[{"id":"led_f6efc258-7334-4901-a487-ae74943d879c","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-30T09:31:20.029688884Z"},{"id":"led_6d4440bf-415a-41f5-978f-31c08f8fa497","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_9c1490dd-bf99-459e-a676-3bada1b370e5","createdAt":"2026-12-30T09:31:20.084917861Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b0bc7d5a-0011-4ecf-ada3-7055604bf8b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0bc7d5a-0011-4ecf-ada3-7055604bf8b0
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b0bc7d5a-0011-4ecf-ada3-7055604bf8b0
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
X-Served-Region: in
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-f84ddbb3-fec1-4c58-81d9-834dfad497c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f84ddbb3-fec1-4c58-81d9-834dfad497c7
Content-Type: application/json

--- request body ---
{"handle":"qa-dde9bebd60fe","password":"****"}

--- response: 401 in 3 ms ---
Date: Wed, 30 Dec 2026 09:31:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f84ddbb3-fec1-4c58-81d9-834dfad497c7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 275
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f84ddbb3-fec1-4c58-81d9-834dfad497c7"}
```
