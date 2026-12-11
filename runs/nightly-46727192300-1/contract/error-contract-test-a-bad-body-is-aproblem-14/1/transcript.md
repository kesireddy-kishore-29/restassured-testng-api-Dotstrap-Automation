# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations/{id}/messages, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[14]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 49 | `qa-5a77b41b-a9c1-43b4-9c5e-df31ec0899b0` |
| 2 | `POST /v1/accounts` | 201 | 44 | `qa-1a4bf614-1c26-4080-8e45-f8958f265b89` |
| 3 | `POST /v1/auth/token` | 200 | 36 | `qa-b235380d-8720-4e68-902c-f63f0f503712` |
| 4 | `POST /v1/conversations` | 201 | 5 | `qa-6fe3b7cc-8ead-44bd-a9c0-e44357143cf5` |
| 5 | `POST /v1/conversations/{id}/messages` | 422 | 5 | `qa-bb04a5ac-a262-4661-8c32-9ad09bfb698c` |
| 6 | `POST /v1/auth/token` | 200 | 26 | `qa-fc10a08e-0973-49bd-a01c-ddec4ee3247c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-46918d4d-91ff-4ab0-8028-c1376ac5f30c` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-d1c362c6-a893-4d93-be27-ff1470f70c17` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-3154b619-2de0-4465-b0ec-a96552fd6073` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-e0a85217-cf42-4324-95a4-cf758684cf53` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5a77b41b-a9c1-43b4-9c5e-df31ec0899b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a77b41b-a9c1-43b4-9c5e-df31ec0899b0
Content-Type: application/json

--- request body ---
{"handle":"qa-d2784d03aeb4","displayName":"QA d2784d03aeb4","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-5a77b41b-a9c1-43b4-9c5e-df31ec0899b0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 352
RateLimit-Reset: 6
Location: /v1/accounts/qa-d2784d03aeb4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5a09a9df-4aa7-44f2-81aa-7e6d07d2e804","handle":"qa-d2784d03aeb4","displayName":"QA d2784d03aeb4","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.158617705Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-1a4bf614-1c26-4080-8e45-f8958f265b89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a4bf614-1c26-4080-8e45-f8958f265b89
Content-Type: application/json

--- request body ---
{"handle":"qa-d70607d47022","displayName":"QA d70607d47022","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-1a4bf614-1c26-4080-8e45-f8958f265b89
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 346
RateLimit-Reset: 6
Location: /v1/accounts/qa-d70607d47022
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9bb50fc1-3b00-48fc-9ff4-1829b040436a","handle":"qa-d70607d47022","displayName":"QA d70607d47022","region":"eu","role":"user","createdAt":"2026-12-01T19:31:43.250973948Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b235380d-8720-4e68-902c-f63f0f503712

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b235380d-8720-4e68-902c-f63f0f503712
Content-Type: application/json

--- request body ---
{"handle":"qa-d2784d03aeb4","password":"****"}

--- response: 200 in 36 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-b235380d-8720-4e68-902c-f63f0f503712
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 339
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5a09a9df-4aa7-44f2-81aa-7e6d07d2e804"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6fe3b7cc-8ead-44bd-a9c0-e44357143cf5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6fe3b7cc-8ead-44bd-a9c0-e44357143cf5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d70607d47022","subject":"Error contract","message":"Hi"}

--- response: 201 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-6fe3b7cc-8ead-44bd-a9c0-e44357143cf5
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
Location: /v1/conversations/cnv_13de3fa2-8444-44bc-ba0c-62a9e6968c16
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_13de3fa2-8444-44bc-ba0c-62a9e6968c16","subject":"Error contract","status":"open","region":"eu","participants":["qa-d2784d03aeb4","qa-d70607d47022"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:43.319079937Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_13de3fa2-8444-44bc-ba0c-62a9e6968c16/messages
correlation: qa-bb04a5ac-a262-4661-8c32-9ad09bfb698c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb04a5ac-a262-4661-8c32-9ad09bfb698c
Content-Type: application/json

--- request body ---
{"body":" "}

--- response: 422 in 5 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bb04a5ac-a262-4661-8c32-9ad09bfb698c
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
Content-Length: 363

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations/cnv_13de3fa2-8444-44bc-ba0c-62a9e6968c16/messages","correlationId":"qa-bb04a5ac-a262-4661-8c32-9ad09bfb698c","errors":[{"field":"body","message":"1-2000 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fc10a08e-0973-49bd-a01c-ddec4ee3247c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc10a08e-0973-49bd-a01c-ddec4ee3247c
Content-Type: application/json

--- request body ---
{"handle":"qa-d70607d47022","password":"****"}

--- response: 200 in 26 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/json
X-Correlation-Id: qa-fc10a08e-0973-49bd-a01c-ddec4ee3247c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 330
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9bb50fc1-3b00-48fc-9ff4-1829b040436a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-46918d4d-91ff-4ab0-8028-c1376ac5f30c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46918d4d-91ff-4ab0-8028-c1376ac5f30c
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-46918d4d-91ff-4ab0-8028-c1376ac5f30c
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
correlation: qa-d1c362c6-a893-4d93-be27-ff1470f70c17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1c362c6-a893-4d93-be27-ff1470f70c17
Content-Type: application/json

--- request body ---
{"handle":"qa-d70607d47022","password":"****"}

--- response: 401 in 11 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d1c362c6-a893-4d93-be27-ff1470f70c17
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 322
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d1c362c6-a893-4d93-be27-ff1470f70c17"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3154b619-2de0-4465-b0ec-a96552fd6073

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3154b619-2de0-4465-b0ec-a96552fd6073
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3154b619-2de0-4465-b0ec-a96552fd6073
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
correlation: qa-e0a85217-cf42-4324-95a4-cf758684cf53

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0a85217-cf42-4324-95a4-cf758684cf53
Content-Type: application/json

--- request body ---
{"handle":"qa-d2784d03aeb4","password":"****"}

--- response: 401 in 13 ms ---
Date: Tue, 01 Dec 2026 19:31:43 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e0a85217-cf42-4324-95a4-cf758684cf53
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 315
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e0a85217-cf42-4324-95a4-cf758684cf53"}
```
