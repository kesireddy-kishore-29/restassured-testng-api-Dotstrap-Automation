# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[9]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-245e1a04-1851-4f0a-a2e0-3eba233c2906` |
| 2 | `POST /v1/accounts` | 201 | 43 | `qa-e3c49ae9-8436-4e9b-bc71-9977ddb7b567` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-7d7b887b-0b6e-47b3-946d-c37b0c24f3df` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-bbfd11b2-86a2-4839-ad42-451bed6b2704` |
| 5 | `POST /v1/conversations` | 400 | 19 | `qa-3e1ab613-5bdb-4667-827e-84437884ff92` |
| 6 | `POST /v1/auth/token` | 200 | 46 | `qa-a3528d12-d29d-4712-8882-2a6585478b15` |
| 7 | `DELETE /v1/accounts/me` | 204 | 30 | `qa-fbb601c3-0367-4e88-8568-fff8e64f7f9b` |
| 8 | `POST /v1/auth/token` | 401 | 35 | `qa-7a72db87-583f-4bb3-a111-61fb819f62b8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-11e57511-bc5b-4f8e-aa64-760dd2903d5e` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-107eef96-ced8-43fa-a99d-9ae46d357ba0` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-245e1a04-1851-4f0a-a2e0-3eba233c2906

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-245e1a04-1851-4f0a-a2e0-3eba233c2906
Content-Type: application/json

--- request body ---
{"handle":"qa-67b4fa65df5e","displayName":"QA 67b4fa65df5e","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-245e1a04-1851-4f0a-a2e0-3eba233c2906
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 431
RateLimit-Reset: 7
Location: /v1/accounts/qa-67b4fa65df5e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0ad0f74e-64b3-4071-a8b2-486921e6f0cd","handle":"qa-67b4fa65df5e","displayName":"QA 67b4fa65df5e","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.379371937Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e3c49ae9-8436-4e9b-bc71-9977ddb7b567

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3c49ae9-8436-4e9b-bc71-9977ddb7b567
Content-Type: application/json

--- request body ---
{"handle":"qa-6d680d18c1c0","displayName":"QA 6d680d18c1c0","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3c49ae9-8436-4e9b-bc71-9977ddb7b567
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 423
RateLimit-Reset: 7
Location: /v1/accounts/qa-6d680d18c1c0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6106227f-2765-4483-a69f-b0671613abc5","handle":"qa-6d680d18c1c0","displayName":"QA 6d680d18c1c0","region":"eu","role":"user","createdAt":"2026-12-17T08:35:59.447591766Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7d7b887b-0b6e-47b3-946d-c37b0c24f3df

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d7b887b-0b6e-47b3-946d-c37b0c24f3df
Content-Type: application/json

--- request body ---
{"handle":"qa-67b4fa65df5e","password":"****"}

--- response: 200 in 21 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-7d7b887b-0b6e-47b3-946d-c37b0c24f3df
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 414
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0ad0f74e-64b3-4071-a8b2-486921e6f0cd"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-bbfd11b2-86a2-4839-ad42-451bed6b2704

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbfd11b2-86a2-4839-ad42-451bed6b2704
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6d680d18c1c0","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-bbfd11b2-86a2-4839-ad42-451bed6b2704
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
Location: /v1/conversations/cnv_08354a10-ab36-4984-8bfb-c48a1086222d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_08354a10-ab36-4984-8bfb-c48a1086222d","subject":"Error contract","status":"open","region":"eu","participants":["qa-67b4fa65df5e","qa-6d680d18c1c0"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:59.525144879Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-3e1ab613-5bdb-4667-827e-84437884ff92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e1ab613-5bdb-4667-827e-84437884ff92
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 19 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3e1ab613-5bdb-4667-827e-84437884ff92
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
Content-Length: 258

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations","correlationId":"qa-3e1ab613-5bdb-4667-827e-84437884ff92"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a3528d12-d29d-4712-8882-2a6585478b15

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3528d12-d29d-4712-8882-2a6585478b15
Content-Type: application/json

--- request body ---
{"handle":"qa-6d680d18c1c0","password":"****"}

--- response: 200 in 46 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3528d12-d29d-4712-8882-2a6585478b15
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 405
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6106227f-2765-4483-a69f-b0671613abc5"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-fbb601c3-0367-4e88-8568-fff8e64f7f9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbb601c3-0367-4e88-8568-fff8e64f7f9b
Content-Type: application/json

--- response: 204 in 30 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-fbb601c3-0367-4e88-8568-fff8e64f7f9b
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
correlation: qa-7a72db87-583f-4bb3-a111-61fb819f62b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7a72db87-583f-4bb3-a111-61fb819f62b8
Content-Type: application/json

--- request body ---
{"handle":"qa-6d680d18c1c0","password":"****"}

--- response: 401 in 35 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7a72db87-583f-4bb3-a111-61fb819f62b8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 400
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7a72db87-583f-4bb3-a111-61fb819f62b8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-11e57511-bc5b-4f8e-aa64-760dd2903d5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11e57511-bc5b-4f8e-aa64-760dd2903d5e
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: text/plain
X-Correlation-Id: qa-11e57511-bc5b-4f8e-aa64-760dd2903d5e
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
correlation: qa-107eef96-ced8-43fa-a99d-9ae46d357ba0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-107eef96-ced8-43fa-a99d-9ae46d357ba0
Content-Type: application/json

--- request body ---
{"handle":"qa-67b4fa65df5e","password":"****"}

--- response: 401 in 19 ms ---
Date: Thu, 17 Dec 2026 08:35:59 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-107eef96-ced8-43fa-a99d-9ae46d357ba0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 393
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-107eef96-ced8-43fa-a99d-9ae46d357ba0"}
```
