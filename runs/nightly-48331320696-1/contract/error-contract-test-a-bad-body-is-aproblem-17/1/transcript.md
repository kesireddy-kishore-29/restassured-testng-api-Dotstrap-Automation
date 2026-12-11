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
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-cbc538ae-09a7-4044-a43b-dd5636bc8dc8` |
| 2 | `POST /v1/accounts` | 201 | 16 | `qa-5619bb9b-d148-4a12-a1fc-b5547a923580` |
| 3 | `POST /v1/auth/token` | 200 | 13 | `qa-45743bd6-65cf-43bf-b23f-2c57a2fb065c` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-de9a9c27-ee3c-4541-b9a6-e38f6a230c4f` |
| 5 | `POST /v1/credits/purchases` | 422 | 10 | `qa-2141ded7-d1bc-4bbf-9f0d-543601353428` |
| 6 | `POST /v1/auth/token` | 200 | 15 | `qa-68e555a1-b909-4e85-bd86-8cd4b58256e9` |
| 7 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-07577bec-3c30-40be-b2d8-7cc9765eb7b2` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-2e2278fe-cd9a-48b2-b3d6-9b82a3eb4a32` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-c9e0298d-b065-43d3-82c9-9e09ac0e0cfa` |
| 10 | `POST /v1/auth/token` | 401 | 3 | `qa-4f3ab33b-4cb1-4a8b-8da9-145c43bd8ff9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cbc538ae-09a7-4044-a43b-dd5636bc8dc8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbc538ae-09a7-4044-a43b-dd5636bc8dc8
Content-Type: application/json

--- request body ---
{"handle":"qa-b56d340be775","displayName":"QA b56d340be775","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-cbc538ae-09a7-4044-a43b-dd5636bc8dc8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 310
RateLimit-Reset: 7
Location: /v1/accounts/qa-b56d340be775
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4a6fc472-b45a-42ba-a3c4-93ad795ee263","handle":"qa-b56d340be775","displayName":"QA b56d340be775","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.499818074Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5619bb9b-d148-4a12-a1fc-b5547a923580

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5619bb9b-d148-4a12-a1fc-b5547a923580
Content-Type: application/json

--- request body ---
{"handle":"qa-7aa1ca893cbb","displayName":"QA 7aa1ca893cbb","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-5619bb9b-d148-4a12-a1fc-b5547a923580
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 307
RateLimit-Reset: 7
Location: /v1/accounts/qa-7aa1ca893cbb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_29c1826c-7af8-4917-822b-a83fe3947c3d","handle":"qa-7aa1ca893cbb","displayName":"QA 7aa1ca893cbb","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.525875632Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-45743bd6-65cf-43bf-b23f-2c57a2fb065c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45743bd6-65cf-43bf-b23f-2c57a2fb065c
Content-Type: application/json

--- request body ---
{"handle":"qa-b56d340be775","password":"****"}

--- response: 200 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-45743bd6-65cf-43bf-b23f-2c57a2fb065c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 305
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4a6fc472-b45a-42ba-a3c4-93ad795ee263"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-de9a9c27-ee3c-4541-b9a6-e38f6a230c4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de9a9c27-ee3c-4541-b9a6-e38f6a230c4f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7aa1ca893cbb","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-de9a9c27-ee3c-4541-b9a6-e38f6a230c4f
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
Location: /v1/conversations/cnv_0c9f16b1-f57a-4adc-a653-1ef862487ebe
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_0c9f16b1-f57a-4adc-a653-1ef862487ebe","subject":"Error contract","status":"open","region":"eu","participants":["qa-b56d340be775","qa-7aa1ca893cbb"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:21.559164302Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-2141ded7-d1bc-4bbf-9f0d-543601353428

--- request headers ---
Accept: application/json
Idempotency-Key: qa-93ae972c64da4b1b9e02714109b2ef82
X-Correlation-Id: qa-2141ded7-d1bc-4bbf-9f0d-543601353428
Content-Type: application/json

--- request body ---
{"packId":"pack-0"}

--- response: 422 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2141ded7-d1bc-4bbf-9f0d-543601353428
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-2141ded7-d1bc-4bbf-9f0d-543601353428","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-68e555a1-b909-4e85-bd86-8cd4b58256e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68e555a1-b909-4e85-bd86-8cd4b58256e9
Content-Type: application/json

--- request body ---
{"handle":"qa-7aa1ca893cbb","password":"****"}

--- response: 200 in 15 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-68e555a1-b909-4e85-bd86-8cd4b58256e9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 298
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_29c1826c-7af8-4917-822b-a83fe3947c3d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-07577bec-3c30-40be-b2d8-7cc9765eb7b2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07577bec-3c30-40be-b2d8-7cc9765eb7b2
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-07577bec-3c30-40be-b2d8-7cc9765eb7b2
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
correlation: qa-2e2278fe-cd9a-48b2-b3d6-9b82a3eb4a32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e2278fe-cd9a-48b2-b3d6-9b82a3eb4a32
Content-Type: application/json

--- request body ---
{"handle":"qa-7aa1ca893cbb","password":"****"}

--- response: 401 in 12 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2e2278fe-cd9a-48b2-b3d6-9b82a3eb4a32
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 293
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2e2278fe-cd9a-48b2-b3d6-9b82a3eb4a32"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c9e0298d-b065-43d3-82c9-9e09ac0e0cfa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c9e0298d-b065-43d3-82c9-9e09ac0e0cfa
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c9e0298d-b065-43d3-82c9-9e09ac0e0cfa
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
correlation: qa-4f3ab33b-4cb1-4a8b-8da9-145c43bd8ff9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f3ab33b-4cb1-4a8b-8da9-145c43bd8ff9
Content-Type: application/json

--- request body ---
{"handle":"qa-b56d340be775","password":"****"}

--- response: 401 in 3 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4f3ab33b-4cb1-4a8b-8da9-145c43bd8ff9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 290
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4f3ab33b-4cb1-4a8b-8da9-145c43bd8ff9"}
```
