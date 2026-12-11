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
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-03319f5d-a8b2-47ea-b3e1-c3a631c7d633` |
| 2 | `POST /v1/accounts` | 201 | 13 | `qa-bbf67642-ad24-4c67-8b27-1c157b5df1cd` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-72f6ff8d-2d96-43e5-b47a-ddbe63c7a3cf` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-4427f2c8-fa66-43e8-9a3f-891e83fab5c8` |
| 5 | `POST /v1/conversations/{id}/messages` | 422 | 14 | `qa-d06a1910-78a4-463e-8051-96a9eea180c6` |
| 6 | `POST /v1/auth/token` | 200 | 35 | `qa-dc953324-15ab-4a68-998c-cfc12cce9d6b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-5b8d8867-91af-496f-b420-a7d12e9c30f8` |
| 8 | `POST /v1/auth/token` | 401 | 7 | `qa-aacc2d41-49c6-4879-854c-21d524683ec7` |
| 9 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-9b89d649-7f1e-42af-9dce-50a7cb8b5a3d` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-691f08e1-2267-437b-bd31-f6918bca5fe4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-03319f5d-a8b2-47ea-b3e1-c3a631c7d633

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-03319f5d-a8b2-47ea-b3e1-c3a631c7d633
Content-Type: application/json

--- request body ---
{"handle":"qa-3ce349bf56d9","displayName":"QA 3ce349bf56d9","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-03319f5d-a8b2-47ea-b3e1-c3a631c7d633
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 357
RateLimit-Reset: 8
Location: /v1/accounts/qa-3ce349bf56d9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6c7466b3-aa24-4ae0-86a1-032b403d2866","handle":"qa-3ce349bf56d9","displayName":"QA 3ce349bf56d9","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.854891294Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-bbf67642-ad24-4c67-8b27-1c157b5df1cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bbf67642-ad24-4c67-8b27-1c157b5df1cd
Content-Type: application/json

--- request body ---
{"handle":"qa-5cdf18b8dd01","displayName":"QA 5cdf18b8dd01","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-bbf67642-ad24-4c67-8b27-1c157b5df1cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 350
RateLimit-Reset: 8
Location: /v1/accounts/qa-5cdf18b8dd01
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7c145b08-d200-4c78-824a-19b0ff848eec","handle":"qa-5cdf18b8dd01","displayName":"QA 5cdf18b8dd01","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.886510781Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-72f6ff8d-2d96-43e5-b47a-ddbe63c7a3cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72f6ff8d-2d96-43e5-b47a-ddbe63c7a3cf
Content-Type: application/json

--- request body ---
{"handle":"qa-3ce349bf56d9","password":"****"}

--- response: 200 in 22 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-72f6ff8d-2d96-43e5-b47a-ddbe63c7a3cf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 349
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6c7466b3-aa24-4ae0-86a1-032b403d2866"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4427f2c8-fa66-43e8-9a3f-891e83fab5c8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4427f2c8-fa66-43e8-9a3f-891e83fab5c8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5cdf18b8dd01","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-4427f2c8-fa66-43e8-9a3f-891e83fab5c8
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
Location: /v1/conversations/cnv_a0e9eb94-d33e-4f02-97e3-b6519ad81648
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a0e9eb94-d33e-4f02-97e3-b6519ad81648","subject":"Error contract","status":"open","region":"eu","participants":["qa-3ce349bf56d9","qa-5cdf18b8dd01"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:41.930578482Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_a0e9eb94-d33e-4f02-97e3-b6519ad81648/messages
correlation: qa-d06a1910-78a4-463e-8051-96a9eea180c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d06a1910-78a4-463e-8051-96a9eea180c6
Content-Type: application/json

--- request body ---
{"body":" "}

--- response: 422 in 14 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d06a1910-78a4-463e-8051-96a9eea180c6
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations/cnv_a0e9eb94-d33e-4f02-97e3-b6519ad81648/messages","correlationId":"qa-d06a1910-78a4-463e-8051-96a9eea180c6","errors":[{"field":"body","message":"1-2000 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-dc953324-15ab-4a68-998c-cfc12cce9d6b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc953324-15ab-4a68-998c-cfc12cce9d6b
Content-Type: application/json

--- request body ---
{"handle":"qa-5cdf18b8dd01","password":"****"}

--- response: 200 in 35 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-dc953324-15ab-4a68-998c-cfc12cce9d6b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 324
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7c145b08-d200-4c78-824a-19b0ff848eec"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5b8d8867-91af-496f-b420-a7d12e9c30f8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5b8d8867-91af-496f-b420-a7d12e9c30f8
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5b8d8867-91af-496f-b420-a7d12e9c30f8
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
correlation: qa-aacc2d41-49c6-4879-854c-21d524683ec7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aacc2d41-49c6-4879-854c-21d524683ec7
Content-Type: application/json

--- request body ---
{"handle":"qa-5cdf18b8dd01","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-aacc2d41-49c6-4879-854c-21d524683ec7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 320
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-aacc2d41-49c6-4879-854c-21d524683ec7"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9b89d649-7f1e-42af-9dce-50a7cb8b5a3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b89d649-7f1e-42af-9dce-50a7cb8b5a3d
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9b89d649-7f1e-42af-9dce-50a7cb8b5a3d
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
correlation: qa-691f08e1-2267-437b-bd31-f6918bca5fe4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-691f08e1-2267-437b-bd31-f6918bca5fe4
Content-Type: application/json

--- request body ---
{"handle":"qa-3ce349bf56d9","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-691f08e1-2267-437b-bd31-f6918bca5fe4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 314
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-691f08e1-2267-437b-bd31-f6918bca5fe4"}
```
