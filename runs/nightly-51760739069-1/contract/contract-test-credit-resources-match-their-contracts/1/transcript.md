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
| 1 | `POST /v1/accounts` | 201 | 15 | `qa-8145e9c6-5d61-48f6-a102-4a7ad0348aa2` |
| 2 | `POST /v1/auth/token` | 200 | 16 | `qa-4ce9204b-3a13-4130-be05-018171561434` |
| 3 | `GET /v1/credits/balance` | 200 | 8 | `qa-b9c33bb8-96ad-45fb-a69d-3a319ed46401` |
| 4 | `POST /v1/credits/purchases` | 201 | 8 | `qa-5135714e-cb02-4096-8c4b-d9e6771f110b` |
| 5 | `GET /v1/credits/ledger` | 200 | 15 | `qa-c41d450f-e9a8-4c64-8bfb-af031e282581` |
| 6 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-8f39d2a8-a042-4e57-bfcd-3750bc133eee` |
| 7 | `POST /v1/auth/token` | 401 | 9 | `qa-e8420350-fc14-4582-be82-a3c5f40f95d6` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-8145e9c6-5d61-48f6-a102-4a7ad0348aa2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8145e9c6-5d61-48f6-a102-4a7ad0348aa2
Content-Type: application/json

--- request body ---
{"handle":"qa-5f0cf46e1d0c","displayName":"QA 5f0cf46e1d0c","password":"****","region":"in"}

--- response: 201 in 15 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-8145e9c6-5d61-48f6-a102-4a7ad0348aa2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 284
RateLimit-Reset: 6
Location: /v1/accounts/qa-5f0cf46e1d0c
X-Served-Region: in
Content-Length: 181

{"id":"acc_aba691e5-49c5-4b00-acca-2f0511aeef2d","handle":"qa-5f0cf46e1d0c","displayName":"QA 5f0cf46e1d0c","region":"in","role":"user","createdAt":"2026-12-25T09:11:16.251247925Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-4ce9204b-3a13-4130-be05-018171561434

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4ce9204b-3a13-4130-be05-018171561434
Content-Type: application/json

--- request body ---
{"handle":"qa-5f0cf46e1d0c","password":"****"}

--- response: 200 in 16 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-4ce9204b-3a13-4130-be05-018171561434
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 281
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_aba691e5-49c5-4b00-acca-2f0511aeef2d"}
```

## 3. GET /v1/credits/balance

```text
#3 GET http://localhost:7070/v1/credits/balance
correlation: qa-b9c33bb8-96ad-45fb-a69d-3a319ed46401

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9c33bb8-96ad-45fb-a69d-3a319ed46401
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9c33bb8-96ad-45fb-a69d-3a319ed46401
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

{"balance":5,"currency":"credits","accountId":"acc_aba691e5-49c5-4b00-acca-2f0511aeef2d"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-5135714e-cb02-4096-8c4b-d9e6771f110b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-0eebde739e6445c0a41a6e2c70685e8c
X-Correlation-Id: qa-5135714e-cb02-4096-8c4b-d9e6771f110b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-5135714e-cb02-4096-8c4b-d9e6771f110b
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
Location: /v1/credits/purchases/pur_87d7b11f-9fdb-44ad-a477-fe70d3cbb071
Content-Length: 144

{"id":"pur_87d7b11f-9fdb-44ad-a477-fe70d3cbb071","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-25T09:11:16.302707998Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-c41d450f-e9a8-4c64-8bfb-af031e282581

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c41d450f-e9a8-4c64-8bfb-af031e282581
Content-Type: application/json

--- response: 200 in 15 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-c41d450f-e9a8-4c64-8bfb-af031e282581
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

{"items":[{"id":"led_43b24808-5d64-49bb-a0d2-97fa51136d8c","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-25T09:11:16.251257860Z"},{"id":"led_8ded8f41-6750-425c-aebe-000107089e0d","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_87d7b11f-9fdb-44ad-a477-fe70d3cbb071","createdAt":"2026-12-25T09:11:16.302707998Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8f39d2a8-a042-4e57-bfcd-3750bc133eee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8f39d2a8-a042-4e57-bfcd-3750bc133eee
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8f39d2a8-a042-4e57-bfcd-3750bc133eee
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
correlation: qa-e8420350-fc14-4582-be82-a3c5f40f95d6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8420350-fc14-4582-be82-a3c5f40f95d6
Content-Type: application/json

--- request body ---
{"handle":"qa-5f0cf46e1d0c","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 25 Dec 2026 09:11:16 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e8420350-fc14-4582-be82-a3c5f40f95d6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 277
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e8420350-fc14-4582-be82-a3c5f40f95d6"}
```
