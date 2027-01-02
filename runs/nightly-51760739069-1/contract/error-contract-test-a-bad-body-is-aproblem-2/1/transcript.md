# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 488 | `qa-bef0f2dd-353a-4775-9f6a-3ec59ce7b276` |
| 2 | `POST /v1/accounts` | 201 | 61 | `qa-1b5657be-80a3-4005-ba15-f906ee33a5bd` |
| 3 | `POST /v1/auth/token` | 200 | 87 | `qa-8b675339-10d7-4ce3-89f3-44f0261374a3` |
| 4 | `POST /v1/conversations` | 201 | 76 | `qa-c34545d0-d3ba-421e-a3c7-709db05c286f` |
| 5 | `POST /v1/auth/token` | 422 | 71 | `qa-6949807a-dc85-4f7e-b23d-819c3bbb7a1c` |
| 6 | `POST /v1/auth/token` | 200 | 52 | `qa-3726e460-7b9c-4c84-8794-a09a3f71e92b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-eac86493-d5b6-496b-8527-6307d2c1d848` |
| 8 | `POST /v1/auth/token` | 401 | 58 | `qa-0491daad-21ac-4725-9fb2-7fc383d0c92f` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-37fa95a0-46e1-4a60-8e90-5d3522b70687` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-68e14b29-e4d9-46e5-b149-66dc484bd16e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-bef0f2dd-353a-4775-9f6a-3ec59ce7b276

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bef0f2dd-353a-4775-9f6a-3ec59ce7b276
Content-Type: application/json

--- request body ---
{"handle":"qa-1194fe83d5fe","displayName":"QA 1194fe83d5fe","password":"****","region":"eu"}

--- response: 201 in 488 ms ---
Date: Fri, 25 Dec 2026 09:11:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-bef0f2dd-353a-4775-9f6a-3ec59ce7b276
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 593
RateLimit-Reset: 10
Location: /v1/accounts/qa-1194fe83d5fe
X-Served-Region: eu
Content-Length: 181

{"id":"acc_18c091b4-b298-4d68-b17a-3463cc6cbeca","handle":"qa-1194fe83d5fe","displayName":"QA 1194fe83d5fe","region":"eu","role":"user","createdAt":"2026-12-25T09:11:11.458026917Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1b5657be-80a3-4005-ba15-f906ee33a5bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b5657be-80a3-4005-ba15-f906ee33a5bd
Content-Type: application/json

--- request body ---
{"handle":"qa-dc2dafc58846","displayName":"QA dc2dafc58846","password":"****","region":"eu"}

--- response: 201 in 61 ms ---
Date: Fri, 25 Dec 2026 09:11:11 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b5657be-80a3-4005-ba15-f906ee33a5bd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Location: /v1/accounts/qa-dc2dafc58846
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3e7f59a6-da8f-42e0-bb35-d7e193b0bed0","handle":"qa-dc2dafc58846","displayName":"QA dc2dafc58846","region":"eu","role":"user","createdAt":"2026-12-25T09:11:11.938923101Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8b675339-10d7-4ce3-89f3-44f0261374a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b675339-10d7-4ce3-89f3-44f0261374a3
Content-Type: application/json

--- request body ---
{"handle":"qa-1194fe83d5fe","password":"****"}

--- response: 200 in 87 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-8b675339-10d7-4ce3-89f3-44f0261374a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_18c091b4-b298-4d68-b17a-3463cc6cbeca"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c34545d0-d3ba-421e-a3c7-709db05c286f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c34545d0-d3ba-421e-a3c7-709db05c286f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-dc2dafc58846","subject":"Error contract","message":"Hi"}

--- response: 201 in 76 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/json
X-Correlation-Id: qa-c34545d0-d3ba-421e-a3c7-709db05c286f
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
Location: /v1/conversations/cnv_72e03c92-7950-4010-b35c-70024747419e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_72e03c92-7950-4010-b35c-70024747419e","subject":"Error contract","status":"open","region":"eu","participants":["qa-1194fe83d5fe","qa-dc2dafc58846"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-25T09:11:12.186576036Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-6949807a-dc85-4f7e-b23d-819c3bbb7a1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6949807a-dc85-4f7e-b23d-819c3bbb7a1c
Content-Type: application/json

--- request body ---
{"handle":"qa-1194fe83d5fe","password":"****","ttlSeconds":0}

--- response: 422 in 71 ms ---
Date: Fri, 25 Dec 2026 09:11:12 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6949807a-dc85-4f7e-b23d-819c3bbb7a1c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 551
RateLimit-Reset: 10
Content-Length: 294

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/auth/token","correlationId":"qa-6949807a-dc85-4f7e-b23d-819c3bbb7a1c","errors":[{"field":"ttlSeconds","message":"1-3600"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3726e460-7b9c-4c84-8794-a09a3f71e92b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3726e460-7b9c-4c84-8794-a09a3f71e92b
Content-Type: application/json

--- request body ---
{"handle":"qa-dc2dafc58846","password":"****"}

--- response: 200 in 52 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/json
X-Correlation-Id: qa-3726e460-7b9c-4c84-8794-a09a3f71e92b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 530
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3e7f59a6-da8f-42e0-bb35-d7e193b0bed0"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-eac86493-d5b6-496b-8527-6307d2c1d848

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eac86493-d5b6-496b-8527-6307d2c1d848
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-eac86493-d5b6-496b-8527-6307d2c1d848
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
correlation: qa-0491daad-21ac-4725-9fb2-7fc383d0c92f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0491daad-21ac-4725-9fb2-7fc383d0c92f
Content-Type: application/json

--- request body ---
{"handle":"qa-dc2dafc58846","password":"****"}

--- response: 401 in 58 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0491daad-21ac-4725-9fb2-7fc383d0c92f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 517
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0491daad-21ac-4725-9fb2-7fc383d0c92f"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-37fa95a0-46e1-4a60-8e90-5d3522b70687

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-37fa95a0-46e1-4a60-8e90-5d3522b70687
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: text/plain
X-Correlation-Id: qa-37fa95a0-46e1-4a60-8e90-5d3522b70687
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
correlation: qa-68e14b29-e4d9-46e5-b149-66dc484bd16e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-68e14b29-e4d9-46e5-b149-66dc484bd16e
Content-Type: application/json

--- request body ---
{"handle":"qa-1194fe83d5fe","password":"****"}

--- response: 401 in 17 ms ---
Date: Fri, 25 Dec 2026 09:11:13 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-68e14b29-e4d9-46e5-b149-66dc484bd16e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 509
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-68e14b29-e4d9-46e5-b149-66dc484bd16e"}
```
