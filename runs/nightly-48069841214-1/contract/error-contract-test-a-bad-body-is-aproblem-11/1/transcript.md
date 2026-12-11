# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[11]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-85f89d85-060a-479d-a187-73b0bb8588a9` |
| 2 | `POST /v1/accounts` | 201 | 44 | `qa-283f1dae-1bd3-49ba-949f-21b5c5989fab` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-757fb529-0d5e-4e34-8837-6aff0b780065` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-83bcef33-7e6f-478b-b921-104b93c4806f` |
| 5 | `POST /v1/conversations` | 422 | 27 | `qa-070d6e49-135c-4e77-b435-40fd3275807d` |
| 6 | `POST /v1/auth/token` | 200 | 22 | `qa-63f133c9-4416-4b1e-8783-f1438b3379e5` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-5a964409-d5c0-4d25-993e-0577a9f5cc45` |
| 8 | `POST /v1/auth/token` | 401 | 10 | `qa-77b0c064-11cd-4bf8-b88b-82c5b4ab0987` |
| 9 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-f8c766db-b242-48c8-ac28-bd000ed2432c` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-053b7090-fd85-4b2f-b4c3-9578f2d52386` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-85f89d85-060a-479d-a187-73b0bb8588a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85f89d85-060a-479d-a187-73b0bb8588a9
Content-Type: application/json

--- request body ---
{"handle":"qa-62f4a7d69495","displayName":"QA 62f4a7d69495","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-85f89d85-060a-479d-a187-73b0bb8588a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 401
RateLimit-Reset: 7
Location: /v1/accounts/qa-62f4a7d69495
X-Served-Region: eu
Content-Length: 181

{"id":"acc_655a89e8-fdd4-4884-82ff-ab11f36640e4","handle":"qa-62f4a7d69495","displayName":"QA 62f4a7d69495","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.957199404Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-283f1dae-1bd3-49ba-949f-21b5c5989fab

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-283f1dae-1bd3-49ba-949f-21b5c5989fab
Content-Type: application/json

--- request body ---
{"handle":"qa-9a847172f72b","displayName":"QA 9a847172f72b","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-283f1dae-1bd3-49ba-949f-21b5c5989fab
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 395
RateLimit-Reset: 7
Location: /v1/accounts/qa-9a847172f72b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fff78f54-9d12-4e83-a11f-5bbb1a7e8ed9","handle":"qa-9a847172f72b","displayName":"QA 9a847172f72b","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.988861108Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-757fb529-0d5e-4e34-8837-6aff0b780065

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-757fb529-0d5e-4e34-8837-6aff0b780065
Content-Type: application/json

--- request body ---
{"handle":"qa-62f4a7d69495","password":"****"}

--- response: 200 in 27 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-757fb529-0d5e-4e34-8837-6aff0b780065
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 390
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_655a89e8-fdd4-4884-82ff-ab11f36640e4"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-83bcef33-7e6f-478b-b921-104b93c4806f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83bcef33-7e6f-478b-b921-104b93c4806f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9a847172f72b","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-83bcef33-7e6f-478b-b921-104b93c4806f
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
Location: /v1/conversations/cnv_3ba635cf-b4e7-43ca-a137-66ac2b39bdcd
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3ba635cf-b4e7-43ca-a137-66ac2b39bdcd","subject":"Error contract","status":"open","region":"eu","participants":["qa-62f4a7d69495","qa-9a847172f72b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:20.075340408Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-070d6e49-135c-4e77-b435-40fd3275807d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-070d6e49-135c-4e77-b435-40fd3275807d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9a847172f72b","subject":" ","message":"Hi"}

--- response: 422 in 27 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-070d6e49-135c-4e77-b435-40fd3275807d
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations","correlationId":"qa-070d6e49-135c-4e77-b435-40fd3275807d","errors":[{"field":"subject","message":"1-120 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-63f133c9-4416-4b1e-8783-f1438b3379e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63f133c9-4416-4b1e-8783-f1438b3379e5
Content-Type: application/json

--- request body ---
{"handle":"qa-9a847172f72b","password":"****"}

--- response: 200 in 22 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-63f133c9-4416-4b1e-8783-f1438b3379e5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 370
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fff78f54-9d12-4e83-a11f-5bbb1a7e8ed9"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5a964409-d5c0-4d25-993e-0577a9f5cc45

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a964409-d5c0-4d25-993e-0577a9f5cc45
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5a964409-d5c0-4d25-993e-0577a9f5cc45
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
correlation: qa-77b0c064-11cd-4bf8-b88b-82c5b4ab0987

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-77b0c064-11cd-4bf8-b88b-82c5b4ab0987
Content-Type: application/json

--- request body ---
{"handle":"qa-9a847172f72b","password":"****"}

--- response: 401 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-77b0c064-11cd-4bf8-b88b-82c5b4ab0987
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 361
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-77b0c064-11cd-4bf8-b88b-82c5b4ab0987"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f8c766db-b242-48c8-ac28-bd000ed2432c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8c766db-b242-48c8-ac28-bd000ed2432c
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f8c766db-b242-48c8-ac28-bd000ed2432c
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
correlation: qa-053b7090-fd85-4b2f-b4c3-9578f2d52386

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-053b7090-fd85-4b2f-b4c3-9578f2d52386
Content-Type: application/json

--- request body ---
{"handle":"qa-62f4a7d69495","password":"****"}

--- response: 401 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-053b7090-fd85-4b2f-b4c3-9578f2d52386
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 351
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-053b7090-fd85-4b2f-b4c3-9578f2d52386"}
```
