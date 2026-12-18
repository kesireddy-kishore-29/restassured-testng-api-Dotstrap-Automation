# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[17]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 22 | `qa-e55eb673-0eb4-45ed-9206-949faee96e64` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-bc76d70b-19a5-40d6-9a55-1ae0c3e06223` |
| 3 | `POST /v1/auth/token` | 200 | 14 | `qa-12c88988-be24-4028-a99b-765d6bff0be9` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-2fd7db15-5f5e-46b9-9e39-05996618d323` |
| 5 | `POST /v1/credits/purchases` | 422 | 13 | `qa-add49bc8-240d-4d2e-b441-bce57f6da021` |
| 6 | `POST /v1/auth/token` | 200 | 30 | `qa-d6e8f601-3136-4178-80fd-8e079baadc46` |
| 7 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-f866b4aa-4459-4d02-bd45-7002715a0e6e` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-2fe8a0cb-3a58-4eb6-9871-81be7339dc49` |
| 9 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-b0034cef-6d44-43f7-b248-ad664dcacd3a` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-568c5081-ad54-4695-9df8-84cdf445685b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e55eb673-0eb4-45ed-9206-949faee96e64

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e55eb673-0eb4-45ed-9206-949faee96e64
Content-Type: application/json

--- request body ---
{"handle":"qa-40b685cf9fe2","displayName":"QA 40b685cf9fe2","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-e55eb673-0eb4-45ed-9206-949faee96e64
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 332
RateLimit-Reset: 6
Location: /v1/accounts/qa-40b685cf9fe2
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b5f2f035-538f-4c8b-8af8-748e63fd3247","handle":"qa-40b685cf9fe2","displayName":"QA 40b685cf9fe2","region":"eu","role":"user","createdAt":"2026-12-17T08:36:00.547449818Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bc76d70b-19a5-40d6-9a55-1ae0c3e06223

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc76d70b-19a5-40d6-9a55-1ae0c3e06223
Content-Type: application/json

--- request body ---
{"handle":"qa-4872d9c3c4ee","displayName":"QA 4872d9c3c4ee","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-bc76d70b-19a5-40d6-9a55-1ae0c3e06223
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 329
RateLimit-Reset: 6
Location: /v1/accounts/qa-4872d9c3c4ee
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0bc1fdc4-1481-47bf-ab75-4859296818eb","handle":"qa-4872d9c3c4ee","displayName":"QA 4872d9c3c4ee","region":"eu","role":"user","createdAt":"2026-12-17T08:36:00.594099925Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-12c88988-be24-4028-a99b-765d6bff0be9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12c88988-be24-4028-a99b-765d6bff0be9
Content-Type: application/json

--- request body ---
{"handle":"qa-40b685cf9fe2","password":"****"}

--- response: 200 in 14 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-12c88988-be24-4028-a99b-765d6bff0be9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 325
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b5f2f035-538f-4c8b-8af8-748e63fd3247"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2fd7db15-5f5e-46b9-9e39-05996618d323

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fd7db15-5f5e-46b9-9e39-05996618d323
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4872d9c3c4ee","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-2fd7db15-5f5e-46b9-9e39-05996618d323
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
Location: /v1/conversations/cnv_ab991cc8-00df-43c4-8f23-a43ba5bf30e1
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ab991cc8-00df-43c4-8f23-a43ba5bf30e1","subject":"Error contract","status":"open","region":"eu","participants":["qa-40b685cf9fe2","qa-4872d9c3c4ee"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:36:00.637737544Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-add49bc8-240d-4d2e-b441-bce57f6da021

--- request headers ---
Accept: application/json
Idempotency-Key: qa-53dc888156c7492b9903693fcead5acf
X-Correlation-Id: qa-add49bc8-240d-4d2e-b441-bce57f6da021
Content-Type: application/json

--- request body ---
{"packId":"pack-0"}

--- response: 422 in 13 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-add49bc8-240d-4d2e-b441-bce57f6da021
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-add49bc8-240d-4d2e-b441-bce57f6da021","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d6e8f601-3136-4178-80fd-8e079baadc46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d6e8f601-3136-4178-80fd-8e079baadc46
Content-Type: application/json

--- request body ---
{"handle":"qa-4872d9c3c4ee","password":"****"}

--- response: 200 in 30 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-d6e8f601-3136-4178-80fd-8e079baadc46
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 317
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0bc1fdc4-1481-47bf-ab75-4859296818eb"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f866b4aa-4459-4d02-bd45-7002715a0e6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f866b4aa-4459-4d02-bd45-7002715a0e6e
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f866b4aa-4459-4d02-bd45-7002715a0e6e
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
```

## 8. POST /v1/auth/token

```text
#8 POST http://localhost:7070/v1/auth/token
correlation: qa-2fe8a0cb-3a58-4eb6-9871-81be7339dc49

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fe8a0cb-3a58-4eb6-9871-81be7339dc49
Content-Type: application/json

--- request body ---
{"handle":"qa-4872d9c3c4ee","password":"****"}

--- response: 401 in 13 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2fe8a0cb-3a58-4eb6-9871-81be7339dc49
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 314
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2fe8a0cb-3a58-4eb6-9871-81be7339dc49"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b0034cef-6d44-43f7-b248-ad664dcacd3a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b0034cef-6d44-43f7-b248-ad664dcacd3a
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b0034cef-6d44-43f7-b248-ad664dcacd3a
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
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-568c5081-ad54-4695-9df8-84cdf445685b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-568c5081-ad54-4695-9df8-84cdf445685b
Content-Type: application/json

--- request body ---
{"handle":"qa-40b685cf9fe2","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-568c5081-ad54-4695-9df8-84cdf445685b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 312
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-568c5081-ad54-4695-9df8-84cdf445685b"}
```
