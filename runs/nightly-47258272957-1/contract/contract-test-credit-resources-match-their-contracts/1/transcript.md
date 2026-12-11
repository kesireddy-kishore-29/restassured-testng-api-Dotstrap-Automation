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
| 1 | `POST /v1/accounts` | 201 | 472 | `qa-cbba5eb4-e2c4-4987-b4a0-17b2dcca30f4` |
| 2 | `POST /v1/auth/token` | 200 | 157 | `qa-8d3b4c18-abee-4047-9427-327f6018e274` |
| 3 | `GET /v1/credits/balance` | 200 | 71 | `qa-79c7ceba-db6d-4050-aaaf-bb0d46c44461` |
| 4 | `POST /v1/credits/purchases` | 201 | 44 | `qa-09c35f6d-85e4-4391-b1b4-740e651a20e4` |
| 5 | `GET /v1/credits/ledger` | 200 | 40 | `qa-262e5f0e-6f9a-4ca7-83c1-1b16dfd08214` |
| 6 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-4fb5b384-4338-4df4-8cbb-d859e8d02344` |
| 7 | `POST /v1/auth/token` | 401 | 45 | `qa-5dceef46-2591-437a-b2d7-9f47b7d12929` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cbba5eb4-e2c4-4987-b4a0-17b2dcca30f4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbba5eb4-e2c4-4987-b4a0-17b2dcca30f4
Content-Type: application/json

--- request body ---
{"handle":"qa-96910e3fba96","displayName":"QA 96910e3fba96","password":"****","region":"in"}

--- response: 201 in 472 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-cbba5eb4-e2c4-4987-b4a0-17b2dcca30f4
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
Location: /v1/accounts/qa-96910e3fba96
X-Served-Region: in
Content-Length: 181

{"id":"acc_a13664ef-b1ab-46b4-b78b-23fa0b26e567","handle":"qa-96910e3fba96","displayName":"QA 96910e3fba96","region":"in","role":"user","createdAt":"2026-12-04T03:19:51.455382879Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-8d3b4c18-abee-4047-9427-327f6018e274

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d3b4c18-abee-4047-9427-327f6018e274
Content-Type: application/json

--- request body ---
{"handle":"qa-96910e3fba96","password":"****"}

--- response: 200 in 157 ms ---
Date: Fri, 04 Dec 2026 03:19:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d3b4c18-abee-4047-9427-327f6018e274
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 592
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a13664ef-b1ab-46b4-b78b-23fa0b26e567"}
```

## 3. GET /v1/credits/balance

```text
#3 GET http://localhost:7070/v1/credits/balance
correlation: qa-79c7ceba-db6d-4050-aaaf-bb0d46c44461

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79c7ceba-db6d-4050-aaaf-bb0d46c44461
Content-Type: application/json

--- response: 200 in 71 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-79c7ceba-db6d-4050-aaaf-bb0d46c44461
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

{"balance":5,"currency":"credits","accountId":"acc_a13664ef-b1ab-46b4-b78b-23fa0b26e567"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-09c35f6d-85e4-4391-b1b4-740e651a20e4

--- request headers ---
Accept: application/json
Idempotency-Key: qa-bbd480a65109466099c0d9819a95fa2e
X-Correlation-Id: qa-09c35f6d-85e4-4391-b1b4-740e651a20e4
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 44 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-09c35f6d-85e4-4391-b1b4-740e651a20e4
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
Location: /v1/credits/purchases/pur_983a3a67-ae53-48c6-bcb7-dfa06c82a0a1
Content-Length: 144

{"id":"pur_983a3a67-ae53-48c6-bcb7-dfa06c82a0a1","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-04T03:19:52.319672587Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-262e5f0e-6f9a-4ca7-83c1-1b16dfd08214

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-262e5f0e-6f9a-4ca7-83c1-1b16dfd08214
Content-Type: application/json

--- response: 200 in 40 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-262e5f0e-6f9a-4ca7-83c1-1b16dfd08214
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

{"items":[{"id":"led_4d7f1922-d738-491f-8d00-f5391e118a50","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-04T03:19:51.455394440Z"},{"id":"led_f164f216-0c41-4424-9a87-933621e45dc1","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_983a3a67-ae53-48c6-bcb7-dfa06c82a0a1","createdAt":"2026-12-04T03:19:52.319672587Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4fb5b384-4338-4df4-8cbb-d859e8d02344

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fb5b384-4338-4df4-8cbb-d859e8d02344
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4fb5b384-4338-4df4-8cbb-d859e8d02344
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
correlation: qa-5dceef46-2591-437a-b2d7-9f47b7d12929

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5dceef46-2591-437a-b2d7-9f47b7d12929
Content-Type: application/json

--- request body ---
{"handle":"qa-96910e3fba96","password":"****"}

--- response: 401 in 45 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5dceef46-2591-437a-b2d7-9f47b7d12929
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5dceef46-2591-437a-b2d7-9f47b7d12929"}
```
