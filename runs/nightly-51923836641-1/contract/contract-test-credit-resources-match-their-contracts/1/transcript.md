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
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-1b3435f8-0bd4-4f25-aeb4-61c76bbd92c1` |
| 2 | `POST /v1/auth/token` | 200 | 16 | `qa-72f4f51a-791b-4653-961a-50e12ca9ed58` |
| 3 | `GET /v1/credits/balance` | 200 | 7 | `qa-05bcba2a-0de0-4b13-ba06-8b63341ef0aa` |
| 4 | `POST /v1/credits/purchases` | 201 | 19 | `qa-f57ecc43-453e-414c-bfec-11f63e4aa79a` |
| 5 | `GET /v1/credits/ledger` | 200 | 9 | `qa-39ff987a-9fe2-47cc-97bd-e41a351ad5b7` |
| 6 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-28c10823-d636-4249-a4c8-59ae8cf95558` |
| 7 | `POST /v1/auth/token` | 401 | 10 | `qa-8aee688b-a9f4-4152-aeaf-833441299ee5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1b3435f8-0bd4-4f25-aeb4-61c76bbd92c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b3435f8-0bd4-4f25-aeb4-61c76bbd92c1
Content-Type: application/json

--- request body ---
{"handle":"qa-b9ed5dbc27bd","displayName":"QA b9ed5dbc27bd","password":"****","region":"in"}

--- response: 201 in 23 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b3435f8-0bd4-4f25-aeb4-61c76bbd92c1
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
Location: /v1/accounts/qa-b9ed5dbc27bd
X-Served-Region: in
Content-Length: 181

{"id":"acc_d5e6d691-ae9d-4427-bff8-efc34f507306","handle":"qa-b9ed5dbc27bd","displayName":"QA b9ed5dbc27bd","region":"in","role":"user","createdAt":"2026-12-26T08:47:57.223399506Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-72f4f51a-791b-4653-961a-50e12ca9ed58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72f4f51a-791b-4653-961a-50e12ca9ed58
Content-Type: application/json

--- request body ---
{"handle":"qa-b9ed5dbc27bd","password":"****"}

--- response: 200 in 16 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-72f4f51a-791b-4653-961a-50e12ca9ed58
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 279
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d5e6d691-ae9d-4427-bff8-efc34f507306"}
```

## 3. GET /v1/credits/balance

```text
#3 GET http://localhost:7070/v1/credits/balance
correlation: qa-05bcba2a-0de0-4b13-ba06-8b63341ef0aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05bcba2a-0de0-4b13-ba06-8b63341ef0aa
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-05bcba2a-0de0-4b13-ba06-8b63341ef0aa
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

{"balance":5,"currency":"credits","accountId":"acc_d5e6d691-ae9d-4427-bff8-efc34f507306"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-f57ecc43-453e-414c-bfec-11f63e4aa79a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-149595b8427d49e98a26982b46946df8
X-Correlation-Id: qa-f57ecc43-453e-414c-bfec-11f63e4aa79a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 19 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-f57ecc43-453e-414c-bfec-11f63e4aa79a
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
Location: /v1/credits/purchases/pur_69a0a145-3594-487e-8286-68ad19faf4b0
Content-Length: 144

{"id":"pur_69a0a145-3594-487e-8286-68ad19faf4b0","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-26T08:47:57.274832329Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-39ff987a-9fe2-47cc-97bd-e41a351ad5b7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39ff987a-9fe2-47cc-97bd-e41a351ad5b7
Content-Type: application/json

--- response: 200 in 9 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-39ff987a-9fe2-47cc-97bd-e41a351ad5b7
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

{"items":[{"id":"led_e22d0b0b-362d-4f3d-be80-e5f518a8da43","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-26T08:47:57.223438310Z"},{"id":"led_8ded58af-7ef6-4b4d-9bca-ff7e342f41ca","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_69a0a145-3594-487e-8286-68ad19faf4b0","createdAt":"2026-12-26T08:47:57.274832329Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-28c10823-d636-4249-a4c8-59ae8cf95558

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28c10823-d636-4249-a4c8-59ae8cf95558
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: text/plain
X-Correlation-Id: qa-28c10823-d636-4249-a4c8-59ae8cf95558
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
correlation: qa-8aee688b-a9f4-4152-aeaf-833441299ee5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8aee688b-a9f4-4152-aeaf-833441299ee5
Content-Type: application/json

--- request body ---
{"handle":"qa-b9ed5dbc27bd","password":"****"}

--- response: 401 in 10 ms ---
Date: Sat, 26 Dec 2026 08:47:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8aee688b-a9f4-4152-aeaf-833441299ee5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 274
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8aee688b-a9f4-4152-aeaf-833441299ee5"}
```
