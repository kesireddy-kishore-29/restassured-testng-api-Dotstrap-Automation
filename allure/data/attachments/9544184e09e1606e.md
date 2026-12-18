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
| 1 | `POST /v1/accounts` | 201 | 8 | `qa-407125da-b3d2-4960-ab5d-c2eabbec5c60` |
| 2 | `POST /v1/auth/token` | 200 | 7 | `qa-f3066d18-d8f7-4049-af3a-19ceaa52c605` |
| 3 | `POST /v1/credits/purchases` | 201 | 3 | `qa-4e7f6e11-0707-4381-ba65-f1c6770b58ed` |
| 4 | `POST /v1/credits/purchases` | 409 | 4 | `qa-96668263-879d-4763-882b-cef4fcd15119` |
| 5 | `GET /v1/credits/balance` | 200 | 6 | `qa-bd8dd258-8f9b-40da-963e-d5bdfd51d9e6` |
| 6 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-65bb3f63-309b-42f5-818d-94c58d5640b5` |
| 7 | `POST /v1/auth/token` | 401 | 6 | `qa-51115d02-fb6d-4f84-ae4f-f60047dd38da` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-407125da-b3d2-4960-ab5d-c2eabbec5c60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-407125da-b3d2-4960-ab5d-c2eabbec5c60
Content-Type: application/json

--- request body ---
{"handle":"qa-2419269a1ae7","displayName":"QA 2419269a1ae7","password":"****","region":"eu"}

--- response: 201 in 8 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-407125da-b3d2-4960-ab5d-c2eabbec5c60
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Location: /v1/accounts/qa-2419269a1ae7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_66b0dce4-224d-4c42-9eeb-adf64f0b3cf6","handle":"qa-2419269a1ae7","displayName":"QA 2419269a1ae7","region":"eu","role":"user","createdAt":"2026-12-18T08:28:00.968428007Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-f3066d18-d8f7-4049-af3a-19ceaa52c605

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f3066d18-d8f7-4049-af3a-19ceaa52c605
Content-Type: application/json

--- request body ---
{"handle":"qa-2419269a1ae7","password":"****"}

--- response: 200 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-f3066d18-d8f7-4049-af3a-19ceaa52c605
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_66b0dce4-224d-4c42-9eeb-adf64f0b3cf6"}
```

## 3. POST /v1/credits/purchases

```text
#3 POST http://localhost:7070/v1/credits/purchases
correlation: qa-4e7f6e11-0707-4381-ba65-f1c6770b58ed

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a75bfbcf92f94a059f47246797e43b53
X-Correlation-Id: qa-4e7f6e11-0707-4381-ba65-f1c6770b58ed
Content-Type: application/json

--- request body ---
{"packId":"pack-10"}

--- response: 201 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e7f6e11-0707-4381-ba65-f1c6770b58ed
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
Location: /v1/credits/purchases/pur_7938d0ba-bb8a-46aa-bb09-3b17428f68f7
Content-Length: 144

{"id":"pur_7938d0ba-bb8a-46aa-bb09-3b17428f68f7","packId":"pack-10","credits":10,"balanceAfter":15,"createdAt":"2026-12-18T08:28:00.989442268Z"}
```

## 4. POST /v1/credits/purchases

```text
#4 POST http://localhost:7070/v1/credits/purchases
correlation: qa-96668263-879d-4763-882b-cef4fcd15119

--- request headers ---
Accept: application/json
Idempotency-Key: qa-a75bfbcf92f94a059f47246797e43b53
X-Correlation-Id: qa-96668263-879d-4763-882b-cef4fcd15119
Content-Type: application/json

--- request body ---
{"packId":"pack-50"}

--- response: 409 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-96668263-879d-4763-882b-cef4fcd15119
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

{"type":"https://reference-service.example/problems/idempotency-key-reused","title":"Idempotency-Key reused with a different request","status":409,"detail":"This key already completed a different purchase. Use a new key for a new purchase.","instance":"/v1/credits/purchases","correlationId":"qa-96668263-879d-4763-882b-cef4fcd15119"}
```

## 5. GET /v1/credits/balance

```text
#5 GET http://localhost:7070/v1/credits/balance
correlation: qa-bd8dd258-8f9b-40da-963e-d5bdfd51d9e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bd8dd258-8f9b-40da-963e-d5bdfd51d9e6
Content-Type: application/json

--- response: 200 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-bd8dd258-8f9b-40da-963e-d5bdfd51d9e6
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

{"balance":15,"currency":"credits","accountId":"acc_66b0dce4-224d-4c42-9eeb-adf64f0b3cf6"}
```

## 6. DELETE /v1/accounts/me

```text
#6 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-65bb3f63-309b-42f5-818d-94c58d5640b5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65bb3f63-309b-42f5-818d-94c58d5640b5
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Fri, 18 Dec 2026 08:28:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-65bb3f63-309b-42f5-818d-94c58d5640b5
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
correlation: qa-51115d02-fb6d-4f84-ae4f-f60047dd38da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-51115d02-fb6d-4f84-ae4f-f60047dd38da
Content-Type: application/json

--- request body ---
{"handle":"qa-2419269a1ae7","password":"****"}

--- response: 401 in 6 ms ---
Date: Fri, 18 Dec 2026 08:28:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-51115d02-fb6d-4f84-ae4f-f60047dd38da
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-51115d02-fb6d-4f84-ae4f-f60047dd38da"}
```
