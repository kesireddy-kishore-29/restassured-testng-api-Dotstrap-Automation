# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[10]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 49 | `qa-67f97c84-362c-4952-82b5-2335304646e6` |
| 2 | `POST /v1/accounts` | 201 | 18 | `qa-82e7064f-bb51-4b42-816a-64083d50cbb8` |
| 3 | `POST /v1/auth/token` | 200 | 26 | `qa-5adad8ea-9ec0-4983-8e5b-4b5de5827695` |
| 4 | `POST /v1/conversations` | 201 | 5 | `qa-11b9205b-3a1e-408e-b0de-7bc0439dfca4` |
| 5 | `POST /v1/conversations` | 415 | 3 | `qa-39c936d9-d534-48d4-8af8-c88d120851d7` |
| 6 | `POST /v1/auth/token` | 200 | 26 | `qa-39a93f47-0e64-4a86-ab22-48e28506ebcb` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-98f3a099-d60e-428f-be3a-500b1fc5bb52` |
| 8 | `POST /v1/auth/token` | 401 | 36 | `qa-dd64b416-407c-451c-b18d-3868000ebea6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-31f98e73-c858-4b9d-b90a-92cc8f3c549e` |
| 10 | `POST /v1/auth/token` | 401 | 24 | `qa-961849cc-ba01-4b5a-8a63-916849e2f204` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-67f97c84-362c-4952-82b5-2335304646e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67f97c84-362c-4952-82b5-2335304646e6
Content-Type: application/json

--- request body ---
{"handle":"qa-97671877280e","displayName":"QA 97671877280e","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-67f97c84-362c-4952-82b5-2335304646e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 418
RateLimit-Reset: 8
Location: /v1/accounts/qa-97671877280e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_901cd33a-fd69-4cde-8f8b-0899f60c1ca9","handle":"qa-97671877280e","displayName":"QA 97671877280e","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.218885403Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-82e7064f-bb51-4b42-816a-64083d50cbb8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82e7064f-bb51-4b42-816a-64083d50cbb8
Content-Type: application/json

--- request body ---
{"handle":"qa-97aada8c7421","displayName":"QA 97aada8c7421","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-82e7064f-bb51-4b42-816a-64083d50cbb8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 414
RateLimit-Reset: 8
Location: /v1/accounts/qa-97aada8c7421
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e313b50f-074b-448e-acdf-e96fb4b46fd1","handle":"qa-97aada8c7421","displayName":"QA 97aada8c7421","region":"eu","role":"user","createdAt":"2026-12-18T08:28:19.267407749Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5adad8ea-9ec0-4983-8e5b-4b5de5827695

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5adad8ea-9ec0-4983-8e5b-4b5de5827695
Content-Type: application/json

--- request body ---
{"handle":"qa-97671877280e","password":"****"}

--- response: 200 in 26 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-5adad8ea-9ec0-4983-8e5b-4b5de5827695
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 410
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_901cd33a-fd69-4cde-8f8b-0899f60c1ca9"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-11b9205b-3a1e-408e-b0de-7bc0439dfca4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-11b9205b-3a1e-408e-b0de-7bc0439dfca4
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-97aada8c7421","subject":"Error contract","message":"Hi"}

--- response: 201 in 5 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-11b9205b-3a1e-408e-b0de-7bc0439dfca4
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
Location: /v1/conversations/cnv_bd7dc433-ffa8-456f-8589-f7a6ba3d64e5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_bd7dc433-ffa8-456f-8589-f7a6ba3d64e5","subject":"Error contract","status":"open","region":"eu","participants":["qa-97671877280e","qa-97aada8c7421"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:19.320621214Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-39c936d9-d534-48d4-8af8-c88d120851d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39c936d9-d534-48d4-8af8-c88d120851d7
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 3 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-39c936d9-d534-48d4-8af8-c88d120851d7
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
Content-Length: 257

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations","correlationId":"qa-39c936d9-d534-48d4-8af8-c88d120851d7"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-39a93f47-0e64-4a86-ab22-48e28506ebcb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39a93f47-0e64-4a86-ab22-48e28506ebcb
Content-Type: application/json

--- request body ---
{"handle":"qa-97aada8c7421","password":"****"}

--- response: 200 in 26 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-39a93f47-0e64-4a86-ab22-48e28506ebcb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 406
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e313b50f-074b-448e-acdf-e96fb4b46fd1"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-98f3a099-d60e-428f-be3a-500b1fc5bb52

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98f3a099-d60e-428f-be3a-500b1fc5bb52
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-98f3a099-d60e-428f-be3a-500b1fc5bb52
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
correlation: qa-dd64b416-407c-451c-b18d-3868000ebea6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dd64b416-407c-451c-b18d-3868000ebea6
Content-Type: application/json

--- request body ---
{"handle":"qa-97aada8c7421","password":"****"}

--- response: 401 in 36 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dd64b416-407c-451c-b18d-3868000ebea6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 400
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-dd64b416-407c-451c-b18d-3868000ebea6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-31f98e73-c858-4b9d-b90a-92cc8f3c549e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31f98e73-c858-4b9d-b90a-92cc8f3c549e
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-31f98e73-c858-4b9d-b90a-92cc8f3c549e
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
correlation: qa-961849cc-ba01-4b5a-8a63-916849e2f204

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-961849cc-ba01-4b5a-8a63-916849e2f204
Content-Type: application/json

--- request body ---
{"handle":"qa-97671877280e","password":"****"}

--- response: 401 in 24 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-961849cc-ba01-4b5a-8a63-916849e2f204
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 391
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-961849cc-ba01-4b5a-8a63-916849e2f204"}
```
