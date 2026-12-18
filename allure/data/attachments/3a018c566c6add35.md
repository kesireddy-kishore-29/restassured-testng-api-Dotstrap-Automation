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
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-0545dd7b-d433-4b98-bb09-d58830b9a59d` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-429add50-25d5-40ad-af6e-957bc748b743` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-f7215127-f542-45f6-9a4f-64a6fd15fd3d` |
| 4 | `POST /v1/conversations` | 201 | 14 | `qa-74386bc1-ca58-4de8-8b60-d42d595b7d93` |
| 5 | `PATCH /v1/accounts/me` | 400 | 22 | `qa-eda65635-f529-415c-ac9f-5aba0013518d` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-dbcc39d9-d3a5-4815-a1b4-f12750a1211b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-1e29534d-3b73-4b5f-bb27-9c1ff6202048` |
| 8 | `POST /v1/auth/token` | 401 | 7 | `qa-b6a0b151-ae43-4d70-98e1-b8d2b20b8926` |
| 9 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-9344e25a-f2bd-4b9c-95b6-d226c9734d19` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-c8a7c3d8-0c21-44ad-bbcf-c9cfeb54fba3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0545dd7b-d433-4b98-bb09-d58830b9a59d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0545dd7b-d433-4b98-bb09-d58830b9a59d
Content-Type: application/json

--- request body ---
{"handle":"qa-2c04a4908170","displayName":"QA 2c04a4908170","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-0545dd7b-d433-4b98-bb09-d58830b9a59d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 508
RateLimit-Reset: 9
Location: /v1/accounts/qa-2c04a4908170
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8fd5d0f7-e5c1-43fd-affd-a6eed28fa3b9","handle":"qa-2c04a4908170","displayName":"QA 2c04a4908170","region":"eu","role":"user","createdAt":"2026-12-18T08:28:18.626301563Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-429add50-25d5-40ad-af6e-957bc748b743

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-429add50-25d5-40ad-af6e-957bc748b743
Content-Type: application/json

--- request body ---
{"handle":"qa-db981e346bf9","displayName":"QA db981e346bf9","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-429add50-25d5-40ad-af6e-957bc748b743
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 494
RateLimit-Reset: 9
Location: /v1/accounts/qa-db981e346bf9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_961b9d42-c144-4c9a-85d9-e195ac09aa61","handle":"qa-db981e346bf9","displayName":"QA db981e346bf9","region":"eu","role":"user","createdAt":"2026-12-18T08:28:18.672063548Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f7215127-f542-45f6-9a4f-64a6fd15fd3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7215127-f542-45f6-9a4f-64a6fd15fd3d
Content-Type: application/json

--- request body ---
{"handle":"qa-2c04a4908170","password":"****"}

--- response: 200 in 28 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-f7215127-f542-45f6-9a4f-64a6fd15fd3d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 486
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8fd5d0f7-e5c1-43fd-affd-a6eed28fa3b9"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-74386bc1-ca58-4de8-8b60-d42d595b7d93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74386bc1-ca58-4de8-8b60-d42d595b7d93
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-db981e346bf9","subject":"Error contract","message":"Hi"}

--- response: 201 in 14 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-74386bc1-ca58-4de8-8b60-d42d595b7d93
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
Location: /v1/conversations/cnv_c39b1d9d-f1ae-4fbb-be5c-b0db7a49c448
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c39b1d9d-f1ae-4fbb-be5c-b0db7a49c448","subject":"Error contract","status":"open","region":"eu","participants":["qa-2c04a4908170","qa-db981e346bf9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:18.774932083Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-eda65635-f529-415c-ac9f-5aba0013518d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eda65635-f529-415c-ac9f-5aba0013518d
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 22 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-eda65635-f529-415c-ac9f-5aba0013518d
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts/me","correlationId":"qa-eda65635-f529-415c-ac9f-5aba0013518d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-dbcc39d9-d3a5-4815-a1b4-f12750a1211b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dbcc39d9-d3a5-4815-a1b4-f12750a1211b
Content-Type: application/json

--- request body ---
{"handle":"qa-db981e346bf9","password":"****"}

--- response: 200 in 31 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-dbcc39d9-d3a5-4815-a1b4-f12750a1211b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 454
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_961b9d42-c144-4c9a-85d9-e195ac09aa61"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1e29534d-3b73-4b5f-bb27-9c1ff6202048

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1e29534d-3b73-4b5f-bb27-9c1ff6202048
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1e29534d-3b73-4b5f-bb27-9c1ff6202048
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
correlation: qa-b6a0b151-ae43-4d70-98e1-b8d2b20b8926

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6a0b151-ae43-4d70-98e1-b8d2b20b8926
Content-Type: application/json

--- request body ---
{"handle":"qa-db981e346bf9","password":"****"}

--- response: 401 in 7 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b6a0b151-ae43-4d70-98e1-b8d2b20b8926
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 445
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b6a0b151-ae43-4d70-98e1-b8d2b20b8926"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9344e25a-f2bd-4b9c-95b6-d226c9734d19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9344e25a-f2bd-4b9c-95b6-d226c9734d19
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9344e25a-f2bd-4b9c-95b6-d226c9734d19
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
correlation: qa-c8a7c3d8-0c21-44ad-bbcf-c9cfeb54fba3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c8a7c3d8-0c21-44ad-bbcf-c9cfeb54fba3
Content-Type: application/json

--- request body ---
{"handle":"qa-2c04a4908170","password":"****"}

--- response: 401 in 18 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c8a7c3d8-0c21-44ad-bbcf-c9cfeb54fba3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 441
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c8a7c3d8-0c21-44ad-bbcf-c9cfeb54fba3"}
```
