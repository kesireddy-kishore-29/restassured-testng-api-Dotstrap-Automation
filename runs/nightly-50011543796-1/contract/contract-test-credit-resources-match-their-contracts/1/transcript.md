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
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-52c429ec-f89f-4213-b7a0-fd1007b95ec4` |
| 2 | `POST /v1/auth/token` | 200 | 21 | `qa-fb0ab858-c024-4075-85ea-79fefe797e0d` |
| 3 | `GET /v1/credits/balance` | 200 | 13 | `qa-b03f377c-ea42-4a89-beef-74da4f5b6aaf` |
| 4 | `POST /v1/credits/purchases` | 201 | 23 | `qa-8357256a-9b85-4064-955a-c5cb40d2841b` |
| 5 | `GET /v1/credits/ledger` | 200 | 17 | `qa-4fbbc7de-13ee-4b24-b2e1-a99aa6c3e0de` |
| 6 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-f8dfe726-3522-41a4-a890-65ef2b024d13` |
| 7 | `POST /v1/auth/token` | 401 | 23 | `qa-1d444bd5-c8e8-4e1c-b737-fdd2037ca1fc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-52c429ec-f89f-4213-b7a0-fd1007b95ec4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-52c429ec-f89f-4213-b7a0-fd1007b95ec4
Content-Type: application/json

--- request body ---
{"handle":"qa-65b18b4f6a0d","displayName":"QA 65b18b4f6a0d","password":"****","region":"in"}

--- response: 201 in 18 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-52c429ec-f89f-4213-b7a0-fd1007b95ec4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 281
RateLimit-Reset: 5
Location: /v1/accounts/qa-65b18b4f6a0d
X-Served-Region: in
Content-Length: 181

{"id":"acc_dddaa5ae-f290-4fee-aa84-a4facd6ce4d9","handle":"qa-65b18b4f6a0d","displayName":"QA 65b18b4f6a0d","region":"in","role":"user","createdAt":"2026-12-17T08:36:01.271174054Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-fb0ab858-c024-4075-85ea-79fefe797e0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb0ab858-c024-4075-85ea-79fefe797e0d
Content-Type: application/json

--- request body ---
{"handle":"qa-65b18b4f6a0d","password":"****"}

--- response: 200 in 21 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb0ab858-c024-4075-85ea-79fefe797e0d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 279
RateLimit-Reset: 5
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dddaa5ae-f290-4fee-aa84-a4facd6ce4d9"}
```

## 3. GET /v1/credits/balance

```text
#3 GET http://localhost:7070/v1/credits/balance
correlation: qa-b03f377c-ea42-4a89-beef-74da4f5b6aaf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b03f377c-ea42-4a89-beef-74da4f5b6aaf
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-b03f377c-ea42-4a89-beef-74da4f5b6aaf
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

{"balance":5,"currency":"credits","accountId":"acc_dddaa5ae-f290-4fee-aa84-a4facd6ce4d9"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-8357256a-9b85-4064-955a-c5cb40d2841b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-cb969959329d4b05a473cee211e90d27
X-Correlation-Id: qa-8357256a-9b85-4064-955a-c5cb40d2841b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 23 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-8357256a-9b85-4064-955a-c5cb40d2841b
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
Location: /v1/credits/purchases/pur_0a2a61a6-ca12-4cd6-b610-d3707eae1f84
Content-Length: 144

{"id":"pur_0a2a61a6-ca12-4cd6-b610-d3707eae1f84","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-17T08:36:01.354671560Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-4fbbc7de-13ee-4b24-b2e1-a99aa6c3e0de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fbbc7de-13ee-4b24-b2e1-a99aa6c3e0de
Content-Type: application/json

--- response: 200 in 17 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-4fbbc7de-13ee-4b24-b2e1-a99aa6c3e0de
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

{"items":[{"id":"led_933c3980-f941-4067-8c25-3325bd4b7523","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-17T08:36:01.271188029Z"},{"id":"led_7fca54a2-db5f-428e-a81c-3e4b06ffdfc5","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_0a2a61a6-ca12-4cd6-b610-d3707eae1f84","createdAt":"2026-12-17T08:36:01.354671560Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f8dfe726-3522-41a4-a890-65ef2b024d13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8dfe726-3522-41a4-a890-65ef2b024d13
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f8dfe726-3522-41a4-a890-65ef2b024d13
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
correlation: qa-1d444bd5-c8e8-4e1c-b737-fdd2037ca1fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1d444bd5-c8e8-4e1c-b737-fdd2037ca1fc
Content-Type: application/json

--- request body ---
{"handle":"qa-65b18b4f6a0d","password":"****"}

--- response: 401 in 23 ms ---
Date: Thu, 17 Dec 2026 08:36:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1d444bd5-c8e8-4e1c-b737-fdd2037ca1fc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 277
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1d444bd5-c8e8-4e1c-b737-fdd2037ca1fc"}
```
