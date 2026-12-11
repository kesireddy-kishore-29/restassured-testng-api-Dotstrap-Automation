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
| 1 | `POST /v1/accounts` | 201 | 325 | `qa-7ff5d8c9-550a-48a7-b7a4-4e218c6d91c6` |
| 2 | `POST /v1/auth/token` | 200 | 46 | `qa-804e8f87-8964-4884-8ebb-b3cd5e84a756` |
| 3 | `GET /v1/credits/balance` | 200 | 49 | `qa-f99812a8-6c22-4741-b824-92d5973c6ceb` |
| 4 | `POST /v1/credits/purchases` | 201 | 28 | `qa-63106a3f-0379-45c4-a148-dcb706512da5` |
| 5 | `GET /v1/credits/ledger` | 200 | 35 | `qa-ee708400-6af8-4aea-bc9d-be673d62c8c0` |
| 6 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-fa2a468e-5a1f-4319-aaaf-f6ada476bc04` |
| 7 | `POST /v1/auth/token` | 401 | 5 | `qa-bf5cd3ae-72ac-4f64-aaf9-c23b7f83798a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7ff5d8c9-550a-48a7-b7a4-4e218c6d91c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ff5d8c9-550a-48a7-b7a4-4e218c6d91c6
Content-Type: application/json

--- request body ---
{"handle":"qa-8adbb7524774","displayName":"QA 8adbb7524774","password":"****","region":"in"}

--- response: 201 in 325 ms ---
Date: Sat, 05 Dec 2026 10:53:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ff5d8c9-550a-48a7-b7a4-4e218c6d91c6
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
Location: /v1/accounts/qa-8adbb7524774
X-Served-Region: in
Content-Length: 181

{"id":"acc_c0f5ebff-78f2-4bd7-8015-44de19c93697","handle":"qa-8adbb7524774","displayName":"QA 8adbb7524774","region":"in","role":"user","createdAt":"2026-12-05T10:53:47.383782554Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-804e8f87-8964-4884-8ebb-b3cd5e84a756

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-804e8f87-8964-4884-8ebb-b3cd5e84a756
Content-Type: application/json

--- request body ---
{"handle":"qa-8adbb7524774","password":"****"}

--- response: 200 in 46 ms ---
Date: Sat, 05 Dec 2026 10:53:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-804e8f87-8964-4884-8ebb-b3cd5e84a756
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c0f5ebff-78f2-4bd7-8015-44de19c93697"}
```

## 3. GET /v1/credits/balance

```text
#3 GET http://localhost:7070/v1/credits/balance
correlation: qa-f99812a8-6c22-4741-b824-92d5973c6ceb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f99812a8-6c22-4741-b824-92d5973c6ceb
Content-Type: application/json

--- response: 200 in 49 ms ---
Date: Sat, 05 Dec 2026 10:53:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-f99812a8-6c22-4741-b824-92d5973c6ceb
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

{"balance":5,"currency":"credits","accountId":"acc_c0f5ebff-78f2-4bd7-8015-44de19c93697"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-63106a3f-0379-45c4-a148-dcb706512da5

--- request headers ---
Accept: application/json
Idempotency-Key: qa-7f80cc9076d14191b670ab1e24004ac4
X-Correlation-Id: qa-63106a3f-0379-45c4-a148-dcb706512da5
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 28 ms ---
Date: Sat, 05 Dec 2026 10:53:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-63106a3f-0379-45c4-a148-dcb706512da5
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
Location: /v1/credits/purchases/pur_5a212c4f-460c-4b46-abde-606b3fcf5878
Content-Length: 144

{"id":"pur_5a212c4f-460c-4b46-abde-606b3fcf5878","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-05T10:53:47.896023012Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-ee708400-6af8-4aea-bc9d-be673d62c8c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ee708400-6af8-4aea-bc9d-be673d62c8c0
Content-Type: application/json

--- response: 200 in 35 ms ---
Date: Sat, 05 Dec 2026 10:53:47 GMT
Content-Type: application/json
X-Correlation-Id: qa-ee708400-6af8-4aea-bc9d-be673d62c8c0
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

{"items":[{"id":"led_f23bcf5d-e9d9-4dbb-9a1d-1696ae89c394","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-05T10:53:47.383802444Z"},{"id":"led_8f8e1567-5fe8-4c90-94b7-bfde4ee22b9b","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_5a212c4f-460c-4b46-abde-606b3fcf5878","createdAt":"2026-12-05T10:53:47.896023012Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fa2a468e-5a1f-4319-aaaf-f6ada476bc04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa2a468e-5a1f-4319-aaaf-f6ada476bc04
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fa2a468e-5a1f-4319-aaaf-f6ada476bc04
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
correlation: qa-bf5cd3ae-72ac-4f64-aaf9-c23b7f83798a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bf5cd3ae-72ac-4f64-aaf9-c23b7f83798a
Content-Type: application/json

--- request body ---
{"handle":"qa-8adbb7524774","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bf5cd3ae-72ac-4f64-aaf9-c23b7f83798a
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bf5cd3ae-72ac-4f64-aaf9-c23b7f83798a"}
```
