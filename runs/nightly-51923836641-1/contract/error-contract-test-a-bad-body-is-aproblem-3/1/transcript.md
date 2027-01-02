# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[3]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 506 | `qa-2df1df23-9d97-4880-9c6d-bbea9b4ed139` |
| 2 | `POST /v1/accounts` | 201 | 45 | `qa-629a559a-9add-4c13-897d-c570e4f94293` |
| 3 | `POST /v1/auth/token` | 200 | 54 | `qa-9f0e6e9b-a59a-4583-aad4-4a678c046985` |
| 4 | `POST /v1/conversations` | 201 | 78 | `qa-5f26931e-32ef-43bf-82ab-695bf52f45de` |
| 5 | `POST /v1/accounts` | 400 | 51 | `qa-7eb3d955-797f-490c-943a-2f23a2670a23` |
| 6 | `POST /v1/auth/token` | 200 | 53 | `qa-6436772f-d504-4dfc-b742-3f6d7bcfb3f8` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-7fed6cc4-734e-4197-b690-600e98545484` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-81b2b203-191d-473e-bf44-5b7b6bacd58e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-d1761dd9-16b7-48a1-8e09-704ead92f005` |
| 10 | `POST /v1/auth/token` | 401 | 35 | `qa-6cad9e9b-6c7e-4e8d-9aaf-82d12210c1b4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2df1df23-9d97-4880-9c6d-bbea9b4ed139

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2df1df23-9d97-4880-9c6d-bbea9b4ed139
Content-Type: application/json

--- request body ---
{"handle":"qa-09876afa8d8d","displayName":"QA 09876afa8d8d","password":"****","region":"eu"}

--- response: 201 in 506 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-2df1df23-9d97-4880-9c6d-bbea9b4ed139
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Location: /v1/accounts/qa-09876afa8d8d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_63231162-f253-4186-8c3f-5ab5cdcd759b","handle":"qa-09876afa8d8d","displayName":"QA 09876afa8d8d","region":"eu","role":"user","createdAt":"2026-12-26T08:47:52.695727361Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-629a559a-9add-4c13-897d-c570e4f94293

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-629a559a-9add-4c13-897d-c570e4f94293
Content-Type: application/json

--- request body ---
{"handle":"qa-0573e3513e9c","displayName":"QA 0573e3513e9c","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-629a559a-9add-4c13-897d-c570e4f94293
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 582
RateLimit-Reset: 10
Location: /v1/accounts/qa-0573e3513e9c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9308fc79-3535-4374-b234-5c634c880028","handle":"qa-0573e3513e9c","displayName":"QA 0573e3513e9c","region":"eu","role":"user","createdAt":"2026-12-26T08:47:53.192230106Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9f0e6e9b-a59a-4583-aad4-4a678c046985

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9f0e6e9b-a59a-4583-aad4-4a678c046985
Content-Type: application/json

--- request body ---
{"handle":"qa-09876afa8d8d","password":"****"}

--- response: 200 in 54 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-9f0e6e9b-a59a-4583-aad4-4a678c046985
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_63231162-f253-4186-8c3f-5ab5cdcd759b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-5f26931e-32ef-43bf-82ab-695bf52f45de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f26931e-32ef-43bf-82ab-695bf52f45de
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0573e3513e9c","subject":"Error contract","message":"Hi"}

--- response: 201 in 78 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f26931e-32ef-43bf-82ab-695bf52f45de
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
Location: /v1/conversations/cnv_c042878c-e836-46a0-868f-64139500592c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c042878c-e836-46a0-868f-64139500592c","subject":"Error contract","status":"open","region":"eu","participants":["qa-09876afa8d8d","qa-0573e3513e9c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:53.474162091Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-7eb3d955-797f-490c-943a-2f23a2670a23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7eb3d955-797f-490c-943a-2f23a2670a23
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 51 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7eb3d955-797f-490c-943a-2f23a2670a23
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 552
RateLimit-Reset: 10
Content-Length: 253

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-7eb3d955-797f-490c-943a-2f23a2670a23"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6436772f-d504-4dfc-b742-3f6d7bcfb3f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6436772f-d504-4dfc-b742-3f6d7bcfb3f8
Content-Type: application/json

--- request body ---
{"handle":"qa-0573e3513e9c","password":"****"}

--- response: 200 in 53 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-6436772f-d504-4dfc-b742-3f6d7bcfb3f8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 542
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9308fc79-3535-4374-b234-5c634c880028"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7fed6cc4-734e-4197-b690-600e98545484

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7fed6cc4-734e-4197-b690-600e98545484
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7fed6cc4-734e-4197-b690-600e98545484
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
correlation: qa-81b2b203-191d-473e-bf44-5b7b6bacd58e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-81b2b203-191d-473e-bf44-5b7b6bacd58e
Content-Type: application/json

--- request body ---
{"handle":"qa-0573e3513e9c","password":"****"}

--- response: 401 in 17 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-81b2b203-191d-473e-bf44-5b7b6bacd58e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 523
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-81b2b203-191d-473e-bf44-5b7b6bacd58e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d1761dd9-16b7-48a1-8e09-704ead92f005

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1761dd9-16b7-48a1-8e09-704ead92f005
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d1761dd9-16b7-48a1-8e09-704ead92f005
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 58
RateLimit-Reset: 9
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-6cad9e9b-6c7e-4e8d-9aaf-82d12210c1b4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6cad9e9b-6c7e-4e8d-9aaf-82d12210c1b4
Content-Type: application/json

--- request body ---
{"handle":"qa-09876afa8d8d","password":"****"}

--- response: 401 in 35 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6cad9e9b-6c7e-4e8d-9aaf-82d12210c1b4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 517
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6cad9e9b-6c7e-4e8d-9aaf-82d12210c1b4"}
```
