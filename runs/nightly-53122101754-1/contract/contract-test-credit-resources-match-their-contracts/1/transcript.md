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
| 1 | `POST /v1/accounts` | 201 | 496 | `qa-21357eef-e887-4e5e-9691-ba0995e809c2` |
| 2 | `POST /v1/auth/token` | 200 | 55 | `qa-3fc88885-bc66-4e80-9097-05aea2a45aa2` |
| 3 | `GET /v1/credits/balance` | 200 | 35 | `qa-ab04be1b-de54-4df0-b933-ae0db3d3eff3` |
| 4 | `POST /v1/credits/purchases` | 201 | 42 | `qa-05e54cd1-6032-469e-9efc-29afd31f67ae` |
| 5 | `GET /v1/credits/ledger` | 200 | 33 | `qa-ebf3cd40-190b-4bb8-a6c9-371b2a4857a8` |
| 6 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-c24bb9cd-5a1f-4a04-9808-ae86d6f9d993` |
| 7 | `POST /v1/auth/token` | 401 | 11 | `qa-ed027a89-1be6-47b0-ac55-87887d8d936f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-21357eef-e887-4e5e-9691-ba0995e809c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-21357eef-e887-4e5e-9691-ba0995e809c2
Content-Type: application/json

--- request body ---
{"handle":"qa-7c6d098e3cf1","displayName":"QA 7c6d098e3cf1","password":"****","region":"in"}

--- response: 201 in 496 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-21357eef-e887-4e5e-9691-ba0995e809c2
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
Location: /v1/accounts/qa-7c6d098e3cf1
X-Served-Region: in
Content-Length: 181

{"id":"acc_1a3fe0bb-0f20-4448-8404-5c326b5e9f4e","handle":"qa-7c6d098e3cf1","displayName":"QA 7c6d098e3cf1","region":"in","role":"user","createdAt":"2027-01-01T09:55:08.139270497Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-3fc88885-bc66-4e80-9097-05aea2a45aa2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3fc88885-bc66-4e80-9097-05aea2a45aa2
Content-Type: application/json

--- request body ---
{"handle":"qa-7c6d098e3cf1","password":"****"}

--- response: 200 in 55 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-3fc88885-bc66-4e80-9097-05aea2a45aa2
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1a3fe0bb-0f20-4448-8404-5c326b5e9f4e"}
```

## 3. GET /v1/credits/balance

```text
#3 GET http://localhost:7070/v1/credits/balance
correlation: qa-ab04be1b-de54-4df0-b933-ae0db3d3eff3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab04be1b-de54-4df0-b933-ae0db3d3eff3
Content-Type: application/json

--- response: 200 in 35 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab04be1b-de54-4df0-b933-ae0db3d3eff3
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

{"balance":5,"currency":"credits","accountId":"acc_1a3fe0bb-0f20-4448-8404-5c326b5e9f4e"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-05e54cd1-6032-469e-9efc-29afd31f67ae

--- request headers ---
Accept: application/json
Idempotency-Key: qa-15e21b6d4d7346fd8065631e7e7ded36
X-Correlation-Id: qa-05e54cd1-6032-469e-9efc-29afd31f67ae
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 42 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-05e54cd1-6032-469e-9efc-29afd31f67ae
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
Location: /v1/credits/purchases/pur_217047ec-cb9d-4bd0-8a1c-3dbb51664cf2
Content-Length: 144

{"id":"pur_217047ec-cb9d-4bd0-8a1c-3dbb51664cf2","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2027-01-01T09:55:08.907157522Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-ebf3cd40-190b-4bb8-a6c9-371b2a4857a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ebf3cd40-190b-4bb8-a6c9-371b2a4857a8
Content-Type: application/json

--- response: 200 in 33 ms ---
Date: Fri, 01 Jan 2027 09:55:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-ebf3cd40-190b-4bb8-a6c9-371b2a4857a8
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

{"items":[{"id":"led_7d03982c-7f90-4ea4-9857-0b105aae40da","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2027-01-01T09:55:08.139282419Z"},{"id":"led_cb7946c4-f83c-483b-8af2-4c590a91980d","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_217047ec-cb9d-4bd0-8a1c-3dbb51664cf2","createdAt":"2027-01-01T09:55:08.907157522Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c24bb9cd-5a1f-4a04-9808-ae86d6f9d993

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c24bb9cd-5a1f-4a04-9808-ae86d6f9d993
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c24bb9cd-5a1f-4a04-9808-ae86d6f9d993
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
correlation: qa-ed027a89-1be6-47b0-ac55-87887d8d936f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed027a89-1be6-47b0-ac55-87887d8d936f
Content-Type: application/json

--- request body ---
{"handle":"qa-7c6d098e3cf1","password":"****"}

--- response: 401 in 11 ms ---
Date: Fri, 01 Jan 2027 09:55:09 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ed027a89-1be6-47b0-ac55-87887d8d936f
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ed027a89-1be6-47b0-ac55-87887d8d936f"}
```
