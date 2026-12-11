# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[5]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 76 | `qa-0c345d4e-5623-434f-a62f-4d08fdd493a4` |
| 2 | `POST /v1/accounts` | 201 | 37 | `qa-73c3b64c-4031-4b76-96ee-f901c9fe8d4d` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-bb583c5d-f63a-4f33-8542-d2333f677edd` |
| 4 | `POST /v1/conversations` | 201 | 13 | `qa-83361705-54d4-4bd9-92e1-d629441aaba1` |
| 5 | `POST /v1/accounts` | 422 | 38 | `qa-c2346c7b-ad91-42ed-a82c-1aa4c0ef9cb0` |
| 6 | `POST /v1/auth/token` | 200 | 18 | `qa-b4c77a68-1cf9-4aca-b9fe-7858ff12dcdf` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-4f6055cf-21e7-45af-aed7-cce886d1c973` |
| 8 | `POST /v1/auth/token` | 401 | 4 | `qa-092dabeb-43a4-4239-927c-1ebf19109e1e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-8b3f06ef-b953-4ef0-9f5d-9263f2285f91` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-4c27347f-00dd-4262-89de-2bacc323f5d1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0c345d4e-5623-434f-a62f-4d08fdd493a4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0c345d4e-5623-434f-a62f-4d08fdd493a4
Content-Type: application/json

--- request body ---
{"handle":"qa-ddb55fdbc4be","displayName":"QA ddb55fdbc4be","password":"****","region":"eu"}

--- response: 201 in 76 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-0c345d4e-5623-434f-a62f-4d08fdd493a4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 482
RateLimit-Reset: 8
Location: /v1/accounts/qa-ddb55fdbc4be
X-Served-Region: eu
Content-Length: 181

{"id":"acc_73fd8950-2728-4eb2-b780-5ccc6220a129","handle":"qa-ddb55fdbc4be","displayName":"QA ddb55fdbc4be","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.263237518Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-73c3b64c-4031-4b76-96ee-f901c9fe8d4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73c3b64c-4031-4b76-96ee-f901c9fe8d4d
Content-Type: application/json

--- request body ---
{"handle":"qa-b8dddc229fa5","displayName":"QA b8dddc229fa5","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-73c3b64c-4031-4b76-96ee-f901c9fe8d4d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 473
RateLimit-Reset: 8
Location: /v1/accounts/qa-b8dddc229fa5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c98b7b10-130c-4909-823d-21b71339bd7a","handle":"qa-b8dddc229fa5","displayName":"QA b8dddc229fa5","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.379857360Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-bb583c5d-f63a-4f33-8542-d2333f677edd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb583c5d-f63a-4f33-8542-d2333f677edd
Content-Type: application/json

--- request body ---
{"handle":"qa-ddb55fdbc4be","password":"****"}

--- response: 200 in 35 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-bb583c5d-f63a-4f33-8542-d2333f677edd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 461
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_73fd8950-2728-4eb2-b780-5ccc6220a129"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-83361705-54d4-4bd9-92e1-d629441aaba1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83361705-54d4-4bd9-92e1-d629441aaba1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b8dddc229fa5","subject":"Error contract","message":"Hi"}

--- response: 201 in 13 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-83361705-54d4-4bd9-92e1-d629441aaba1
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
Location: /v1/conversations/cnv_dea9ac41-c9a4-49aa-927a-b091e8166c37
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_dea9ac41-c9a4-49aa-927a-b091e8166c37","subject":"Error contract","status":"open","region":"eu","participants":["qa-ddb55fdbc4be","qa-b8dddc229fa5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:19.467870995Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-c2346c7b-ad91-42ed-a82c-1aa4c0ef9cb0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2346c7b-ad91-42ed-a82c-1aa4c0ef9cb0
Content-Type: application/json

--- request body ---
{"handle":"ab","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 38 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c2346c7b-ad91-42ed-a82c-1aa4c0ef9cb0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 448
RateLimit-Reset: 8
Content-Length: 338

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-c2346c7b-ad91-42ed-a82c-1aa4c0ef9cb0","errors":[{"field":"handle","message":"3-30 characters: a-z, 0-9 and '-', not starting with '-'"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b4c77a68-1cf9-4aca-b9fe-7858ff12dcdf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4c77a68-1cf9-4aca-b9fe-7858ff12dcdf
Content-Type: application/json

--- request body ---
{"handle":"qa-b8dddc229fa5","password":"****"}

--- response: 200 in 18 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4c77a68-1cf9-4aca-b9fe-7858ff12dcdf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 437
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c98b7b10-130c-4909-823d-21b71339bd7a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4f6055cf-21e7-45af-aed7-cce886d1c973

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4f6055cf-21e7-45af-aed7-cce886d1c973
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4f6055cf-21e7-45af-aed7-cce886d1c973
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
correlation: qa-092dabeb-43a4-4239-927c-1ebf19109e1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-092dabeb-43a4-4239-927c-1ebf19109e1e
Content-Type: application/json

--- request body ---
{"handle":"qa-b8dddc229fa5","password":"****"}

--- response: 401 in 4 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-092dabeb-43a4-4239-927c-1ebf19109e1e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 434
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-092dabeb-43a4-4239-927c-1ebf19109e1e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8b3f06ef-b953-4ef0-9f5d-9263f2285f91

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8b3f06ef-b953-4ef0-9f5d-9263f2285f91
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8b3f06ef-b953-4ef0-9f5d-9263f2285f91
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
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-4c27347f-00dd-4262-89de-2bacc323f5d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c27347f-00dd-4262-89de-2bacc323f5d1
Content-Type: application/json

--- request body ---
{"handle":"qa-ddb55fdbc4be","password":"****"}

--- response: 401 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4c27347f-00dd-4262-89de-2bacc323f5d1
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4c27347f-00dd-4262-89de-2bacc323f5d1"}
```
