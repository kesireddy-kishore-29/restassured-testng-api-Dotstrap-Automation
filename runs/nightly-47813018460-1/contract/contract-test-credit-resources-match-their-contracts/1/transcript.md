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
| 1 | `POST /v1/accounts` | 201 | 514 | `qa-cc908fca-4891-4ed1-bfbb-30b970910a2f` |
| 2 | `POST /v1/auth/token` | 200 | 60 | `qa-11dccc0e-920c-4167-a9ca-4193e3eca88e` |
| 3 | `GET /v1/credits/balance` | 200 | 62 | `qa-2311ea04-2014-4f4c-8ee5-5e62c40ee617` |
| 4 | `POST /v1/credits/purchases` | 201 | 46 | `qa-a3d0f152-0dd4-40d7-8fb3-03fb233ffe21` |
| 5 | `GET /v1/credits/ledger` | 200 | 35 | `qa-863435ca-8066-4fac-b415-aa4c0cbda019` |
| 6 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-f8ccdebc-16f4-402b-94ac-5fee1f5365a5` |
| 7 | `POST /v1/auth/token` | 401 | 29 | `qa-03a566a5-8665-4d7b-b608-7dac32386cbd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cc908fca-4891-4ed1-bfbb-30b970910a2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc908fca-4891-4ed1-bfbb-30b970910a2f
Content-Type: application/json

--- request body ---
{"handle":"qa-a6148b88963c","displayName":"QA a6148b88963c","password":"****","region":"in"}

--- response: 201 in 514 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-cc908fca-4891-4ed1-bfbb-30b970910a2f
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
Location: /v1/accounts/qa-a6148b88963c
X-Served-Region: in
Content-Length: 181

{"id":"acc_e87744dd-f07a-4fe9-b80f-ba7e64dafb10","handle":"qa-a6148b88963c","displayName":"QA a6148b88963c","region":"in","role":"user","createdAt":"2026-12-07T11:44:48.111576433Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-11dccc0e-920c-4167-a9ca-4193e3eca88e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11dccc0e-920c-4167-a9ca-4193e3eca88e
Content-Type: application/json

--- request body ---
{"handle":"qa-a6148b88963c","password":"****"}

--- response: 200 in 60 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-11dccc0e-920c-4167-a9ca-4193e3eca88e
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e87744dd-f07a-4fe9-b80f-ba7e64dafb10"}
```

## 3. GET /v1/credits/balance

```text
#3 GET http://localhost:7070/v1/credits/balance
correlation: qa-2311ea04-2014-4f4c-8ee5-5e62c40ee617

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2311ea04-2014-4f4c-8ee5-5e62c40ee617
Content-Type: application/json

--- response: 200 in 62 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-2311ea04-2014-4f4c-8ee5-5e62c40ee617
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

{"balance":5,"currency":"credits","accountId":"acc_e87744dd-f07a-4fe9-b80f-ba7e64dafb10"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a3d0f152-0dd4-40d7-8fb3-03fb233ffe21

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a82218ee8efa4ff38b5f8de4bb2fb7bd
X-Correlation-Id: qa-a3d0f152-0dd4-40d7-8fb3-03fb233ffe21
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 46 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3d0f152-0dd4-40d7-8fb3-03fb233ffe21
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
Location: /v1/credits/purchases/pur_19f376ed-2c62-42c3-80ba-8ff353dd545c
Content-Length: 144

{"id":"pur_19f376ed-2c62-42c3-80ba-8ff353dd545c","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-07T11:44:48.844689027Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-863435ca-8066-4fac-b415-aa4c0cbda019

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-863435ca-8066-4fac-b415-aa4c0cbda019
Content-Type: application/json

--- response: 200 in 35 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-863435ca-8066-4fac-b415-aa4c0cbda019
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

{"items":[{"id":"led_8c1d4e7d-cc2d-4fa3-ac90-fcb15564f5e5","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-07T11:44:48.111597725Z"},{"id":"led_c3532751-26c3-4d90-a943-6afe40e1e2de","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_19f376ed-2c62-42c3-80ba-8ff353dd545c","createdAt":"2026-12-07T11:44:48.844689027Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f8ccdebc-16f4-402b-94ac-5fee1f5365a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8ccdebc-16f4-402b-94ac-5fee1f5365a5
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Mon, 07 Dec 2026 11:44:48 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f8ccdebc-16f4-402b-94ac-5fee1f5365a5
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
correlation: qa-03a566a5-8665-4d7b-b608-7dac32386cbd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03a566a5-8665-4d7b-b608-7dac32386cbd
Content-Type: application/json

--- request body ---
{"handle":"qa-a6148b88963c","password":"****"}

--- response: 401 in 29 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-03a566a5-8665-4d7b-b608-7dac32386cbd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-03a566a5-8665-4d7b-b608-7dac32386cbd"}
```
