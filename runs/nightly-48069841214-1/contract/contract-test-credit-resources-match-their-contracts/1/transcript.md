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
| 1 | `POST /v1/accounts` | 201 | 380 | `qa-0c0caefe-8db9-4829-a6e7-b51679a831df` |
| 2 | `POST /v1/auth/token` | 200 | 48 | `qa-07faec11-1e42-4351-a421-de8e9bafa469` |
| 3 | `GET /v1/credits/balance` | 200 | 48 | `qa-8cf49bff-9a2e-42fa-b31f-a553adfd738a` |
| 4 | `POST /v1/credits/purchases` | 201 | 31 | `qa-3854d048-91cd-4601-9e04-eebf3bfdbe57` |
| 5 | `GET /v1/credits/ledger` | 200 | 42 | `qa-25230455-d6b4-40a6-92a4-f7c8dcd31f81` |
| 6 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-904b7ed5-c06c-4f9a-a6d4-b12520aeb91f` |
| 7 | `POST /v1/auth/token` | 401 | 27 | `qa-a33ff6b0-fc3e-4575-a457-3606e22be865` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0c0caefe-8db9-4829-a6e7-b51679a831df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c0caefe-8db9-4829-a6e7-b51679a831df
Content-Type: application/json

--- request body ---
{"handle":"qa-d8d436047892","displayName":"QA d8d436047892","password":"****","region":"in"}

--- response: 201 in 380 ms ---
Date: Tue, 08 Dec 2026 13:25:16 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c0caefe-8db9-4829-a6e7-b51679a831df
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
Location: /v1/accounts/qa-d8d436047892
X-Served-Region: in
Content-Length: 181

{"id":"acc_648b53ee-5f17-4edc-abd9-30e8c5e50941","handle":"qa-d8d436047892","displayName":"QA d8d436047892","region":"in","role":"user","createdAt":"2026-12-08T13:25:16.608874299Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-07faec11-1e42-4351-a421-de8e9bafa469

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07faec11-1e42-4351-a421-de8e9bafa469
Content-Type: application/json

--- request body ---
{"handle":"qa-d8d436047892","password":"****"}

--- response: 200 in 48 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-07faec11-1e42-4351-a421-de8e9bafa469
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_648b53ee-5f17-4edc-abd9-30e8c5e50941"}
```

## 3. GET /v1/credits/balance

```text
#3 GET http://localhost:7070/v1/credits/balance
correlation: qa-8cf49bff-9a2e-42fa-b31f-a553adfd738a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8cf49bff-9a2e-42fa-b31f-a553adfd738a
Content-Type: application/json

--- response: 200 in 48 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-8cf49bff-9a2e-42fa-b31f-a553adfd738a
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

{"balance":5,"currency":"credits","accountId":"acc_648b53ee-5f17-4edc-abd9-30e8c5e50941"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-3854d048-91cd-4601-9e04-eebf3bfdbe57

--- request headers ---
Accept: application/json
Idempotency-Key: qa-bbc851fa8edf409a80d203d308d6d149
X-Correlation-Id: qa-3854d048-91cd-4601-9e04-eebf3bfdbe57
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 31 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-3854d048-91cd-4601-9e04-eebf3bfdbe57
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
Location: /v1/credits/purchases/pur_fd2f1215-2d89-4656-90a5-409600714e13
Content-Length: 144

{"id":"pur_fd2f1215-2d89-4656-90a5-409600714e13","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-08T13:25:17.266563126Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-25230455-d6b4-40a6-92a4-f7c8dcd31f81

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25230455-d6b4-40a6-92a4-f7c8dcd31f81
Content-Type: application/json

--- response: 200 in 42 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-25230455-d6b4-40a6-92a4-f7c8dcd31f81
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

{"items":[{"id":"led_4cafc8b2-9c7d-4d85-8076-ce24990ee9b0","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-08T13:25:16.609167675Z"},{"id":"led_3a2d0a86-dcba-408e-88e2-6847cec09934","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_fd2f1215-2d89-4656-90a5-409600714e13","createdAt":"2026-12-08T13:25:17.266563126Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-904b7ed5-c06c-4f9a-a6d4-b12520aeb91f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-904b7ed5-c06c-4f9a-a6d4-b12520aeb91f
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-904b7ed5-c06c-4f9a-a6d4-b12520aeb91f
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
correlation: qa-a33ff6b0-fc3e-4575-a457-3606e22be865

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a33ff6b0-fc3e-4575-a457-3606e22be865
Content-Type: application/json

--- request body ---
{"handle":"qa-d8d436047892","password":"****"}

--- response: 401 in 27 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a33ff6b0-fc3e-4575-a457-3606e22be865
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a33ff6b0-fc3e-4575-a457-3606e22be865"}
```
