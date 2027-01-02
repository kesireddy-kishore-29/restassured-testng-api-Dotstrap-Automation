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
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-f9763dc7-cd49-494b-8e68-578533d3d1d8` |
| 2 | `POST /v1/auth/token` | 200 | 22 | `qa-4702ea60-c5ab-4dd7-b574-10847868c0e2` |
| 3 | `GET /v1/credits/balance` | 200 | 6 | `qa-ae042d3c-fb82-4aae-9f6a-47adfb2fd747` |
| 4 | `POST /v1/credits/purchases` | 201 | 25 | `qa-14bbce9a-a31c-498c-a5ab-a2217f7eebcc` |
| 5 | `GET /v1/credits/ledger` | 200 | 3 | `qa-e7e8cf36-7060-4f02-b35a-100667ac71e5` |
| 6 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-515b1571-38c6-4c2f-9869-b381da2249f1` |
| 7 | `POST /v1/auth/token` | 401 | 8 | `qa-6b75c21f-3a5b-4aef-a4c7-b710a5c48509` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f9763dc7-cd49-494b-8e68-578533d3d1d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9763dc7-cd49-494b-8e68-578533d3d1d8
Content-Type: application/json

--- request body ---
{"handle":"qa-8a1bac7f61b8","displayName":"QA 8a1bac7f61b8","password":"****","region":"in"}

--- response: 201 in 23 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9763dc7-cd49-494b-8e68-578533d3d1d8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 282
RateLimit-Reset: 6
Location: /v1/accounts/qa-8a1bac7f61b8
X-Served-Region: in
Content-Length: 181

{"id":"acc_76047048-18fc-4047-9a91-9584dcf666cd","handle":"qa-8a1bac7f61b8","displayName":"QA 8a1bac7f61b8","region":"in","role":"user","createdAt":"2026-12-24T08:59:21.926027014Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-4702ea60-c5ab-4dd7-b574-10847868c0e2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4702ea60-c5ab-4dd7-b574-10847868c0e2
Content-Type: application/json

--- request body ---
{"handle":"qa-8a1bac7f61b8","password":"****"}

--- response: 200 in 22 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-4702ea60-c5ab-4dd7-b574-10847868c0e2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 280
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_76047048-18fc-4047-9a91-9584dcf666cd"}
```

## 3. GET /v1/credits/balance

```text
#3 GET http://localhost:7070/v1/credits/balance
correlation: qa-ae042d3c-fb82-4aae-9f6a-47adfb2fd747

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae042d3c-fb82-4aae-9f6a-47adfb2fd747
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae042d3c-fb82-4aae-9f6a-47adfb2fd747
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

{"balance":5,"currency":"credits","accountId":"acc_76047048-18fc-4047-9a91-9584dcf666cd"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-14bbce9a-a31c-498c-a5ab-a2217f7eebcc

--- request headers ---
Accept: application/json
Idempotency-Key: qa-f91b0de05e1f47eeb3c4c021b9af3d09
X-Correlation-Id: qa-14bbce9a-a31c-498c-a5ab-a2217f7eebcc
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 25 ms ---
Date: Thu, 24 Dec 2026 08:59:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-14bbce9a-a31c-498c-a5ab-a2217f7eebcc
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
Location: /v1/credits/purchases/pur_84a2cb72-bbbc-438d-a71b-a17c83a653f0
Content-Length: 144

{"id":"pur_84a2cb72-bbbc-438d-a71b-a17c83a653f0","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-24T08:59:21.992481331Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-e7e8cf36-7060-4f02-b35a-100667ac71e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e7e8cf36-7060-4f02-b35a-100667ac71e5
Content-Type: application/json

--- response: 200 in 3 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-e7e8cf36-7060-4f02-b35a-100667ac71e5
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

{"items":[{"id":"led_f65bee0d-5c0f-4164-bb6b-14f7f9081aab","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-24T08:59:21.926039062Z"},{"id":"led_378e01ac-f6f9-40b4-8fd9-d49d6609ea59","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_84a2cb72-bbbc-438d-a71b-a17c83a653f0","createdAt":"2026-12-24T08:59:21.992481331Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-515b1571-38c6-4c2f-9869-b381da2249f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-515b1571-38c6-4c2f-9869-b381da2249f1
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-515b1571-38c6-4c2f-9869-b381da2249f1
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
correlation: qa-6b75c21f-3a5b-4aef-a4c7-b710a5c48509

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b75c21f-3a5b-4aef-a4c7-b710a5c48509
Content-Type: application/json

--- request body ---
{"handle":"qa-8a1bac7f61b8","password":"****"}

--- response: 401 in 8 ms ---
Date: Thu, 24 Dec 2026 08:59:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6b75c21f-3a5b-4aef-a4c7-b710a5c48509
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 276
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6b75c21f-3a5b-4aef-a4c7-b710a5c48509"}
```
