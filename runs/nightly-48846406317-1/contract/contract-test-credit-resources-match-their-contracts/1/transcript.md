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
| 1 | `POST /v1/accounts` | 201 | 484 | `qa-e36afda3-1c21-43a1-9228-84e46759fa92` |
| 2 | `POST /v1/auth/token` | 200 | 63 | `qa-ce2ec56a-1e3f-4f7e-b3c7-49f76c60cb63` |
| 3 | `GET /v1/credits/balance` | 200 | 52 | `qa-6ce78dbe-f983-4a31-9eef-971e0de67abb` |
| 4 | `POST /v1/credits/purchases` | 201 | 34 | `qa-a0696ead-b3b9-4ec6-8bf6-b970314e602a` |
| 5 | `GET /v1/credits/ledger` | 200 | 46 | `qa-666cc9d7-da1a-4c37-a8d9-3561b37d7f46` |
| 6 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-2fb0b771-db23-410d-ad94-986397a32d51` |
| 7 | `POST /v1/auth/token` | 401 | 14 | `qa-362ce232-0caf-4307-b48f-404b079cfb8f` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e36afda3-1c21-43a1-9228-84e46759fa92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e36afda3-1c21-43a1-9228-84e46759fa92
Content-Type: application/json

--- request body ---
{"handle":"qa-e709587cd5a9","displayName":"QA e709587cd5a9","password":"****","region":"in"}

--- response: 201 in 484 ms ---
Date: Fri, 11 Dec 2026 18:22:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-e36afda3-1c21-43a1-9228-84e46759fa92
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
Location: /v1/accounts/qa-e709587cd5a9
X-Served-Region: in
Content-Length: 181

{"id":"acc_e56449a9-558d-45a6-997f-5c255de329ec","handle":"qa-e709587cd5a9","displayName":"QA e709587cd5a9","region":"in","role":"user","createdAt":"2026-12-11T18:22:14.581552698Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-ce2ec56a-1e3f-4f7e-b3c7-49f76c60cb63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce2ec56a-1e3f-4f7e-b3c7-49f76c60cb63
Content-Type: application/json

--- request body ---
{"handle":"qa-e709587cd5a9","password":"****"}

--- response: 200 in 63 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-ce2ec56a-1e3f-4f7e-b3c7-49f76c60cb63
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e56449a9-558d-45a6-997f-5c255de329ec"}
```

## 3. GET /v1/credits/balance

```text
#3 GET http://localhost:7070/v1/credits/balance
correlation: qa-6ce78dbe-f983-4a31-9eef-971e0de67abb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ce78dbe-f983-4a31-9eef-971e0de67abb
Content-Type: application/json

--- response: 200 in 52 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-6ce78dbe-f983-4a31-9eef-971e0de67abb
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

{"balance":5,"currency":"credits","accountId":"acc_e56449a9-558d-45a6-997f-5c255de329ec"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a0696ead-b3b9-4ec6-8bf6-b970314e602a

--- request headers ---
Accept: application/json
Idempotency-Key: qa-7128132212e04f1b886965ef1dbdf9ed
X-Correlation-Id: qa-a0696ead-b3b9-4ec6-8bf6-b970314e602a
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 34 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-a0696ead-b3b9-4ec6-8bf6-b970314e602a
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
Location: /v1/credits/purchases/pur_714fe784-df6e-4b8d-9ef2-eebb232b923b
Content-Length: 144

{"id":"pur_714fe784-df6e-4b8d-9ef2-eebb232b923b","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-11T18:22:15.299411228Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-666cc9d7-da1a-4c37-a8d9-3561b37d7f46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-666cc9d7-da1a-4c37-a8d9-3561b37d7f46
Content-Type: application/json

--- response: 200 in 46 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/json
X-Correlation-Id: qa-666cc9d7-da1a-4c37-a8d9-3561b37d7f46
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

{"items":[{"id":"led_a06edbf8-3e86-42af-99d6-3c9e8b332e53","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-11T18:22:14.581570604Z"},{"id":"led_3b9ae623-b316-41c7-bc70-aaf66d880607","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_714fe784-df6e-4b8d-9ef2-eebb232b923b","createdAt":"2026-12-11T18:22:15.299411228Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2fb0b771-db23-410d-ad94-986397a32d51

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fb0b771-db23-410d-ad94-986397a32d51
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2fb0b771-db23-410d-ad94-986397a32d51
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
correlation: qa-362ce232-0caf-4307-b48f-404b079cfb8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-362ce232-0caf-4307-b48f-404b079cfb8f
Content-Type: application/json

--- request body ---
{"handle":"qa-e709587cd5a9","password":"****"}

--- response: 401 in 14 ms ---
Date: Fri, 11 Dec 2026 18:22:15 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-362ce232-0caf-4307-b48f-404b079cfb8f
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-362ce232-0caf-4307-b48f-404b079cfb8f"}
```
