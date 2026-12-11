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
| 1 | `POST /v1/accounts` | 201 | 510 | `qa-9bb8366a-1009-494a-970b-1d5a14ee4f09` |
| 2 | `POST /v1/auth/token` | 200 | 64 | `qa-731e379d-0690-4133-b545-fcfb40056853` |
| 3 | `GET /v1/credits/balance` | 200 | 64 | `qa-42213aa8-3dc8-4d25-aeb6-3e0c55b3632b` |
| 4 | `POST /v1/credits/purchases` | 201 | 39 | `qa-2fe8f5be-8fed-41ae-8b40-30ba456a245c` |
| 5 | `GET /v1/credits/ledger` | 200 | 24 | `qa-5a9e5de1-ab9c-4c3c-8f19-7d37247a48cb` |
| 6 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-a1d7eb1e-09ce-4fa4-8ddc-3da8d6322fe0` |
| 7 | `POST /v1/auth/token` | 401 | 38 | `qa-8a102a17-94b5-47ee-83bd-e205fe9b2d00` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9bb8366a-1009-494a-970b-1d5a14ee4f09

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9bb8366a-1009-494a-970b-1d5a14ee4f09
Content-Type: application/json

--- request body ---
{"handle":"qa-2d315827e48e","displayName":"QA 2d315827e48e","password":"****","region":"in"}

--- response: 201 in 510 ms ---
Date: Tue, 01 Dec 2026 19:31:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-9bb8366a-1009-494a-970b-1d5a14ee4f09
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-2d315827e48e
X-Served-Region: in
Content-Length: 181

{"id":"acc_a2b18d7b-315c-4243-8654-9531f172dd18","handle":"qa-2d315827e48e","displayName":"QA 2d315827e48e","region":"in","role":"user","createdAt":"2026-12-01T19:31:38.670966171Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-731e379d-0690-4133-b545-fcfb40056853

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-731e379d-0690-4133-b545-fcfb40056853
Content-Type: application/json

--- request body ---
{"handle":"qa-2d315827e48e","password":"****"}

--- response: 200 in 64 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-731e379d-0690-4133-b545-fcfb40056853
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a2b18d7b-315c-4243-8654-9531f172dd18"}
```

## 3. GET /v1/credits/balance

```text
#3 GET http://localhost:7070/v1/credits/balance
correlation: qa-42213aa8-3dc8-4d25-aeb6-3e0c55b3632b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-42213aa8-3dc8-4d25-aeb6-3e0c55b3632b
Content-Type: application/json

--- response: 200 in 64 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-42213aa8-3dc8-4d25-aeb6-3e0c55b3632b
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

{"balance":5,"currency":"credits","accountId":"acc_a2b18d7b-315c-4243-8654-9531f172dd18"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-2fe8f5be-8fed-41ae-8b40-30ba456a245c

--- request headers ---
Accept: application/json
Idempotency-Key: qa-c8c6137efb9f4bb9a746a3d142d500e7
X-Correlation-Id: qa-2fe8f5be-8fed-41ae-8b40-30ba456a245c
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 39 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-2fe8f5be-8fed-41ae-8b40-30ba456a245c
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
Location: /v1/credits/purchases/pur_092c8124-fdf5-4231-aefe-c4aeee3a0d23
Content-Length: 144

{"id":"pur_092c8124-fdf5-4231-aefe-c4aeee3a0d23","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-01T19:31:39.490668167Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-5a9e5de1-ab9c-4c3c-8f19-7d37247a48cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a9e5de1-ab9c-4c3c-8f19-7d37247a48cb
Content-Type: application/json

--- response: 200 in 24 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a9e5de1-ab9c-4c3c-8f19-7d37247a48cb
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

{"items":[{"id":"led_b052d84a-4f5e-4337-811b-573a5337544f","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-01T19:31:38.671328782Z"},{"id":"led_79cf1e6a-1da3-4ee3-add2-7123b62e10d7","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_092c8124-fdf5-4231-aefe-c4aeee3a0d23","createdAt":"2026-12-01T19:31:39.490668167Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a1d7eb1e-09ce-4fa4-8ddc-3da8d6322fe0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1d7eb1e-09ce-4fa4-8ddc-3da8d6322fe0
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a1d7eb1e-09ce-4fa4-8ddc-3da8d6322fe0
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
correlation: qa-8a102a17-94b5-47ee-83bd-e205fe9b2d00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a102a17-94b5-47ee-83bd-e205fe9b2d00
Content-Type: application/json

--- request body ---
{"handle":"qa-2d315827e48e","password":"****"}

--- response: 401 in 38 ms ---
Date: Tue, 01 Dec 2026 19:31:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8a102a17-94b5-47ee-83bd-e205fe9b2d00
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8a102a17-94b5-47ee-83bd-e205fe9b2d00"}
```
