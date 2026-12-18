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
| 1 | `POST /v1/accounts` | 201 | 323 | `qa-10561226-0ea1-48ef-a94d-288a5a53721d` |
| 2 | `POST /v1/auth/token` | 200 | 55 | `qa-735efe7a-a104-4f5c-8b79-bbd90a90a883` |
| 3 | `POST /v1/credits/purchases` | 201 | 54 | `qa-d37cbb2a-8d1a-4518-8203-767ff41e5294` |
| 4 | `POST /v1/credits/purchases` | 409 | 43 | `qa-7c0b48ac-1cee-4d83-9062-8697a56a2cf0` |
| 5 | `GET /v1/credits/balance` | 200 | 6 | `qa-f99e135a-ae78-4027-a467-a920174b58d7` |
| 6 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-33df3db9-a18e-480b-b42e-ee0cecec8f24` |
| 7 | `POST /v1/auth/token` | 401 | 5 | `qa-18647a9f-e942-422a-b8a3-6f2302d21c90` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-10561226-0ea1-48ef-a94d-288a5a53721d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10561226-0ea1-48ef-a94d-288a5a53721d
Content-Type: application/json

--- request body ---
{"handle":"qa-928bd7ac3cf3","displayName":"QA 928bd7ac3cf3","password":"****","region":"eu"}

--- response: 201 in 323 ms ---
Date: Sat, 12 Dec 2026 16:59:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-10561226-0ea1-48ef-a94d-288a5a53721d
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
Location: /v1/accounts/qa-928bd7ac3cf3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b24fd07b-cc11-4cbc-8640-2cc39444675d","handle":"qa-928bd7ac3cf3","displayName":"QA 928bd7ac3cf3","region":"eu","role":"user","createdAt":"2026-12-12T16:59:59.792716027Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-735efe7a-a104-4f5c-8b79-bbd90a90a883

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-735efe7a-a104-4f5c-8b79-bbd90a90a883
Content-Type: application/json

--- request body ---
{"handle":"qa-928bd7ac3cf3","password":"****"}

--- response: 200 in 55 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-735efe7a-a104-4f5c-8b79-bbd90a90a883
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b24fd07b-cc11-4cbc-8640-2cc39444675d"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-d37cbb2a-8d1a-4518-8203-767ff41e5294

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4957708955eb442f9e51218cd54bb6e8
X-Correlation-Id: qa-d37cbb2a-8d1a-4518-8203-767ff41e5294
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 54 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-d37cbb2a-8d1a-4518-8203-767ff41e5294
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
Location: /v1/credits/purchases/pur_058c41f5-077e-4eae-b607-0400836a63ed
Content-Length: 144

{"id":"pur_058c41f5-077e-4eae-b607-0400836a63ed","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-12T17:00:00.199689152Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-7c0b48ac-1cee-4d83-9062-8697a56a2cf0

--- request headers ---
Accept: application/json
Idempotency-Key: qa-4957708955eb442f9e51218cd54bb6e8
X-Correlation-Id: qa-7c0b48ac-1cee-4d83-9062-8697a56a2cf0
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 409 in 43 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7c0b48ac-1cee-4d83-9062-8697a56a2cf0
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

{"type":"https://reference-service.example/problems/idempotency-key-reused","title":"Idempotency-Key reused with a different request","status":409,"detail":"This key already completed a different purchase. Use a new key for a new purchase.","instance":"/v1/credits/purchases","correlationId":"qa-7c0b48ac-1cee-4d83-9062-8697a56a2cf0"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-f99e135a-ae78-4027-a467-a920174b58d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f99e135a-ae78-4027-a467-a920174b58d7
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-f99e135a-ae78-4027-a467-a920174b58d7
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

{"balance":15,"currency":"credits","accountId":"acc_b24fd07b-cc11-4cbc-8640-2cc39444675d"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-33df3db9-a18e-480b-b42e-ee0cecec8f24

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-33df3db9-a18e-480b-b42e-ee0cecec8f24
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-33df3db9-a18e-480b-b42e-ee0cecec8f24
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
correlation: qa-18647a9f-e942-422a-b8a3-6f2302d21c90

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18647a9f-e942-422a-b8a3-6f2302d21c90
Content-Type: application/json

--- request body ---
{"handle":"qa-928bd7ac3cf3","password":"****"}

--- response: 401 in 5 ms ---
Date: Sat, 12 Dec 2026 17:00:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-18647a9f-e942-422a-b8a3-6f2302d21c90
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-18647a9f-e942-422a-b8a3-6f2302d21c90"}
```
