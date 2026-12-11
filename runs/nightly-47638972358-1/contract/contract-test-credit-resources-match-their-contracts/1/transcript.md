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
| 1 | `POST /v1/accounts` | 201 | 379 | `qa-e0f5a2d7-ec48-494f-bff0-7a20719235aa` |
| 2 | `POST /v1/auth/token` | 200 | 42 | `qa-fb32b197-5134-47c3-953c-9134dced7d3f` |
| 3 | `GET /v1/credits/balance` | 200 | 33 | `qa-ff06c39b-67ec-4805-9fc1-6d17aceed048` |
| 4 | `POST /v1/credits/purchases` | 201 | 24 | `qa-62682fa0-5d5c-4cb8-838a-5b72a0608c12` |
| 5 | `GET /v1/credits/ledger` | 200 | 27 | `qa-70aa1ba5-53da-4877-9772-554de0dfbf97` |
| 6 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-3dc487b9-627b-4949-99d3-0b2e96c1d62b` |
| 7 | `POST /v1/auth/token` | 401 | 15 | `qa-9434eb43-cd94-4a38-9f6e-d6d91386219a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e0f5a2d7-ec48-494f-bff0-7a20719235aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0f5a2d7-ec48-494f-bff0-7a20719235aa
Content-Type: application/json

--- request body ---
{"handle":"qa-089f9b2e59c2","displayName":"QA 089f9b2e59c2","password":"****","region":"in"}

--- response: 201 in 379 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0f5a2d7-ec48-494f-bff0-7a20719235aa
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
Location: /v1/accounts/qa-089f9b2e59c2
X-Served-Region: in
Content-Length: 181

{"id":"acc_4fc157c9-7d6f-4622-89af-cc14e93ad2f5","handle":"qa-089f9b2e59c2","displayName":"QA 089f9b2e59c2","region":"in","role":"user","createdAt":"2026-12-06T10:33:00.158281996Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-fb32b197-5134-47c3-953c-9134dced7d3f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb32b197-5134-47c3-953c-9134dced7d3f
Content-Type: application/json

--- request body ---
{"handle":"qa-089f9b2e59c2","password":"****"}

--- response: 200 in 42 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb32b197-5134-47c3-953c-9134dced7d3f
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4fc157c9-7d6f-4622-89af-cc14e93ad2f5"}
```

## 3. GET /v1/credits/balance

```text
#3 GET http://localhost:7070/v1/credits/balance
correlation: qa-ff06c39b-67ec-4805-9fc1-6d17aceed048

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff06c39b-67ec-4805-9fc1-6d17aceed048
Content-Type: application/json

--- response: 200 in 33 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-ff06c39b-67ec-4805-9fc1-6d17aceed048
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

{"balance":5,"currency":"credits","accountId":"acc_4fc157c9-7d6f-4622-89af-cc14e93ad2f5"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-62682fa0-5d5c-4cb8-838a-5b72a0608c12

--- request headers ---
Accept: application/json
Idempotency-Key: qa-73c76cc644bd4996bb2905e70bb91ebd
X-Correlation-Id: qa-62682fa0-5d5c-4cb8-838a-5b72a0608c12
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 24 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-62682fa0-5d5c-4cb8-838a-5b72a0608c12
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
Location: /v1/credits/purchases/pur_da52c0c4-777c-4fda-88ed-5caa7dbb05de
Content-Length: 144

{"id":"pur_da52c0c4-777c-4fda-88ed-5caa7dbb05de","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-06T10:33:00.602196144Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-70aa1ba5-53da-4877-9772-554de0dfbf97

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70aa1ba5-53da-4877-9772-554de0dfbf97
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-70aa1ba5-53da-4877-9772-554de0dfbf97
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

{"items":[{"id":"led_07e40030-ba6a-4007-9c8f-c87cb541089a","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-06T10:33:00.158311850Z"},{"id":"led_67429d36-6f60-4782-b858-169a04202da9","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_da52c0c4-777c-4fda-88ed-5caa7dbb05de","createdAt":"2026-12-06T10:33:00.602196144Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3dc487b9-627b-4949-99d3-0b2e96c1d62b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3dc487b9-627b-4949-99d3-0b2e96c1d62b
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3dc487b9-627b-4949-99d3-0b2e96c1d62b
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
correlation: qa-9434eb43-cd94-4a38-9f6e-d6d91386219a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9434eb43-cd94-4a38-9f6e-d6d91386219a
Content-Type: application/json

--- request body ---
{"handle":"qa-089f9b2e59c2","password":"****"}

--- response: 401 in 15 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9434eb43-cd94-4a38-9f6e-d6d91386219a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9434eb43-cd94-4a38-9f6e-d6d91386219a"}
```
