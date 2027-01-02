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
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-186a88c8-389e-46aa-96bf-664dc0b6779c` |
| 2 | `POST /v1/auth/token` | 200 | 13 | `qa-230bac86-38c0-498a-b4d7-a9ca6306117b` |
| 3 | `GET /v1/credits/balance` | 200 | 8 | `qa-6ba8014f-7400-4af8-9976-1a759d1b4434` |
| 4 | `POST /v1/credits/purchases` | 201 | 33 | `qa-3fa4c155-7a9c-41df-be06-70aa84400bc4` |
| 5 | `GET /v1/credits/ledger` | 200 | 8 | `qa-d3633e17-271a-4d0a-bcbc-543d45a1c830` |
| 6 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-fd4fe8de-cfdd-4922-ab39-156e71d7132d` |
| 7 | `POST /v1/auth/token` | 401 | 8 | `qa-78fe3fe7-882a-488d-a15d-29c6df08944a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-186a88c8-389e-46aa-96bf-664dc0b6779c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-186a88c8-389e-46aa-96bf-664dc0b6779c
Content-Type: application/json

--- request body ---
{"handle":"qa-cfb5c2873d0e","displayName":"QA cfb5c2873d0e","password":"****","region":"in"}

--- response: 201 in 24 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-186a88c8-389e-46aa-96bf-664dc0b6779c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 284
RateLimit-Reset: 7
Location: /v1/accounts/qa-cfb5c2873d0e
X-Served-Region: in
Content-Length: 181

{"id":"acc_8f16a44b-cf54-42c4-a17b-3eb3dbe5d81c","handle":"qa-cfb5c2873d0e","displayName":"QA cfb5c2873d0e","region":"in","role":"user","createdAt":"2026-12-27T08:59:01.143572961Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-230bac86-38c0-498a-b4d7-a9ca6306117b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-230bac86-38c0-498a-b4d7-a9ca6306117b
Content-Type: application/json

--- request body ---
{"handle":"qa-cfb5c2873d0e","password":"****"}

--- response: 200 in 13 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-230bac86-38c0-498a-b4d7-a9ca6306117b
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8f16a44b-cf54-42c4-a17b-3eb3dbe5d81c"}
```

## 3. GET /v1/credits/balance

```text
#3 GET http://localhost:7070/v1/credits/balance
correlation: qa-6ba8014f-7400-4af8-9976-1a759d1b4434

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ba8014f-7400-4af8-9976-1a759d1b4434
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ba8014f-7400-4af8-9976-1a759d1b4434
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

{"balance":5,"currency":"credits","accountId":"acc_8f16a44b-cf54-42c4-a17b-3eb3dbe5d81c"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-3fa4c155-7a9c-41df-be06-70aa84400bc4

--- request headers ---
Accept: application/json
Idempotency-Key: qa-037ee95a2c71478a9f0c9e34edeecf0d
X-Correlation-Id: qa-3fa4c155-7a9c-41df-be06-70aa84400bc4
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 33 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-3fa4c155-7a9c-41df-be06-70aa84400bc4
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
Location: /v1/credits/purchases/pur_4077b8bf-d8b2-4980-bd36-d355ecd33adc
Content-Length: 144

{"id":"pur_4077b8bf-d8b2-4980-bd36-d355ecd33adc","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-27T08:59:01.181379273Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-d3633e17-271a-4d0a-bcbc-543d45a1c830

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3633e17-271a-4d0a-bcbc-543d45a1c830
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-d3633e17-271a-4d0a-bcbc-543d45a1c830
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

{"items":[{"id":"led_53571d4a-3e0c-4816-a15e-45aa4753684c","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-27T08:59:01.143582986Z"},{"id":"led_e3101fa7-9087-4400-8011-9784a46e1575","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_4077b8bf-d8b2-4980-bd36-d355ecd33adc","createdAt":"2026-12-27T08:59:01.181379273Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fd4fe8de-cfdd-4922-ab39-156e71d7132d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd4fe8de-cfdd-4922-ab39-156e71d7132d
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fd4fe8de-cfdd-4922-ab39-156e71d7132d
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
correlation: qa-78fe3fe7-882a-488d-a15d-29c6df08944a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78fe3fe7-882a-488d-a15d-29c6df08944a
Content-Type: application/json

--- request body ---
{"handle":"qa-cfb5c2873d0e","password":"****"}

--- response: 401 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-78fe3fe7-882a-488d-a15d-29c6df08944a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 278
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-78fe3fe7-882a-488d-a15d-29c6df08944a"}
```
