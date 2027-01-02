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
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-360fea05-401e-4965-bdbf-d1ff8efc6158` |
| 2 | `POST /v1/auth/token` | 200 | 19 | `qa-1986a0d1-597e-4d31-9229-869dba3cb618` |
| 3 | `GET /v1/credits/balance` | 200 | 10 | `qa-c4e51d69-f261-4da9-980c-dd6bdd28ec2d` |
| 4 | `POST /v1/credits/purchases` | 201 | 25 | `qa-6249ad0f-0bc2-4606-82b0-c0d3a9a951f4` |
| 5 | `GET /v1/credits/ledger` | 200 | 8 | `qa-73feda51-f6ef-45b8-a32a-16f926b88d27` |
| 6 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-0e1f4a4c-7347-4f1c-83e0-6860377cbae7` |
| 7 | `POST /v1/auth/token` | 401 | 12 | `qa-77212169-1557-48a8-8054-7d95d3c7d031` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-360fea05-401e-4965-bdbf-d1ff8efc6158

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-360fea05-401e-4965-bdbf-d1ff8efc6158
Content-Type: application/json

--- request body ---
{"handle":"qa-cc3bf58bac17","displayName":"QA cc3bf58bac17","password":"****","region":"in"}

--- response: 201 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-360fea05-401e-4965-bdbf-d1ff8efc6158
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 284
RateLimit-Reset: 5
Location: /v1/accounts/qa-cc3bf58bac17
X-Served-Region: in
Content-Length: 181

{"id":"acc_4199b493-7e71-444f-ac89-1b4e4d8e64ab","handle":"qa-cc3bf58bac17","displayName":"QA cc3bf58bac17","region":"in","role":"user","createdAt":"2026-12-31T09:35:28.612887949Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-1986a0d1-597e-4d31-9229-869dba3cb618

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1986a0d1-597e-4d31-9229-869dba3cb618
Content-Type: application/json

--- request body ---
{"handle":"qa-cc3bf58bac17","password":"****"}

--- response: 200 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-1986a0d1-597e-4d31-9229-869dba3cb618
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4199b493-7e71-444f-ac89-1b4e4d8e64ab"}
```

## 3. GET /v1/credits/balance

```text
#3 GET http://localhost:7070/v1/credits/balance
correlation: qa-c4e51d69-f261-4da9-980c-dd6bdd28ec2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4e51d69-f261-4da9-980c-dd6bdd28ec2d
Content-Type: application/json

--- response: 200 in 10 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-c4e51d69-f261-4da9-980c-dd6bdd28ec2d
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

{"balance":5,"currency":"credits","accountId":"acc_4199b493-7e71-444f-ac89-1b4e4d8e64ab"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-6249ad0f-0bc2-4606-82b0-c0d3a9a951f4

--- request headers ---
Accept: application/json
Idempotency-Key: qa-9b7ff47878b34c009b3fb98bfe19a802
X-Correlation-Id: qa-6249ad0f-0bc2-4606-82b0-c0d3a9a951f4
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 25 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-6249ad0f-0bc2-4606-82b0-c0d3a9a951f4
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
Location: /v1/credits/purchases/pur_ffff8485-18a5-48ea-aad7-05e9a8015745
Content-Length: 144

{"id":"pur_ffff8485-18a5-48ea-aad7-05e9a8015745","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-31T09:35:28.688748611Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-73feda51-f6ef-45b8-a32a-16f926b88d27

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73feda51-f6ef-45b8-a32a-16f926b88d27
Content-Type: application/json

--- response: 200 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/json
X-Correlation-Id: qa-73feda51-f6ef-45b8-a32a-16f926b88d27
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

{"items":[{"id":"led_8edc33d4-2899-4f62-a41d-77956052a0f1","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-31T09:35:28.612896696Z"},{"id":"led_b15bc22e-76f8-47ae-a32a-ac1b7ff51760","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_ffff8485-18a5-48ea-aad7-05e9a8015745","createdAt":"2026-12-31T09:35:28.688748611Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0e1f4a4c-7347-4f1c-83e0-6860377cbae7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e1f4a4c-7347-4f1c-83e0-6860377cbae7
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0e1f4a4c-7347-4f1c-83e0-6860377cbae7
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
correlation: qa-77212169-1557-48a8-8054-7d95d3c7d031

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77212169-1557-48a8-8054-7d95d3c7d031
Content-Type: application/json

--- request body ---
{"handle":"qa-cc3bf58bac17","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 31 Dec 2026 09:35:28 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-77212169-1557-48a8-8054-7d95d3c7d031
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-77212169-1557-48a8-8054-7d95d3c7d031"}
```
