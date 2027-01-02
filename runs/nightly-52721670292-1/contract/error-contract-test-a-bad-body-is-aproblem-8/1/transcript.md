# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[8]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-5ebf6ca6-3501-42e3-9ac4-d52daeabae5e` |
| 2 | `POST /v1/accounts` | 201 | 23 | `qa-31c5a29a-c00b-4bf1-8073-748c51e2ad6d` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-f9f2e012-b6ef-4c4e-8359-e429671ec309` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-5b8a0c24-8040-4c15-ab7f-97a7f135bea4` |
| 5 | `PATCH /v1/accounts/me` | 422 | 12 | `qa-102270b5-645e-44e3-bb81-7d2f14ac2a8b` |
| 6 | `POST /v1/auth/token` | 200 | 20 | `qa-b84f5e21-eb26-4899-b846-263fa6c20547` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-65ee8a78-9ee1-4710-886f-25d33861fb41` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-74ba99b6-9b49-42ee-ac7a-2e42b180fbb8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-a48217b3-7bbf-4760-a139-f2d467417a59` |
| 10 | `POST /v1/auth/token` | 401 | 20 | `qa-dfc835a9-268c-4bc3-a680-5301a2dded5e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5ebf6ca6-3501-42e3-9ac4-d52daeabae5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ebf6ca6-3501-42e3-9ac4-d52daeabae5e
Content-Type: application/json

--- request body ---
{"handle":"qa-80afd9e4282c","displayName":"QA 80afd9e4282c","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ebf6ca6-3501-42e3-9ac4-d52daeabae5e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 438
RateLimit-Reset: 8
Location: /v1/accounts/qa-80afd9e4282c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e0f2c11f-1470-4cf3-98b3-c0debfd668d3","handle":"qa-80afd9e4282c","displayName":"QA 80afd9e4282c","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.549545542Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-31c5a29a-c00b-4bf1-8073-748c51e2ad6d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31c5a29a-c00b-4bf1-8073-748c51e2ad6d
Content-Type: application/json

--- request body ---
{"handle":"qa-c3b5997dbe73","displayName":"QA c3b5997dbe73","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-31c5a29a-c00b-4bf1-8073-748c51e2ad6d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 432
RateLimit-Reset: 8
Location: /v1/accounts/qa-c3b5997dbe73
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0929a506-6eb4-46b7-8600-5746fec6faaa","handle":"qa-c3b5997dbe73","displayName":"QA c3b5997dbe73","region":"eu","role":"user","createdAt":"2026-12-30T09:31:18.583461323Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f9f2e012-b6ef-4c4e-8359-e429671ec309

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9f2e012-b6ef-4c4e-8359-e429671ec309
Content-Type: application/json

--- request body ---
{"handle":"qa-80afd9e4282c","password":"****"}

--- response: 200 in 21 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9f2e012-b6ef-4c4e-8359-e429671ec309
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 427
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e0f2c11f-1470-4cf3-98b3-c0debfd668d3"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5b8a0c24-8040-4c15-ab7f-97a7f135bea4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b8a0c24-8040-4c15-ab7f-97a7f135bea4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c3b5997dbe73","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-5b8a0c24-8040-4c15-ab7f-97a7f135bea4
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
Location: /v1/conversations/cnv_8484237e-ecc2-424e-8572-75fb5a594c2c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8484237e-ecc2-424e-8572-75fb5a594c2c","subject":"Error contract","status":"open","region":"eu","participants":["qa-80afd9e4282c","qa-c3b5997dbe73"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-30T09:31:18.637855932Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-102270b5-645e-44e3-bb81-7d2f14ac2a8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-102270b5-645e-44e3-bb81-7d2f14ac2a8b
Content-Type: application/json

--- request body ---
{"displayName":"   "}

--- response: 422 in 12 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-102270b5-645e-44e3-bb81-7d2f14ac2a8b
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
Content-Length: 316

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts/me","correlationId":"qa-102270b5-645e-44e3-bb81-7d2f14ac2a8b","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b84f5e21-eb26-4899-b846-263fa6c20547

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b84f5e21-eb26-4899-b846-263fa6c20547
Content-Type: application/json

--- request body ---
{"handle":"qa-c3b5997dbe73","password":"****"}

--- response: 200 in 20 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-b84f5e21-eb26-4899-b846-263fa6c20547
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 403
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0929a506-6eb4-46b7-8600-5746fec6faaa"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-65ee8a78-9ee1-4710-886f-25d33861fb41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-65ee8a78-9ee1-4710-886f-25d33861fb41
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-65ee8a78-9ee1-4710-886f-25d33861fb41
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
correlation: qa-74ba99b6-9b49-42ee-ac7a-2e42b180fbb8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74ba99b6-9b49-42ee-ac7a-2e42b180fbb8
Content-Type: application/json

--- request body ---
{"handle":"qa-c3b5997dbe73","password":"****"}

--- response: 401 in 15 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-74ba99b6-9b49-42ee-ac7a-2e42b180fbb8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 399
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-74ba99b6-9b49-42ee-ac7a-2e42b180fbb8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a48217b3-7bbf-4760-a139-f2d467417a59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a48217b3-7bbf-4760-a139-f2d467417a59
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a48217b3-7bbf-4760-a139-f2d467417a59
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
correlation: qa-dfc835a9-268c-4bc3-a680-5301a2dded5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dfc835a9-268c-4bc3-a680-5301a2dded5e
Content-Type: application/json

--- request body ---
{"handle":"qa-80afd9e4282c","password":"****"}

--- response: 401 in 20 ms ---
Date: Wed, 30 Dec 2026 09:31:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dfc835a9-268c-4bc3-a680-5301a2dded5e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 388
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dfc835a9-268c-4bc3-a680-5301a2dded5e"}
```
