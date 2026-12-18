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
| 1 | `POST /v1/accounts` | 201 | 462 | `qa-4214d162-9a72-46f5-b956-409441bbeaaf` |
| 2 | `POST /v1/auth/token` | 200 | 64 | `qa-a390b741-6e20-41e7-81cb-8870b8dfe3b9` |
| 3 | `GET /v1/credits/balance` | 200 | 28 | `qa-7b760cef-9c50-407b-b2df-9417b1f2bc3e` |
| 4 | `POST /v1/credits/purchases` | 201 | 39 | `qa-cfc16df2-0038-400c-b99d-626cb370cce5` |
| 5 | `GET /v1/credits/ledger` | 200 | 46 | `qa-fae75349-b7f5-4f4f-af51-894d18aac84b` |
| 6 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-795b5293-bb69-4f94-91ae-49befe6d4ad5` |
| 7 | `POST /v1/auth/token` | 401 | 10 | `qa-ae505277-f6cc-4d53-9194-687e99ef04e3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-4214d162-9a72-46f5-b956-409441bbeaaf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4214d162-9a72-46f5-b956-409441bbeaaf
Content-Type: application/json

--- request body ---
{"handle":"qa-91ad32c56e75","displayName":"QA 91ad32c56e75","password":"****","region":"in"}

--- response: 201 in 462 ms ---
Date: Tue, 15 Dec 2026 21:50:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-4214d162-9a72-46f5-b956-409441bbeaaf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 11
Location: /v1/accounts/qa-91ad32c56e75
X-Served-Region: in
Content-Length: 181

{"id":"acc_d29fac37-479b-40ef-be13-a2afe4bed635","handle":"qa-91ad32c56e75","displayName":"QA 91ad32c56e75","region":"in","role":"user","createdAt":"2026-12-15T21:50:28.684860246Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-a390b741-6e20-41e7-81cb-8870b8dfe3b9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a390b741-6e20-41e7-81cb-8870b8dfe3b9
Content-Type: application/json

--- request body ---
{"handle":"qa-91ad32c56e75","password":"****"}

--- response: 200 in 64 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-a390b741-6e20-41e7-81cb-8870b8dfe3b9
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d29fac37-479b-40ef-be13-a2afe4bed635"}
```

## 3. GET /v1/credits/balance

```text
#3 GET http://localhost:7070/v1/credits/balance
correlation: qa-7b760cef-9c50-407b-b2df-9417b1f2bc3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7b760cef-9c50-407b-b2df-9417b1f2bc3e
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-7b760cef-9c50-407b-b2df-9417b1f2bc3e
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

{"balance":5,"currency":"credits","accountId":"acc_d29fac37-479b-40ef-be13-a2afe4bed635"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-cfc16df2-0038-400c-b99d-626cb370cce5

--- request headers ---
Accept: application/json
Idempotency-Key: qa-6b378f9054e64e94bb0d812d7fd6ff59
X-Correlation-Id: qa-cfc16df2-0038-400c-b99d-626cb370cce5
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 39 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-cfc16df2-0038-400c-b99d-626cb370cce5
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
Location: /v1/credits/purchases/pur_2c4ab43e-834e-4c98-9a31-9a94755ffa3f
Content-Length: 144

{"id":"pur_2c4ab43e-834e-4c98-9a31-9a94755ffa3f","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-15T21:50:29.362444439Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-fae75349-b7f5-4f4f-af51-894d18aac84b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fae75349-b7f5-4f4f-af51-894d18aac84b
Content-Type: application/json

--- response: 200 in 46 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/json
X-Correlation-Id: qa-fae75349-b7f5-4f4f-af51-894d18aac84b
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

{"items":[{"id":"led_07d1a654-23e8-4d72-8f1d-55e2ea48fd48","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-15T21:50:28.685224187Z"},{"id":"led_cdf2ad0c-19a6-4cc3-9c06-504f063adf3a","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_2c4ab43e-834e-4c98-9a31-9a94755ffa3f","createdAt":"2026-12-15T21:50:29.362444439Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-795b5293-bb69-4f94-91ae-49befe6d4ad5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-795b5293-bb69-4f94-91ae-49befe6d4ad5
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: text/plain
X-Correlation-Id: qa-795b5293-bb69-4f94-91ae-49befe6d4ad5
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
correlation: qa-ae505277-f6cc-4d53-9194-687e99ef04e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae505277-f6cc-4d53-9194-687e99ef04e3
Content-Type: application/json

--- request body ---
{"handle":"qa-91ad32c56e75","password":"****"}

--- response: 401 in 10 ms ---
Date: Tue, 15 Dec 2026 21:50:29 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ae505277-f6cc-4d53-9194-687e99ef04e3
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ae505277-f6cc-4d53-9194-687e99ef04e3"}
```
