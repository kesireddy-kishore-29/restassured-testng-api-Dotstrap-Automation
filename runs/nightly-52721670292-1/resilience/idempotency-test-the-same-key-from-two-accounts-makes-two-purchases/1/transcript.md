# Transcript: Keys are scoped per account

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.IdempotencyTest#theSameKeyFromTwoAccountsMakesTwoPurchases` |
| Features | FEAT-IDEMP-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 11 | `qa-1bd4e4d7-903c-4557-aacd-977d11057e8e` |
| 2 | `POST /v1/accounts` | 201 | 10 | `qa-699ae9d1-9525-4e1c-b47c-bc62a798334e` |
| 3 | `POST /v1/auth/token` | 200 | 8 | `qa-1937f6ca-9136-4437-b2a7-93f8c4182d98` |
| 4 | `POST /v1/credits/purchases` | 201 | 6 | `qa-e984a993-da4c-4e7f-b658-0013cceba95d` |
| 5 | `POST /v1/auth/token` | 200 | 9 | `qa-12884514-e469-4ca0-b1a8-5db96820298e` |
| 6 | `POST /v1/credits/purchases` | 201 | 4 | `qa-0688a155-3369-4fc0-a986-e7bb7dcf1fe9` |
| 7 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-db76527f-f2b4-49d3-a19b-7e2e831256cd` |
| 8 | `POST /v1/auth/token` | 401 | 4 | `qa-4b2f537f-2368-4ca9-9bc6-28b562ac4744` |
| 9 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-f3813d0b-9a52-45e8-8edc-65db297e05b8` |
| 10 | `POST /v1/auth/token` | 401 | 5 | `qa-9d7da4ee-9b00-4e04-baaf-0d5574a19e18` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1bd4e4d7-903c-4557-aacd-977d11057e8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1bd4e4d7-903c-4557-aacd-977d11057e8e
Content-Type: application/json

--- request body ---
{"handle":"qa-430671cf6c53","displayName":"QA 430671cf6c53","password":"****","region":"eu"}

--- response: 201 in 11 ms ---
Date: Wed, 30 Dec 2026 09:31:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-1bd4e4d7-903c-4557-aacd-977d11057e8e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 577
RateLimit-Reset: 9
Location: /v1/accounts/qa-430671cf6c53
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b5adcb4b-c2f5-427d-a92c-45ec108b9c84","handle":"qa-430671cf6c53","displayName":"QA 430671cf6c53","region":"eu","role":"user","createdAt":"2026-12-30T09:31:22.493433283Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-699ae9d1-9525-4e1c-b47c-bc62a798334e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-699ae9d1-9525-4e1c-b47c-bc62a798334e
Content-Type: application/json

--- request body ---
{"handle":"qa-0b70abe8a078","displayName":"QA 0b70abe8a078","password":"****","region":"us"}

--- response: 201 in 10 ms ---
Date: Wed, 30 Dec 2026 09:31:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-699ae9d1-9525-4e1c-b47c-bc62a798334e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 575
RateLimit-Reset: 9
Location: /v1/accounts/qa-0b70abe8a078
X-Served-Region: us
Content-Length: 181

{"id":"acc_67abe57a-c48c-476b-9d97-ccbc92df51f9","handle":"qa-0b70abe8a078","displayName":"QA 0b70abe8a078","region":"us","role":"user","createdAt":"2026-12-30T09:31:22.510244671Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1937f6ca-9136-4437-b2a7-93f8c4182d98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1937f6ca-9136-4437-b2a7-93f8c4182d98
Content-Type: application/json

--- request body ---
{"handle":"qa-430671cf6c53","password":"****"}

--- response: 200 in 8 ms ---
Date: Wed, 30 Dec 2026 09:31:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-1937f6ca-9136-4437-b2a7-93f8c4182d98
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b5adcb4b-c2f5-427d-a92c-45ec108b9c84"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e984a993-da4c-4e7f-b658-0013cceba95d

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e8989c63cdcc4d0fba2aa74577c6a140
X-Correlation-Id: qa-e984a993-da4c-4e7f-b658-0013cceba95d
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-e984a993-da4c-4e7f-b658-0013cceba95d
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
X-Served-Region: eu
Location: /v1/credits/purchases/pur_8afb5963-8824-4209-93ce-7a7689b9abe7
Content-Length: 144

{"id":"pur_8afb5963-8824-4209-93ce-7a7689b9abe7","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-30T09:31:22.537636804Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-12884514-e469-4ca0-b1a8-5db96820298e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12884514-e469-4ca0-b1a8-5db96820298e
Content-Type: application/json

--- request body ---
{"handle":"qa-0b70abe8a078","password":"****"}

--- response: 200 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-12884514-e469-4ca0-b1a8-5db96820298e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_67abe57a-c48c-476b-9d97-ccbc92df51f9"}
```

## 6. POST /v1/credits/purchases

```text
#6 POST http://localhost:7070/v1/credits/purchases
correlation: qa-0688a155-3369-4fc0-a986-e7bb7dcf1fe9

--- request headers ---
Accept: application/json
Idempotency-Key: qa-e8989c63cdcc4d0fba2aa74577c6a140
X-Correlation-Id: qa-0688a155-3369-4fc0-a986-e7bb7dcf1fe9
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-0688a155-3369-4fc0-a986-e7bb7dcf1fe9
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
X-Served-Region: us
Location: /v1/credits/purchases/pur_53bfe4a0-bba0-4e0e-bb40-9d32eaca0ac5
Content-Length: 144

{"id":"pur_53bfe4a0-bba0-4e0e-bb40-9d32eaca0ac5","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-30T09:31:22.560923751Z"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-db76527f-f2b4-49d3-a19b-7e2e831256cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db76527f-f2b4-49d3-a19b-7e2e831256cd
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-db76527f-f2b4-49d3-a19b-7e2e831256cd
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
X-Served-Region: us
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-4b2f537f-2368-4ca9-9bc6-28b562ac4744

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b2f537f-2368-4ca9-9bc6-28b562ac4744
Content-Type: application/json

--- request body ---
{"handle":"qa-0b70abe8a078","password":"****"}

--- response: 401 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4b2f537f-2368-4ca9-9bc6-28b562ac4744
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4b2f537f-2368-4ca9-9bc6-28b562ac4744"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f3813d0b-9a52-45e8-8edc-65db297e05b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3813d0b-9a52-45e8-8edc-65db297e05b8
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Wed, 30 Dec 2026 09:31:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f3813d0b-9a52-45e8-8edc-65db297e05b8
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
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-9d7da4ee-9b00-4e04-baaf-0d5574a19e18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d7da4ee-9b00-4e04-baaf-0d5574a19e18
Content-Type: application/json

--- request body ---
{"handle":"qa-430671cf6c53","password":"****"}

--- response: 401 in 5 ms ---
Date: Wed, 30 Dec 2026 09:31:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9d7da4ee-9b00-4e04-baaf-0d5574a19e18
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9d7da4ee-9b00-4e04-baaf-0d5574a19e18"}
```
