# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[6]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 56 | `qa-df9e5d7d-7574-4b60-bce3-079c13ef012e` |
| 2 | `POST /v1/accounts` | 201 | 100 | `qa-4c11de87-3688-4ff1-8c5d-0cc8448908aa` |
| 3 | `POST /v1/auth/token` | 200 | 47 | `qa-6764bce9-b5da-408a-a5b8-30c284b06c0a` |
| 4 | `POST /v1/conversations` | 201 | 32 | `qa-4b0d278d-dbdf-4bd7-aa6a-7c539811d814` |
| 5 | `PATCH /v1/accounts/me` | 400 | 70 | `qa-e8e3152b-c66c-495a-a75b-87898b97fc07` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-b4ade07e-c85b-4a6e-b980-1afbcd5b52e6` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-dcbd5830-f0f8-41f9-85a8-2cb73745549f` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-4e1254ab-cc18-41bf-9199-d35a5c79c978` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-cacc18b7-055c-413a-81bf-557411a36a10` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-72a37fab-b4cd-4e40-8541-7975517ea233` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-df9e5d7d-7574-4b60-bce3-079c13ef012e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df9e5d7d-7574-4b60-bce3-079c13ef012e
Content-Type: application/json

--- request body ---
{"handle":"qa-f63633472121","displayName":"QA f63633472121","password":"****","region":"eu"}

--- response: 201 in 56 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-df9e5d7d-7574-4b60-bce3-079c13ef012e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 500
RateLimit-Reset: 8
Location: /v1/accounts/qa-f63633472121
X-Served-Region: eu
Content-Length: 181

{"id":"acc_83836726-8f39-40f4-81c7-ef92bb8e3fa0","handle":"qa-f63633472121","displayName":"QA f63633472121","region":"eu","role":"user","createdAt":"2026-12-17T08:35:58.596779654Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4c11de87-3688-4ff1-8c5d-0cc8448908aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c11de87-3688-4ff1-8c5d-0cc8448908aa
Content-Type: application/json

--- request body ---
{"handle":"qa-4e7e3c25c4ba","displayName":"QA 4e7e3c25c4ba","password":"****","region":"eu"}

--- response: 201 in 100 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c11de87-3688-4ff1-8c5d-0cc8448908aa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 488
RateLimit-Reset: 8
Location: /v1/accounts/qa-4e7e3c25c4ba
X-Served-Region: eu
Content-Length: 181

{"id":"acc_701dbdab-bfe2-4c5f-b772-ccc743e4a5cd","handle":"qa-4e7e3c25c4ba","displayName":"QA 4e7e3c25c4ba","region":"eu","role":"user","createdAt":"2026-12-17T08:35:58.732158901Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6764bce9-b5da-408a-a5b8-30c284b06c0a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6764bce9-b5da-408a-a5b8-30c284b06c0a
Content-Type: application/json

--- request body ---
{"handle":"qa-f63633472121","password":"****"}

--- response: 200 in 47 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-6764bce9-b5da-408a-a5b8-30c284b06c0a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 478
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_83836726-8f39-40f4-81c7-ef92bb8e3fa0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4b0d278d-dbdf-4bd7-aa6a-7c539811d814

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b0d278d-dbdf-4bd7-aa6a-7c539811d814
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4e7e3c25c4ba","subject":"Error contract","message":"Hi"}

--- response: 201 in 32 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b0d278d-dbdf-4bd7-aa6a-7c539811d814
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
Location: /v1/conversations/cnv_c20f7191-a4d3-4a68-9b3e-26c08a15437c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c20f7191-a4d3-4a68-9b3e-26c08a15437c","subject":"Error contract","status":"open","region":"eu","participants":["qa-f63633472121","qa-4e7e3c25c4ba"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:58.875871814Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-e8e3152b-c66c-495a-a75b-87898b97fc07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e8e3152b-c66c-495a-a75b-87898b97fc07
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 70 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e8e3152b-c66c-495a-a75b-87898b97fc07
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
Content-Length: 256

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts/me","correlationId":"qa-e8e3152b-c66c-495a-a75b-87898b97fc07"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b4ade07e-c85b-4a6e-b980-1afbcd5b52e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4ade07e-c85b-4a6e-b980-1afbcd5b52e6
Content-Type: application/json

--- request body ---
{"handle":"qa-4e7e3c25c4ba","password":"****"}

--- response: 200 in 32 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4ade07e-c85b-4a6e-b980-1afbcd5b52e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 459
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_701dbdab-bfe2-4c5f-b772-ccc743e4a5cd"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-dcbd5830-f0f8-41f9-85a8-2cb73745549f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dcbd5830-f0f8-41f9-85a8-2cb73745549f
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-dcbd5830-f0f8-41f9-85a8-2cb73745549f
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
correlation: qa-4e1254ab-cc18-41bf-9199-d35a5c79c978

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e1254ab-cc18-41bf-9199-d35a5c79c978
Content-Type: application/json

--- request body ---
{"handle":"qa-4e7e3c25c4ba","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4e1254ab-cc18-41bf-9199-d35a5c79c978
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 450
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4e1254ab-cc18-41bf-9199-d35a5c79c978"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cacc18b7-055c-413a-81bf-557411a36a10

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cacc18b7-055c-413a-81bf-557411a36a10
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cacc18b7-055c-413a-81bf-557411a36a10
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
correlation: qa-72a37fab-b4cd-4e40-8541-7975517ea233

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72a37fab-b4cd-4e40-8541-7975517ea233
Content-Type: application/json

--- request body ---
{"handle":"qa-f63633472121","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-72a37fab-b4cd-4e40-8541-7975517ea233
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 439
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-72a37fab-b4cd-4e40-8541-7975517ea233"}
```
