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
| 1 | `POST /v1/accounts` | 201 | 269 | `qa-a2134d44-5a31-402b-9685-1df79b5bfb74` |
| 2 | `POST /v1/auth/token` | 200 | 39 | `qa-3c2ffdbe-b575-4442-8b70-8e0de20a87cc` |
| 3 | `GET /v1/credits/balance` | 200 | 27 | `qa-b09e61d3-b3e7-4bb6-99e0-e358a6fafdd6` |
| 4 | `POST /v1/credits/purchases` | 201 | 31 | `qa-b9d4fa3b-2ac1-447b-8bc2-bd6889f82daf` |
| 5 | `GET /v1/credits/ledger` | 200 | 19 | `qa-3dcf4f70-7560-4713-80cf-bf819323fcfd` |
| 6 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-26d1c095-210f-40f4-ae09-cf3142494914` |
| 7 | `POST /v1/auth/token` | 401 | 24 | `qa-8376d30b-d167-46c8-ad1a-3beaf970a6d5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a2134d44-5a31-402b-9685-1df79b5bfb74

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a2134d44-5a31-402b-9685-1df79b5bfb74
Content-Type: application/json

--- request body ---
{"handle":"qa-75db0bdaefd5","displayName":"QA 75db0bdaefd5","password":"****","region":"in"}

--- response: 201 in 269 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-a2134d44-5a31-402b-9685-1df79b5bfb74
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
Location: /v1/accounts/qa-75db0bdaefd5
X-Served-Region: in
Content-Length: 181

{"id":"acc_5f2ad173-d904-4580-acce-c4ccf3633215","handle":"qa-75db0bdaefd5","displayName":"QA 75db0bdaefd5","region":"in","role":"user","createdAt":"2026-12-14T17:40:22.196184670Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-3c2ffdbe-b575-4442-8b70-8e0de20a87cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c2ffdbe-b575-4442-8b70-8e0de20a87cc
Content-Type: application/json

--- request body ---
{"handle":"qa-75db0bdaefd5","password":"****"}

--- response: 200 in 39 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c2ffdbe-b575-4442-8b70-8e0de20a87cc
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5f2ad173-d904-4580-acce-c4ccf3633215"}
```

## 3. GET /v1/credits/balance

```text
#3 GET http://localhost:7070/v1/credits/balance
correlation: qa-b09e61d3-b3e7-4bb6-99e0-e358a6fafdd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b09e61d3-b3e7-4bb6-99e0-e358a6fafdd6
Content-Type: application/json

--- response: 200 in 27 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-b09e61d3-b3e7-4bb6-99e0-e358a6fafdd6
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

{"balance":5,"currency":"credits","accountId":"acc_5f2ad173-d904-4580-acce-c4ccf3633215"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-b9d4fa3b-2ac1-447b-8bc2-bd6889f82daf

--- request headers ---
Accept: application/json
Idempotency-Key: qa-200f64acc5294187871fe4a9c6d2f91d
X-Correlation-Id: qa-b9d4fa3b-2ac1-447b-8bc2-bd6889f82daf
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 31 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9d4fa3b-2ac1-447b-8bc2-bd6889f82daf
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
Location: /v1/credits/purchases/pur_37db0dc0-e8f0-433b-99ad-cdd0eb9a1ef7
Content-Length: 144

{"id":"pur_37db0dc0-e8f0-433b-99ad-cdd0eb9a1ef7","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-14T17:40:22.630712179Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-3dcf4f70-7560-4713-80cf-bf819323fcfd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3dcf4f70-7560-4713-80cf-bf819323fcfd
Content-Type: application/json

--- response: 200 in 19 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-3dcf4f70-7560-4713-80cf-bf819323fcfd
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

{"items":[{"id":"led_142dacb8-3dd4-4bdb-bf84-5c793d3b4541","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-14T17:40:22.196483704Z"},{"id":"led_074a863f-56c0-4c29-a879-d177a456145b","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_37db0dc0-e8f0-433b-99ad-cdd0eb9a1ef7","createdAt":"2026-12-14T17:40:22.630712179Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-26d1c095-210f-40f4-ae09-cf3142494914

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26d1c095-210f-40f4-ae09-cf3142494914
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-26d1c095-210f-40f4-ae09-cf3142494914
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
correlation: qa-8376d30b-d167-46c8-ad1a-3beaf970a6d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8376d30b-d167-46c8-ad1a-3beaf970a6d5
Content-Type: application/json

--- request body ---
{"handle":"qa-75db0bdaefd5","password":"****"}

--- response: 401 in 24 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8376d30b-d167-46c8-ad1a-3beaf970a6d5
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8376d30b-d167-46c8-ad1a-3beaf970a6d5"}
```
