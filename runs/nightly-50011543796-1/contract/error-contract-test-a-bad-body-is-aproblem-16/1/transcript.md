# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[16]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 49 | `qa-a74568d3-a04f-4c44-b8c3-53d0a4b4763e` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-9f59eb1a-8ec1-46c2-befd-06c79e90c25d` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-e1caf2c2-708f-4ece-b653-5a2fbee1d7c1` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-3bb09312-0da8-4a8e-aa82-7f17ede7b53f` |
| 5 | `POST /v1/credits/purchases` | 415 | 16 | `qa-50f41e56-5ac4-4b78-89c4-93d0fc71d623` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-cd71b5bf-c091-4b40-af7d-a84d0ebc7e4d` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-8b40821d-b3ca-4247-b3fa-b876cb74e663` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-77a2a384-fe44-4ad3-b55b-e646cd9d5af3` |
| 9 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-e4621c88-2cb8-4056-9d41-289c657bb422` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-cb7da289-db68-4e17-8403-eb0c2ad37190` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a74568d3-a04f-4c44-b8c3-53d0a4b4763e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a74568d3-a04f-4c44-b8c3-53d0a4b4763e
Content-Type: application/json

--- request body ---
{"handle":"qa-81f97fe75175","displayName":"QA 81f97fe75175","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-a74568d3-a04f-4c44-b8c3-53d0a4b4763e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 336
RateLimit-Reset: 6
Location: /v1/accounts/qa-81f97fe75175
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b3f95cde-022d-44bc-974e-da9d3d29bfde","handle":"qa-81f97fe75175","displayName":"QA 81f97fe75175","region":"eu","role":"user","createdAt":"2026-12-17T08:36:00.541642555Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9f59eb1a-8ec1-46c2-befd-06c79e90c25d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f59eb1a-8ec1-46c2-befd-06c79e90c25d
Content-Type: application/json

--- request body ---
{"handle":"qa-0fa62d8b2962","displayName":"QA 0fa62d8b2962","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f59eb1a-8ec1-46c2-befd-06c79e90c25d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 330
RateLimit-Reset: 6
Location: /v1/accounts/qa-0fa62d8b2962
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c3746d0c-11f9-4c8c-8084-c20f1741f532","handle":"qa-0fa62d8b2962","displayName":"QA 0fa62d8b2962","region":"eu","role":"user","createdAt":"2026-12-17T08:36:00.575210358Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e1caf2c2-708f-4ece-b653-5a2fbee1d7c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1caf2c2-708f-4ece-b653-5a2fbee1d7c1
Content-Type: application/json

--- request body ---
{"handle":"qa-81f97fe75175","password":"****"}

--- response: 200 in 21 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-e1caf2c2-708f-4ece-b653-5a2fbee1d7c1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 326
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b3f95cde-022d-44bc-974e-da9d3d29bfde"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3bb09312-0da8-4a8e-aa82-7f17ede7b53f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3bb09312-0da8-4a8e-aa82-7f17ede7b53f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0fa62d8b2962","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-3bb09312-0da8-4a8e-aa82-7f17ede7b53f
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
Location: /v1/conversations/cnv_400bffa4-dd57-4bc3-8bfd-81c445977a34
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_400bffa4-dd57-4bc3-8bfd-81c445977a34","subject":"Error contract","status":"open","region":"eu","participants":["qa-81f97fe75175","qa-0fa62d8b2962"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:36:00.639847042Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-50f41e56-5ac4-4b78-89c4-93d0fc71d623

--- request headers ---
Accept: application/json
Idempotency-Key: qa-31b4c6dd9bde49a4ba55ea5c5ea8504a
X-Correlation-Id: qa-50f41e56-5ac4-4b78-89c4-93d0fc71d623
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 16 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-50f41e56-5ac4-4b78-89c4-93d0fc71d623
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
Content-Length: 261

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/credits/purchases","correlationId":"qa-50f41e56-5ac4-4b78-89c4-93d0fc71d623"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-cd71b5bf-c091-4b40-af7d-a84d0ebc7e4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd71b5bf-c091-4b40-af7d-a84d0ebc7e4d
Content-Type: application/json

--- request body ---
{"handle":"qa-0fa62d8b2962","password":"****"}

--- response: 200 in 28 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd71b5bf-c091-4b40-af7d-a84d0ebc7e4d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 316
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c3746d0c-11f9-4c8c-8084-c20f1741f532"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8b40821d-b3ca-4247-b3fa-b876cb74e663

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b40821d-b3ca-4247-b3fa-b876cb74e663
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8b40821d-b3ca-4247-b3fa-b876cb74e663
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
correlation: qa-77a2a384-fe44-4ad3-b55b-e646cd9d5af3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77a2a384-fe44-4ad3-b55b-e646cd9d5af3
Content-Type: application/json

--- request body ---
{"handle":"qa-0fa62d8b2962","password":"****"}

--- response: 401 in 15 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-77a2a384-fe44-4ad3-b55b-e646cd9d5af3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 313
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-77a2a384-fe44-4ad3-b55b-e646cd9d5af3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e4621c88-2cb8-4056-9d41-289c657bb422

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e4621c88-2cb8-4056-9d41-289c657bb422
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e4621c88-2cb8-4056-9d41-289c657bb422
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
correlation: qa-cb7da289-db68-4e17-8403-eb0c2ad37190

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb7da289-db68-4e17-8403-eb0c2ad37190
Content-Type: application/json

--- request body ---
{"handle":"qa-81f97fe75175","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cb7da289-db68-4e17-8403-eb0c2ad37190
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 308
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cb7da289-db68-4e17-8403-eb0c2ad37190"}
```
