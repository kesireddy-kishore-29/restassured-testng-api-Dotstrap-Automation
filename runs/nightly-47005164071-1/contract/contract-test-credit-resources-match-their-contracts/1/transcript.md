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
| 1 | `POST /v1/accounts` | 201 | 316 | `qa-b3de2aaf-2b91-4426-a3a4-1d97393c2118` |
| 2 | `POST /v1/auth/token` | 200 | 42 | `qa-b9b74489-e195-4352-934c-faf599e94fc1` |
| 3 | `GET /v1/credits/balance` | 200 | 38 | `qa-ebf34ce1-a1bd-4f6a-a80a-f8593a5a4a7d` |
| 4 | `POST /v1/credits/purchases` | 201 | 28 | `qa-a316d0b6-938f-4ac8-985f-73494c2b861b` |
| 5 | `GET /v1/credits/ledger` | 200 | 13 | `qa-f7c55479-b5b7-4e28-b3b6-d7f911f4ef88` |
| 6 | `DELETE /v1/accounts/me` | 204 | 33 | `qa-5568e232-b577-4169-b02c-b48eda8bc843` |
| 7 | `POST /v1/auth/token` | 401 | 29 | `qa-69147195-e553-4afa-a969-71f644b9b030` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b3de2aaf-2b91-4426-a3a4-1d97393c2118

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3de2aaf-2b91-4426-a3a4-1d97393c2118
Content-Type: application/json

--- request body ---
{"handle":"qa-368497fca8f9","displayName":"QA 368497fca8f9","password":"****","region":"in"}

--- response: 201 in 316 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-b3de2aaf-2b91-4426-a3a4-1d97393c2118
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
Location: /v1/accounts/qa-368497fca8f9
X-Served-Region: in
Content-Length: 181

{"id":"acc_d80f7daf-d55c-471d-a04d-feedd422984d","handle":"qa-368497fca8f9","displayName":"QA 368497fca8f9","region":"in","role":"user","createdAt":"2026-12-03T00:40:39.149241164Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-b9b74489-e195-4352-934c-faf599e94fc1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9b74489-e195-4352-934c-faf599e94fc1
Content-Type: application/json

--- request body ---
{"handle":"qa-368497fca8f9","password":"****"}

--- response: 200 in 42 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9b74489-e195-4352-934c-faf599e94fc1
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d80f7daf-d55c-471d-a04d-feedd422984d"}
```

## 3. GET /v1/credits/balance

```text
#3 GET http://localhost:7070/v1/credits/balance
correlation: qa-ebf34ce1-a1bd-4f6a-a80a-f8593a5a4a7d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ebf34ce1-a1bd-4f6a-a80a-f8593a5a4a7d
Content-Type: application/json

--- response: 200 in 38 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-ebf34ce1-a1bd-4f6a-a80a-f8593a5a4a7d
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

{"balance":5,"currency":"credits","accountId":"acc_d80f7daf-d55c-471d-a04d-feedd422984d"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-a316d0b6-938f-4ac8-985f-73494c2b861b

--- request headers ---
Accept: application/json
Idempotency-Key: qa-94b31d8f2cbc47c3a34be8e00c27bdaf
X-Correlation-Id: qa-a316d0b6-938f-4ac8-985f-73494c2b861b
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 28 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-a316d0b6-938f-4ac8-985f-73494c2b861b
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
Location: /v1/credits/purchases/pur_e0037d4d-61ff-4f2a-91f3-207b2c748fc1
Content-Length: 144

{"id":"pur_e0037d4d-61ff-4f2a-91f3-207b2c748fc1","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-03T00:40:39.569665045Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-f7c55479-b5b7-4e28-b3b6-d7f911f4ef88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7c55479-b5b7-4e28-b3b6-d7f911f4ef88
Content-Type: application/json

--- response: 200 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-f7c55479-b5b7-4e28-b3b6-d7f911f4ef88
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

{"items":[{"id":"led_8f3a4f16-976c-447a-b25c-fe00cc9f7f08","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-03T00:40:39.149254784Z"},{"id":"led_53fe5444-7a65-44c1-b9ee-8fbfada73fcd","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_e0037d4d-61ff-4f2a-91f3-207b2c748fc1","createdAt":"2026-12-03T00:40:39.569665045Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5568e232-b577-4169-b02c-b48eda8bc843

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5568e232-b577-4169-b02c-b48eda8bc843
Content-Type: application/json

--- response: 204 in 33 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5568e232-b577-4169-b02c-b48eda8bc843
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
correlation: qa-69147195-e553-4afa-a969-71f644b9b030

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69147195-e553-4afa-a969-71f644b9b030
Content-Type: application/json

--- request body ---
{"handle":"qa-368497fca8f9","password":"****"}

--- response: 401 in 29 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-69147195-e553-4afa-a969-71f644b9b030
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-69147195-e553-4afa-a969-71f644b9b030"}
```
