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
| 1 | `POST /v1/accounts` | 201 | 8 | `qa-2783ada9-0226-4019-9642-39b7f7b9a518` |
| 2 | `POST /v1/auth/token` | 200 | 8 | `qa-f81621ff-c162-4c46-bd4f-172a11cd1c80` |
| 3 | `POST /v1/credits/purchases` | 201 | 5 | `qa-58c8bb8d-6686-4c6c-83bc-41cd5b204dda` |
| 4 | `POST /v1/credits/purchases` | 409 | 5 | `qa-89a9b197-0fdb-4692-bdce-e7d09ea717de` |
| 5 | `GET /v1/credits/balance` | 200 | 5 | `qa-c09eaa5b-68d8-45ce-8483-b1174846bf2e` |
| 6 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-cef8486d-7ad3-4a54-a889-ed8559cadf38` |
| 7 | `POST /v1/auth/token` | 401 | 11 | `qa-b67671b4-115b-401a-85af-d77cc598ece5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2783ada9-0226-4019-9642-39b7f7b9a518

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2783ada9-0226-4019-9642-39b7f7b9a518
Content-Type: application/json

--- request body ---
{"handle":"qa-05c1fe389762","displayName":"QA 05c1fe389762","password":"****","region":"eu"}

--- response: 201 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-2783ada9-0226-4019-9642-39b7f7b9a518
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
Location: /v1/accounts/qa-05c1fe389762
X-Served-Region: eu
Content-Length: 181

{"id":"acc_adc51465-6642-4bac-a6cb-1325b7379cad","handle":"qa-05c1fe389762","displayName":"QA 05c1fe389762","region":"eu","role":"user","createdAt":"2026-12-25T09:11:13.859246350Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-f81621ff-c162-4c46-bd4f-172a11cd1c80

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f81621ff-c162-4c46-bd4f-172a11cd1c80
Content-Type: application/json

--- request body ---
{"handle":"qa-05c1fe389762","password":"****"}

--- response: 200 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-f81621ff-c162-4c46-bd4f-172a11cd1c80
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_adc51465-6642-4bac-a6cb-1325b7379cad"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-58c8bb8d-6686-4c6c-83bc-41cd5b204dda

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4bee099c28b94660886294fe727b90e3
X-Correlation-Id: qa-58c8bb8d-6686-4c6c-83bc-41cd5b204dda
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-58c8bb8d-6686-4c6c-83bc-41cd5b204dda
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
Location: /v1/credits/purchases/pur_98744fbf-6d81-4d94-b009-b93c41b4ad33
Content-Length: 144

{"id":"pur_98744fbf-6d81-4d94-b009-b93c41b4ad33","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-25T09:11:13.882466766Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-89a9b197-0fdb-4692-bdce-e7d09ea717de

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4bee099c28b94660886294fe727b90e3
X-Correlation-Id: qa-89a9b197-0fdb-4692-bdce-e7d09ea717de
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 409 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-89a9b197-0fdb-4692-bdce-e7d09ea717de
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

{"type":"https://reference-service.example/problems/idempotency-key-reused","title":"Idempotency-Key reused with a different request","status":409,"detail":"This key already completed a different purchase. Use a new key for a new purchase.","instance":"/v1/credits/purchases","correlationId":"qa-89a9b197-0fdb-4692-bdce-e7d09ea717de"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-c09eaa5b-68d8-45ce-8483-b1174846bf2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c09eaa5b-68d8-45ce-8483-b1174846bf2e
Content-Type: application/json

--- response: 200 in 5 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/json
X-Correlation-Id: qa-c09eaa5b-68d8-45ce-8483-b1174846bf2e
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

{"balance":15,"currency":"credits","accountId":"acc_adc51465-6642-4bac-a6cb-1325b7379cad"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cef8486d-7ad3-4a54-a889-ed8559cadf38

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cef8486d-7ad3-4a54-a889-ed8559cadf38
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cef8486d-7ad3-4a54-a889-ed8559cadf38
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
correlation: qa-b67671b4-115b-401a-85af-d77cc598ece5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b67671b4-115b-401a-85af-d77cc598ece5
Content-Type: application/json

--- request body ---
{"handle":"qa-05c1fe389762","password":"****"}

--- response: 401 in 11 ms ---
Date: Fri, 25 Dec 2026 09:11:14 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b67671b4-115b-401a-85af-d77cc598ece5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 579
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b67671b4-115b-401a-85af-d77cc598ece5"}
```
