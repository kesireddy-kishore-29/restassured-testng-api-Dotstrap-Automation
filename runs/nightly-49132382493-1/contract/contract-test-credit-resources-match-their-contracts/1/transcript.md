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
| 1 | `POST /v1/accounts` | 201 | 563 | `qa-b2623fa6-f1bc-417b-a5ec-08b39db7f43e` |
| 2 | `POST /v1/auth/token` | 200 | 36 | `qa-cf3807ea-0a8f-4246-88f9-229086644af7` |
| 3 | `GET /v1/credits/balance` | 200 | 51 | `qa-c928552f-60aa-4f96-854b-7ded984999f2` |
| 4 | `POST /v1/credits/purchases` | 201 | 22 | `qa-3646836c-ad87-430e-99a4-9a8aac99958f` |
| 5 | `GET /v1/credits/ledger` | 200 | 33 | `qa-cb8c94b4-b8ac-49ef-8b96-139bcbd4b917` |
| 6 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-3a7dc29f-0077-4133-8e4c-e7a7575ce2dd` |
| 7 | `POST /v1/auth/token` | 401 | 31 | `qa-0ed6beab-4f1a-4ca4-a5c5-9b026cd20c45` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b2623fa6-f1bc-417b-a5ec-08b39db7f43e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b2623fa6-f1bc-417b-a5ec-08b39db7f43e
Content-Type: application/json

--- request body ---
{"handle":"qa-0d786f679264","displayName":"QA 0d786f679264","password":"****","region":"in"}

--- response: 201 in 563 ms ---
Date: Sun, 13 Dec 2026 16:11:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-b2623fa6-f1bc-417b-a5ec-08b39db7f43e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-0d786f679264
X-Served-Region: in
Content-Length: 181

{"id":"acc_bb9b2fa5-0fb5-4bec-9b60-181c643a05c5","handle":"qa-0d786f679264","displayName":"QA 0d786f679264","region":"in","role":"user","createdAt":"2026-12-13T16:11:37.180650244Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-cf3807ea-0a8f-4246-88f9-229086644af7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf3807ea-0a8f-4246-88f9-229086644af7
Content-Type: application/json

--- request body ---
{"handle":"qa-0d786f679264","password":"****"}

--- response: 200 in 36 ms ---
Date: Sun, 13 Dec 2026 16:11:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf3807ea-0a8f-4246-88f9-229086644af7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 591
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bb9b2fa5-0fb5-4bec-9b60-181c643a05c5"}
```

## 3. GET /v1/credits/balance

```text
#3 GET http://localhost:7070/v1/credits/balance
correlation: qa-c928552f-60aa-4f96-854b-7ded984999f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c928552f-60aa-4f96-854b-7ded984999f2
Content-Type: application/json

--- response: 200 in 51 ms ---
Date: Sun, 13 Dec 2026 16:11:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-c928552f-60aa-4f96-854b-7ded984999f2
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

{"balance":5,"currency":"credits","accountId":"acc_bb9b2fa5-0fb5-4bec-9b60-181c643a05c5"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-3646836c-ad87-430e-99a4-9a8aac99958f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-1afaec79399a4adabde6ff6efeb276df
X-Correlation-Id: qa-3646836c-ad87-430e-99a4-9a8aac99958f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-3646836c-ad87-430e-99a4-9a8aac99958f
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
Location: /v1/credits/purchases/pur_14380ba5-79dc-43ac-8f7a-5a39ee923b5a
Content-Length: 144

{"id":"pur_14380ba5-79dc-43ac-8f7a-5a39ee923b5a","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-13T16:11:37.845491290Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-cb8c94b4-b8ac-49ef-8b96-139bcbd4b917

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb8c94b4-b8ac-49ef-8b96-139bcbd4b917
Content-Type: application/json

--- response: 200 in 33 ms ---
Date: Sun, 13 Dec 2026 16:11:37 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb8c94b4-b8ac-49ef-8b96-139bcbd4b917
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

{"items":[{"id":"led_e3033451-a024-4557-8b89-e45aa39dd28c","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-13T16:11:37.180675892Z"},{"id":"led_8d3197af-66ba-4da4-8a78-2b5f93bc44e0","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_14380ba5-79dc-43ac-8f7a-5a39ee923b5a","createdAt":"2026-12-13T16:11:37.845491290Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3a7dc29f-0077-4133-8e4c-e7a7575ce2dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a7dc29f-0077-4133-8e4c-e7a7575ce2dd
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:37 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3a7dc29f-0077-4133-8e4c-e7a7575ce2dd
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
correlation: qa-0ed6beab-4f1a-4ca4-a5c5-9b026cd20c45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ed6beab-4f1a-4ca4-a5c5-9b026cd20c45
Content-Type: application/json

--- request body ---
{"handle":"qa-0d786f679264","password":"****"}

--- response: 401 in 31 ms ---
Date: Sun, 13 Dec 2026 16:11:37 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0ed6beab-4f1a-4ca4-a5c5-9b026cd20c45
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0ed6beab-4f1a-4ca4-a5c5-9b026cd20c45"}
```
