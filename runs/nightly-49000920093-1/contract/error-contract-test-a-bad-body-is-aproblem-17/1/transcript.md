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
| 1 | `POST /v1/accounts` | 201 | 10 | `qa-c43b547d-405e-4a51-a6c0-3da300d802a8` |
| 2 | `POST /v1/accounts` | 201 | 15 | `qa-398333ba-0a88-417d-bb5f-83f676bb6d1a` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-2ef6c022-f287-4711-bf22-fed0b5ca03c2` |
| 4 | `POST /v1/conversations` | 201 | 4 | `qa-7eda82f9-1772-4064-87e2-69ba92300f43` |
| 5 | `POST /v1/credits/purchases` | 422 | 7 | `qa-ee3d01f9-f435-4e83-a75b-79ea571a021e` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-7cbda09f-4633-4897-a9e0-36c3e1307dda` |
| 7 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-b67646dc-ace3-48d7-833a-77ea52a5ae65` |
| 8 | `POST /v1/auth/token` | 401 | 6 | `qa-cf2284d8-b7ea-4705-a75d-7c80a56277de` |
| 9 | `DELETE /v1/accounts/me` | 204 | 4 | `qa-4f814998-d90d-49e1-a70e-bc7b332ac318` |
| 10 | `POST /v1/auth/token` | 401 | 2 | `qa-e3f0a8b2-e7bb-4c6a-a1d0-5ab7aa1d87f7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c43b547d-405e-4a51-a6c0-3da300d802a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c43b547d-405e-4a51-a6c0-3da300d802a8
Content-Type: application/json

--- request body ---
{"handle":"qa-123df2e85e60","displayName":"QA 123df2e85e60","password":"****","region":"eu"}

--- response: 201 in 10 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-c43b547d-405e-4a51-a6c0-3da300d802a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 315
RateLimit-Reset: 7
Location: /v1/accounts/qa-123df2e85e60
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8f1129dd-fabf-460d-9010-b07f67222562","handle":"qa-123df2e85e60","displayName":"QA 123df2e85e60","region":"eu","role":"user","createdAt":"2026-12-12T17:00:11.187049536Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-398333ba-0a88-417d-bb5f-83f676bb6d1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-398333ba-0a88-417d-bb5f-83f676bb6d1a
Content-Type: application/json

--- request body ---
{"handle":"qa-b722a394a06b","displayName":"QA b722a394a06b","password":"****","region":"eu"}

--- response: 201 in 15 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-398333ba-0a88-417d-bb5f-83f676bb6d1a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 312
RateLimit-Reset: 7
Location: /v1/accounts/qa-b722a394a06b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f3bda4ce-4be8-42f5-ace9-5c1e66680ea3","handle":"qa-b722a394a06b","displayName":"QA b722a394a06b","region":"eu","role":"user","createdAt":"2026-12-12T17:00:11.204328218Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-2ef6c022-f287-4711-bf22-fed0b5ca03c2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ef6c022-f287-4711-bf22-fed0b5ca03c2
Content-Type: application/json

--- request body ---
{"handle":"qa-123df2e85e60","password":"****"}

--- response: 200 in 20 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ef6c022-f287-4711-bf22-fed0b5ca03c2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 308
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8f1129dd-fabf-460d-9010-b07f67222562"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7eda82f9-1772-4064-87e2-69ba92300f43

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7eda82f9-1772-4064-87e2-69ba92300f43
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b722a394a06b","subject":"Error contract","message":"Hi"}

--- response: 201 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-7eda82f9-1772-4064-87e2-69ba92300f43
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
Location: /v1/conversations/cnv_4833d3f5-c6f3-4499-9550-8220b0cb495a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4833d3f5-c6f3-4499-9550-8220b0cb495a","subject":"Error contract","status":"open","region":"eu","participants":["qa-123df2e85e60","qa-b722a394a06b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-12T17:00:11.246805505Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-ee3d01f9-f435-4e83-a75b-79ea571a021e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-9737d0666a4b4226a000c10670a5befc
X-Correlation-Id: qa-ee3d01f9-f435-4e83-a75b-79ea571a021e
Content-Type: application/json

--- request body ---
{"packId":"pack-0"}

--- response: 422 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ee3d01f9-f435-4e83-a75b-79ea571a021e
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/credits/purchases","correlationId":"qa-ee3d01f9-f435-4e83-a75b-79ea571a021e","errors":[{"field":"packId","message":"one of: pack-10, pack-50"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7cbda09f-4633-4897-a9e0-36c3e1307dda

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7cbda09f-4633-4897-a9e0-36c3e1307dda
Content-Type: application/json

--- request body ---
{"handle":"qa-b722a394a06b","password":"****"}

--- response: 200 in 19 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-7cbda09f-4633-4897-a9e0-36c3e1307dda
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f3bda4ce-4be8-42f5-ace9-5c1e66680ea3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b67646dc-ace3-48d7-833a-77ea52a5ae65

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b67646dc-ace3-48d7-833a-77ea52a5ae65
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b67646dc-ace3-48d7-833a-77ea52a5ae65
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
correlation: qa-cf2284d8-b7ea-4705-a75d-7c80a56277de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf2284d8-b7ea-4705-a75d-7c80a56277de
Content-Type: application/json

--- request body ---
{"handle":"qa-b722a394a06b","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cf2284d8-b7ea-4705-a75d-7c80a56277de
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 295
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cf2284d8-b7ea-4705-a75d-7c80a56277de"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4f814998-d90d-49e1-a70e-bc7b332ac318

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f814998-d90d-49e1-a70e-bc7b332ac318
Content-Type: application/json

--- response: 204 in 4 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4f814998-d90d-49e1-a70e-bc7b332ac318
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
correlation: qa-e3f0a8b2-e7bb-4c6a-a1d0-5ab7aa1d87f7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3f0a8b2-e7bb-4c6a-a1d0-5ab7aa1d87f7
Content-Type: application/json

--- request body ---
{"handle":"qa-123df2e85e60","password":"****"}

--- response: 401 in 2 ms ---
Date: Sat, 12 Dec 2026 17:00:11 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e3f0a8b2-e7bb-4c6a-a1d0-5ab7aa1d87f7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 294
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e3f0a8b2-e7bb-4c6a-a1d0-5ab7aa1d87f7"}
```
