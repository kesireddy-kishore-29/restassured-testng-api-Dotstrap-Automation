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
| 1 | `POST /v1/accounts` | 201 | 359 | `qa-5f959425-9f58-4402-bf2a-9c52189aef9d` |
| 2 | `POST /v1/auth/token` | 200 | 51 | `qa-16d93d0d-b0df-474e-a727-25b85fd0c791` |
| 3 | `GET /v1/credits/balance` | 200 | 34 | `qa-1da58453-83ce-435d-a59c-96df7b5cb611` |
| 4 | `POST /v1/credits/purchases` | 201 | 36 | `qa-11e9c482-8e6a-4d21-9bf3-194a3a24a2e4` |
| 5 | `GET /v1/credits/ledger` | 200 | 28 | `qa-3fb9e28d-8269-4640-b6d0-d5f0b0d901e0` |
| 6 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-6424925b-5c6a-44f2-96f1-ad70f2e1a2ec` |
| 7 | `POST /v1/auth/token` | 401 | 7 | `qa-83ab359e-2ecf-4bac-b0fb-5265d0651321` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5f959425-9f58-4402-bf2a-9c52189aef9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f959425-9f58-4402-bf2a-9c52189aef9d
Content-Type: application/json

--- request body ---
{"handle":"qa-be313c6c5351","displayName":"QA be313c6c5351","password":"****","region":"in"}

--- response: 201 in 359 ms ---
Date: Sat, 12 Dec 2026 17:00:07 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f959425-9f58-4402-bf2a-9c52189aef9d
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
Location: /v1/accounts/qa-be313c6c5351
X-Served-Region: in
Content-Length: 181

{"id":"acc_cfdbb6e6-0414-4ffc-b998-51aceda4ef65","handle":"qa-be313c6c5351","displayName":"QA be313c6c5351","region":"in","role":"user","createdAt":"2026-12-12T17:00:07.752447296Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-16d93d0d-b0df-474e-a727-25b85fd0c791

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16d93d0d-b0df-474e-a727-25b85fd0c791
Content-Type: application/json

--- request body ---
{"handle":"qa-be313c6c5351","password":"****"}

--- response: 200 in 51 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-16d93d0d-b0df-474e-a727-25b85fd0c791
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cfdbb6e6-0414-4ffc-b998-51aceda4ef65"}
```

## 3. GET /v1/credits/balance

```text
#3 GET http://localhost:7070/v1/credits/balance
correlation: qa-1da58453-83ce-435d-a59c-96df7b5cb611

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1da58453-83ce-435d-a59c-96df7b5cb611
Content-Type: application/json

--- response: 200 in 34 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-1da58453-83ce-435d-a59c-96df7b5cb611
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

{"balance":5,"currency":"credits","accountId":"acc_cfdbb6e6-0414-4ffc-b998-51aceda4ef65"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-11e9c482-8e6a-4d21-9bf3-194a3a24a2e4

--- request headers ---
Accept: application/json
Idempotency-Key: qa-0e31e3da1278424ba24bc1b9c7d0d5fe
X-Correlation-Id: qa-11e9c482-8e6a-4d21-9bf3-194a3a24a2e4
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 36 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-11e9c482-8e6a-4d21-9bf3-194a3a24a2e4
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
Location: /v1/credits/purchases/pur_96a689fe-9149-4c3b-b155-f342e64f83b6
Content-Length: 144

{"id":"pur_96a689fe-9149-4c3b-b155-f342e64f83b6","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-12T17:00:08.237568449Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-3fb9e28d-8269-4640-b6d0-d5f0b0d901e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3fb9e28d-8269-4640-b6d0-d5f0b0d901e0
Content-Type: application/json

--- response: 200 in 28 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/json
X-Correlation-Id: qa-3fb9e28d-8269-4640-b6d0-d5f0b0d901e0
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

{"items":[{"id":"led_59608e21-0a90-4e14-b227-739c879b96e1","type":"grant","amount":5,"balanceAfter":5,"reference":"welcome-grant","createdAt":"2026-12-12T17:00:07.752465364Z"},{"id":"led_e1f48cda-70ba-41c0-8234-87e3caaa721c","type":"purchase","amount":10,"balanceAfter":15,"reference":"pur_96a689fe-9149-4c3b-b155-f342e64f83b6","createdAt":"2026-12-12T17:00:08.237568449Z"}],"total":2,"balance":15}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6424925b-5c6a-44f2-96f1-ad70f2e1a2ec

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6424925b-5c6a-44f2-96f1-ad70f2e1a2ec
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6424925b-5c6a-44f2-96f1-ad70f2e1a2ec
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
correlation: qa-83ab359e-2ecf-4bac-b0fb-5265d0651321

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83ab359e-2ecf-4bac-b0fb-5265d0651321
Content-Type: application/json

--- request body ---
{"handle":"qa-be313c6c5351","password":"****"}

--- response: 401 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:08 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-83ab359e-2ecf-4bac-b0fb-5265d0651321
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-83ab359e-2ecf-4bac-b0fb-5265d0651321"}
```
