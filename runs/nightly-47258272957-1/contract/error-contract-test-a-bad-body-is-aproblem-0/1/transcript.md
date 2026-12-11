# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 57 | `qa-85853e10-1986-44e6-81cf-e235b8ffcfbf` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-c6618b1a-58af-42b6-b320-67399209d27b` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-67f1aee3-15f1-4f37-84ab-23d2f6efba93` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-c2c6b7d5-218c-428e-b111-cebd6ebcf258` |
| 5 | `POST /v1/auth/token` | 400 | 66 | `qa-ea9cec7d-5d05-46a1-8d00-c4ab13a29469` |
| 6 | `POST /v1/auth/token` | 200 | 54 | `qa-6f6463aa-39ec-4108-b137-058b8a55b0db` |
| 7 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-f657fb34-62dd-46f2-aa97-9ca9bfccb62b` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-6ae267b6-4e09-474c-9d7f-05a53f9f46f2` |
| 9 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-75a67043-2ef0-4018-a218-37942c971ed5` |
| 10 | `POST /v1/auth/token` | 401 | 36 | `qa-d8292ad1-c789-4f6d-9354-139c9d0dbecc` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-85853e10-1986-44e6-81cf-e235b8ffcfbf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-85853e10-1986-44e6-81cf-e235b8ffcfbf
Content-Type: application/json

--- request body ---
{"handle":"qa-dc3e0985a173","displayName":"QA dc3e0985a173","password":"****","region":"eu"}

--- response: 201 in 57 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-85853e10-1986-44e6-81cf-e235b8ffcfbf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 578
RateLimit-Reset: 9
Location: /v1/accounts/qa-dc3e0985a173
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fbfc7253-721a-404e-b26a-96d992989cbe","handle":"qa-dc3e0985a173","displayName":"QA dc3e0985a173","region":"eu","role":"user","createdAt":"2026-12-04T03:19:52.839003716Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c6618b1a-58af-42b6-b320-67399209d27b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6618b1a-58af-42b6-b320-67399209d27b
Content-Type: application/json

--- request body ---
{"handle":"qa-09db3f324f72","displayName":"QA 09db3f324f72","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6618b1a-58af-42b6-b320-67399209d27b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 567
RateLimit-Reset: 9
Location: /v1/accounts/qa-09db3f324f72
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d8134379-922b-4e07-bee5-93ae208d5e95","handle":"qa-09db3f324f72","displayName":"QA 09db3f324f72","region":"eu","role":"user","createdAt":"2026-12-04T03:19:52.893993090Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-67f1aee3-15f1-4f37-84ab-23d2f6efba93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-67f1aee3-15f1-4f37-84ab-23d2f6efba93
Content-Type: application/json

--- request body ---
{"handle":"qa-dc3e0985a173","password":"****"}

--- response: 200 in 30 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-67f1aee3-15f1-4f37-84ab-23d2f6efba93
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fbfc7253-721a-404e-b26a-96d992989cbe"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-c2c6b7d5-218c-428e-b111-cebd6ebcf258

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2c6b7d5-218c-428e-b111-cebd6ebcf258
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-09db3f324f72","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2c6b7d5-218c-428e-b111-cebd6ebcf258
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
Location: /v1/conversations/cnv_99d1aacc-5b11-413f-9d67-a71b3a2e65d8
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_99d1aacc-5b11-413f-9d67-a71b3a2e65d8","subject":"Error contract","status":"open","region":"eu","participants":["qa-dc3e0985a173","qa-09db3f324f72"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:52.958771433Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-ea9cec7d-5d05-46a1-8d00-c4ab13a29469

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea9cec7d-5d05-46a1-8d00-c4ab13a29469
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 66 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ea9cec7d-5d05-46a1-8d00-c4ab13a29469
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 553
RateLimit-Reset: 9
Content-Length: 255

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/auth/token","correlationId":"qa-ea9cec7d-5d05-46a1-8d00-c4ab13a29469"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6f6463aa-39ec-4108-b137-058b8a55b0db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f6463aa-39ec-4108-b137-058b8a55b0db
Content-Type: application/json

--- request body ---
{"handle":"qa-09db3f324f72","password":"****"}

--- response: 200 in 54 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-6f6463aa-39ec-4108-b137-058b8a55b0db
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 516
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d8134379-922b-4e07-bee5-93ae208d5e95"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f657fb34-62dd-46f2-aa97-9ca9bfccb62b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f657fb34-62dd-46f2-aa97-9ca9bfccb62b
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f657fb34-62dd-46f2-aa97-9ca9bfccb62b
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
correlation: qa-6ae267b6-4e09-474c-9d7f-05a53f9f46f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6ae267b6-4e09-474c-9d7f-05a53f9f46f2
Content-Type: application/json

--- request body ---
{"handle":"qa-09db3f324f72","password":"****"}

--- response: 401 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6ae267b6-4e09-474c-9d7f-05a53f9f46f2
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6ae267b6-4e09-474c-9d7f-05a53f9f46f2"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-75a67043-2ef0-4018-a218-37942c971ed5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75a67043-2ef0-4018-a218-37942c971ed5
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-75a67043-2ef0-4018-a218-37942c971ed5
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
correlation: qa-d8292ad1-c789-4f6d-9354-139c9d0dbecc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8292ad1-c789-4f6d-9354-139c9d0dbecc
Content-Type: application/json

--- request body ---
{"handle":"qa-dc3e0985a173","password":"****"}

--- response: 401 in 36 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d8292ad1-c789-4f6d-9354-139c9d0dbecc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 487
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d8292ad1-c789-4f6d-9354-139c9d0dbecc"}
```
