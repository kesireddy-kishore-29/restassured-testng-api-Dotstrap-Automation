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
| 1 | `POST /v1/accounts` | 201 | 449 | `qa-48133a4c-14bc-42f0-a47d-250967775d39` |
| 2 | `POST /v1/auth/token` | 200 | 57 | `qa-435c8c0f-86b9-4ee5-8535-310a698ed672` |
| 3 | `GET /v1/credits/balance` | 200 | 44 | `qa-2a29c3e7-2c3d-4893-9b8b-9cebb7728930` |
| 4 | `POST /v1/credits/purchases` | 201 | 28 | `qa-998a73a3-e536-4c52-9576-0788151cdeb3` |
| 5 | `GET /v1/credits/ledger` | 200 | 23 | `qa-66e294be-6886-4f67-97e5-ac23322987e7` |
| 6 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-cbe000e6-c057-44aa-9ea7-126633f40681` |
| 7 | `POST /v1/auth/token` | 401 | 39 | `qa-100c3a36-2d22-40d2-b7e9-f17da5b9bda2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-48133a4c-14bc-42f0-a47d-250967775d39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-48133a4c-14bc-42f0-a47d-250967775d39
Content-Type: application/json

--- request body ---
{"handle":"qa-f5fb53f41364","displayName":"QA f5fb53f41364","password":"****","region":"in"}

--- response: 201 in 449 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-48133a4c-14bc-42f0-a47d-250967775d39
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
Location: /v1/accounts/qa-f5fb53f41364
X-Served-Region: in
Content-Length: 181

{"id":"acc_d5790e24-8bd5-4e56-8e6a-83d07467dbba","handle":"qa-f5fb53f41364","displayName":"QA f5fb53f41364","region":"in","role":"user","createdAt":"2026-12-10T16:58:18.467367632Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-435c8c0f-86b9-4ee5-8535-310a698ed672

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-435c8c0f-86b9-4ee5-8535-310a698ed672
Content-Type: application/json

--- request body ---
{"handle":"qa-f5fb53f41364","password":"****"}

--- response: 200 in 57 ms ---
Date: Thu, 10 Dec 2026 16:58:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-435c8c0f-86b9-4ee5-8535-310a698ed672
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d5790e24-8bd5-4e56-8e6a-83d07467dbba"}
```

## 3. GET /v1/credits/balance

```text
#3 GET http://localhost:7070/v1/credits/balance
correlation: qa-2a29c3e7-2c3d-4893-9b8b-9cebb7728930

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2a29c3e7-2c3d-4893-9b8b-9cebb7728930
Content-Type: application/json

--- response: 200 in 44 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-2a29c3e7-2c3d-4893-9b8b-9cebb7728930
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

{"balance":5,"currency":"credits","accountId":"acc_d5790e24-8bd5-4e56-8e6a-83d07467dbba"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-998a73a3-e536-4c52-9576-0788151cdeb3

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e366602dcdd5472faf44e7c74a867b7b
X-Correlation-Id: qa-998a73a3-e536-4c52-9576-0788151cdeb3
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 28 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-998a73a3-e536-4c52-9576-0788151cdeb3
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
Location: /v1/credits/purchases/pur_18cf73ac-8087-4bf7-87da-f417043689d0
Content-Length: 144

{"id":"pur_18cf73ac-8087-4bf7-87da-f417043689d0","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-10T16:58:19.137787624Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-66e294be-6886-4f67-97e5-ac23322987e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-66e294be-6886-4f67-97e5-ac23322987e7
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-66e294be-6886-4f67-97e5-ac23322987e7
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

{"items":[{"id":"led_280b19d5-4fa3-4c5d-8d79-0c6f037fc0bd","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-10T16:58:18.467380243Z"},{"id":"led_90b50b06-23e3-428c-9ae2-96b757e5e01f","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_18cf73ac-8087-4bf7-87da-f417043689d0","createdAt":"2026-12-10T16:58:19.137787624Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cbe000e6-c057-44aa-9ea7-126633f40681

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbe000e6-c057-44aa-9ea7-126633f40681
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cbe000e6-c057-44aa-9ea7-126633f40681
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
correlation: qa-100c3a36-2d22-40d2-b7e9-f17da5b9bda2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-100c3a36-2d22-40d2-b7e9-f17da5b9bda2
Content-Type: application/json

--- request body ---
{"handle":"qa-f5fb53f41364","password":"****"}

--- response: 401 in 39 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-100c3a36-2d22-40d2-b7e9-f17da5b9bda2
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-100c3a36-2d22-40d2-b7e9-f17da5b9bda2"}
```
