# Transcript: Same key + different body is a 409 and charges nothing

| | |
|---|---|
| Test | `com.qaautomation.tests.resilience.IdempotencyTest#reusingAKeyForADifferentPurchaseIsRefused` |
| Features | FEAT-IDEMP-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 7 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 12 | `qa-874ea34a-6973-47d9-8310-dfe015628a29` |
| 2 | `POST /v1/auth/token` | 200 | 11 | `qa-d1ec8167-65dc-49c3-9443-379986a95705` |
| 3 | `POST /v1/credits/purchases` | 201 | 8 | `qa-2d7c2a20-c99d-42b8-abd8-ca1ea070ae0f` |
| 4 | `POST /v1/credits/purchases` | 409 | 10 | `qa-e752a784-1b89-49ce-b015-984a4e6b3132` |
| 5 | `GET /v1/credits/balance` | 200 | 7 | `qa-755acade-16eb-426a-9cce-352835da529b` |
| 6 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-71c5a75e-27ee-4e42-b7f0-d880d1b77f1d` |
| 7 | `POST /v1/auth/token` | 401 | 7 | `qa-719b2e20-93a4-4663-bd70-99655899d4d4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-874ea34a-6973-47d9-8310-dfe015628a29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-874ea34a-6973-47d9-8310-dfe015628a29
Content-Type: application/json

--- request body ---
{"handle":"qa-40703a11b2c1","displayName":"QA 40703a11b2c1","password":"****","region":"eu"}

--- response: 201 in 12 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-874ea34a-6973-47d9-8310-dfe015628a29
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 9
Location: /v1/accounts/qa-40703a11b2c1
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5fbce055-b24c-4255-ae45-4331a5f82e72","handle":"qa-40703a11b2c1","displayName":"QA 40703a11b2c1","region":"eu","role":"user","createdAt":"2026-12-27T08:59:11.928751873Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-d1ec8167-65dc-49c3-9443-379986a95705

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1ec8167-65dc-49c3-9443-379986a95705
Content-Type: application/json

--- request body ---
{"handle":"qa-40703a11b2c1","password":"****"}

--- response: 200 in 11 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-d1ec8167-65dc-49c3-9443-379986a95705
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5fbce055-b24c-4255-ae45-4331a5f82e72"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-2d7c2a20-c99d-42b8-abd8-ca1ea070ae0f

--- request headers ---
Accept: application/json
Idempotency-Key: qa-bec7980a86f349219c4ef7f89da7f47c
X-Correlation-Id: qa-2d7c2a20-c99d-42b8-abd8-ca1ea070ae0f
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 8 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d7c2a20-c99d-42b8-abd8-ca1ea070ae0f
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
Location: /v1/credits/purchases/pur_dcbd72e0-3680-45ba-b401-4b845d64ee3e
Content-Length: 144

{"id":"pur_dcbd72e0-3680-45ba-b401-4b845d64ee3e","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-27T08:59:11.963347029Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-e752a784-1b89-49ce-b015-984a4e6b3132

--- request headers ---
Accept: application/json
Idempotency-Key: qa-bec7980a86f349219c4ef7f89da7f47c
X-Correlation-Id: qa-e752a784-1b89-49ce-b015-984a4e6b3132
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 409 in 10 ms ---
Date: Sun, 27 Dec 2026 08:59:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e752a784-1b89-49ce-b015-984a4e6b3132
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
Content-Length: 334

{"type":"https://reference-service.example/problems/idempotency-key-reused","title":"Idempotency-Key reused with a different request","status":409,"detail":"This key already completed a different purchase. Use a new key for a new purchase.","instance":"/v1/credits/purchases","correlationId":"qa-e752a784-1b89-49ce-b015-984a4e6b3132"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-755acade-16eb-426a-9cce-352835da529b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-755acade-16eb-426a-9cce-352835da529b
Content-Type: application/json

--- response: 200 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-755acade-16eb-426a-9cce-352835da529b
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
X-Served-Region: eu
Content-Length: 90

{"balance":15,"currency":"credits","accountId":"acc_5fbce055-b24c-4255-ae45-4331a5f82e72"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-71c5a75e-27ee-4e42-b7f0-d880d1b77f1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-71c5a75e-27ee-4e42-b7f0-d880d1b77f1d
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Sun, 27 Dec 2026 08:59:12 GMT
Content-Type: text/plain
X-Correlation-Id: qa-71c5a75e-27ee-4e42-b7f0-d880d1b77f1d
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
X-Served-Region: eu
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-719b2e20-93a4-4663-bd70-99655899d4d4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-719b2e20-93a4-4663-bd70-99655899d4d4
Content-Type: application/json

--- request body ---
{"handle":"qa-40703a11b2c1","password":"****"}

--- response: 401 in 7 ms ---
Date: Sun, 27 Dec 2026 08:59:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-719b2e20-93a4-4663-bd70-99655899d4d4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 571
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-719b2e20-93a4-4663-bd70-99655899d4d4"}
```
