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
| 1 | `POST /v1/accounts` | 201 | 32 | `qa-73d626b1-e5b5-473c-9b8e-c6b79c166c2a` |
| 2 | `POST /v1/accounts` | 201 | 65 | `qa-89c65d88-5df2-4ec0-984f-09454456e9d1` |
| 3 | `POST /v1/auth/token` | 200 | 56 | `qa-f190c1c0-a298-4fb6-b2af-c4de8ac6f313` |
| 4 | `POST /v1/conversations` | 201 | 26 | `qa-74d1df8f-e6d7-4d4c-99bd-d55cfdba3229` |
| 5 | `POST /v1/accounts` | 400 | 19 | `qa-73a934e6-716e-4527-b393-f1bbfef57490` |
| 6 | `POST /v1/auth/token` | 200 | 61 | `qa-18575077-16b3-4532-a9e7-b38d6e757839` |
| 7 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-560926b7-e5c2-435f-8396-e32cce9cf470` |
| 8 | `POST /v1/auth/token` | 401 | 31 | `qa-bada4a30-9ccb-4b3c-896e-99188fca05cb` |
| 9 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-8e80c4ef-3224-424c-98ac-d832d52899b6` |
| 10 | `POST /v1/auth/token` | 401 | 30 | `qa-babc24b2-30c9-480d-8b9c-ea97ec63d246` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-73d626b1-e5b5-473c-9b8e-c6b79c166c2a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73d626b1-e5b5-473c-9b8e-c6b79c166c2a
Content-Type: application/json

--- request body ---
{"handle":"qa-21cc3902f11f","displayName":"QA 21cc3902f11f","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-73d626b1-e5b5-473c-9b8e-c6b79c166c2a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 9
Location: /v1/accounts/qa-21cc3902f11f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_124d054d-97b6-478e-b94d-41cc0aabf412","handle":"qa-21cc3902f11f","displayName":"QA 21cc3902f11f","region":"eu","role":"user","createdAt":"2026-12-10T16:58:19.647758041Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-89c65d88-5df2-4ec0-984f-09454456e9d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89c65d88-5df2-4ec0-984f-09454456e9d1
Content-Type: application/json

--- request body ---
{"handle":"qa-1b9175082c72","displayName":"QA 1b9175082c72","password":"****","region":"eu"}

--- response: 201 in 65 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-89c65d88-5df2-4ec0-984f-09454456e9d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 9
Location: /v1/accounts/qa-1b9175082c72
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c6c057a8-563f-4df9-ac35-024796e2af28","handle":"qa-1b9175082c72","displayName":"QA 1b9175082c72","region":"eu","role":"user","createdAt":"2026-12-10T16:58:19.742828332Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f190c1c0-a298-4fb6-b2af-c4de8ac6f313

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f190c1c0-a298-4fb6-b2af-c4de8ac6f313
Content-Type: application/json

--- request body ---
{"handle":"qa-21cc3902f11f","password":"****"}

--- response: 200 in 56 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-f190c1c0-a298-4fb6-b2af-c4de8ac6f313
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 550
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_124d054d-97b6-478e-b94d-41cc0aabf412"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-74d1df8f-e6d7-4d4c-99bd-d55cfdba3229

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74d1df8f-e6d7-4d4c-99bd-d55cfdba3229
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1b9175082c72","subject":"Error contract","message":"Hi"}

--- response: 201 in 26 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-74d1df8f-e6d7-4d4c-99bd-d55cfdba3229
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
Location: /v1/conversations/cnv_530bc4d4-c5d0-4846-bde3-92a533d360d4
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_530bc4d4-c5d0-4846-bde3-92a533d360d4","subject":"Error contract","status":"open","region":"eu","participants":["qa-21cc3902f11f","qa-1b9175082c72"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:19.892639668Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-73a934e6-716e-4527-b393-f1bbfef57490

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73a934e6-716e-4527-b393-f1bbfef57490
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 19 ms ---
Date: Thu, 10 Dec 2026 16:58:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-73a934e6-716e-4527-b393-f1bbfef57490
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 536
RateLimit-Reset: 9
Content-Length: 253

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-73a934e6-716e-4527-b393-f1bbfef57490"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-18575077-16b3-4532-a9e7-b38d6e757839

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-18575077-16b3-4532-a9e7-b38d6e757839
Content-Type: application/json

--- request body ---
{"handle":"qa-1b9175082c72","password":"****"}

--- response: 200 in 61 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-18575077-16b3-4532-a9e7-b38d6e757839
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 515
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c6c057a8-563f-4df9-ac35-024796e2af28"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-560926b7-e5c2-435f-8396-e32cce9cf470

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-560926b7-e5c2-435f-8396-e32cce9cf470
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-560926b7-e5c2-435f-8396-e32cce9cf470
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
correlation: qa-bada4a30-9ccb-4b3c-896e-99188fca05cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bada4a30-9ccb-4b3c-896e-99188fca05cb
Content-Type: application/json

--- request body ---
{"handle":"qa-1b9175082c72","password":"****"}

--- response: 401 in 31 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bada4a30-9ccb-4b3c-896e-99188fca05cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 499
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bada4a30-9ccb-4b3c-896e-99188fca05cb"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8e80c4ef-3224-424c-98ac-d832d52899b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e80c4ef-3224-424c-98ac-d832d52899b6
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8e80c4ef-3224-424c-98ac-d832d52899b6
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
correlation: qa-babc24b2-30c9-480d-8b9c-ea97ec63d246

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-babc24b2-30c9-480d-8b9c-ea97ec63d246
Content-Type: application/json

--- request body ---
{"handle":"qa-21cc3902f11f","password":"****"}

--- response: 401 in 30 ms ---
Date: Thu, 10 Dec 2026 16:58:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-babc24b2-30c9-480d-8b9c-ea97ec63d246
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 480
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-babc24b2-30c9-480d-8b9c-ea97ec63d246"}
```
