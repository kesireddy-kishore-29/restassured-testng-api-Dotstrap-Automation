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
| 1 | `POST /v1/accounts` | 201 | 351 | `qa-97268c58-ae9b-4783-9485-69b10f2a210a` |
| 2 | `POST /v1/auth/token` | 200 | 41 | `qa-2cf9f620-8dcc-44eb-aede-72e5fce2d31a` |
| 3 | `GET /v1/credits/balance` | 200 | 43 | `qa-b341e0f5-25cd-4869-aa08-aa52b33b8daf` |
| 4 | `POST /v1/credits/purchases` | 201 | 18 | `qa-309c93bf-f5ff-4f19-b6b8-c5d14d74bbb7` |
| 5 | `GET /v1/credits/ledger` | 200 | 16 | `qa-33fda5b6-b258-4bea-92ab-592d5663a3f4` |
| 6 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-c8db8b68-0768-436c-9d86-8ed5d757c96c` |
| 7 | `POST /v1/auth/token` | 401 | 38 | `qa-4621cf8e-312c-4650-946d-fafc99ce204e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-97268c58-ae9b-4783-9485-69b10f2a210a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97268c58-ae9b-4783-9485-69b10f2a210a
Content-Type: application/json

--- request body ---
{"handle":"qa-b8fbb1a1b9af","displayName":"QA b8fbb1a1b9af","password":"****","region":"in"}

--- response: 201 in 351 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-97268c58-ae9b-4783-9485-69b10f2a210a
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
Location: /v1/accounts/qa-b8fbb1a1b9af
X-Served-Region: in
Content-Length: 181

{"id":"acc_8bb59454-1545-48d8-a878-1d89c8adc371","handle":"qa-b8fbb1a1b9af","displayName":"QA b8fbb1a1b9af","region":"in","role":"user","createdAt":"2026-12-09T15:03:18.077383695Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-2cf9f620-8dcc-44eb-aede-72e5fce2d31a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cf9f620-8dcc-44eb-aede-72e5fce2d31a
Content-Type: application/json

--- request body ---
{"handle":"qa-b8fbb1a1b9af","password":"****"}

--- response: 200 in 41 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-2cf9f620-8dcc-44eb-aede-72e5fce2d31a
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8bb59454-1545-48d8-a878-1d89c8adc371"}
```

## 3. GET /v1/credits/balance

```text
#3 GET http://localhost:7070/v1/credits/balance
correlation: qa-b341e0f5-25cd-4869-aa08-aa52b33b8daf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b341e0f5-25cd-4869-aa08-aa52b33b8daf
Content-Type: application/json

--- response: 200 in 43 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-b341e0f5-25cd-4869-aa08-aa52b33b8daf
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

{"balance":5,"currency":"credits","accountId":"acc_8bb59454-1545-48d8-a878-1d89c8adc371"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-309c93bf-f5ff-4f19-b6b8-c5d14d74bbb7

--- request headers ---
Accept: application/json
Idempotency-Key: qa-3e09f7865dee4ab1ae495a5f1395b386
X-Correlation-Id: qa-309c93bf-f5ff-4f19-b6b8-c5d14d74bbb7
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 18 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-309c93bf-f5ff-4f19-b6b8-c5d14d74bbb7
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
Location: /v1/credits/purchases/pur_547daf52-911a-4ff6-9de6-7fd5e77b4dd9
Content-Length: 144

{"id":"pur_547daf52-911a-4ff6-9de6-7fd5e77b4dd9","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-09T15:03:18.535078363Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-33fda5b6-b258-4bea-92ab-592d5663a3f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33fda5b6-b258-4bea-92ab-592d5663a3f4
Content-Type: application/json

--- response: 200 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-33fda5b6-b258-4bea-92ab-592d5663a3f4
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

{"items":[{"id":"led_05d79c25-c872-40c4-a4c3-df8ca9c3a889","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-09T15:03:18.077399347Z"},{"id":"led_7cd1590c-9349-4bfc-a978-21c8d3dd83a9","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_547daf52-911a-4ff6-9de6-7fd5e77b4dd9","createdAt":"2026-12-09T15:03:18.535078363Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c8db8b68-0768-436c-9d86-8ed5d757c96c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8db8b68-0768-436c-9d86-8ed5d757c96c
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c8db8b68-0768-436c-9d86-8ed5d757c96c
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
correlation: qa-4621cf8e-312c-4650-946d-fafc99ce204e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4621cf8e-312c-4650-946d-fafc99ce204e
Content-Type: application/json

--- request body ---
{"handle":"qa-b8fbb1a1b9af","password":"****"}

--- response: 401 in 38 ms ---
Date: Wed, 09 Dec 2026 15:03:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4621cf8e-312c-4650-946d-fafc99ce204e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 587
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4621cf8e-312c-4650-946d-fafc99ce204e"}
```
