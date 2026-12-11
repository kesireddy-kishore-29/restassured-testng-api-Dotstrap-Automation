# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[11]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 63 | `qa-3a6e7095-32f1-47a8-9d60-33dc74fc2059` |
| 2 | `POST /v1/accounts` | 201 | 42 | `qa-0d7fb5f6-aa9a-4236-8924-86f67fc3d868` |
| 3 | `POST /v1/auth/token` | 200 | 43 | `qa-f23cb4fc-447a-4a48-b19a-df86112ccba2` |
| 4 | `POST /v1/conversations` | 201 | 15 | `qa-f37e3758-0f5a-40d5-96de-dd32da591e4d` |
| 5 | `POST /v1/conversations` | 422 | 20 | `qa-cd6e9b1d-2c03-4964-a6d7-1a6e2e122632` |
| 6 | `POST /v1/auth/token` | 200 | 24 | `qa-98973e12-f439-4e05-972a-97a5e1a71800` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-5c54c366-31ff-4cdf-b04b-6c318aa7f81e` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-a52434a7-0f1a-4d5f-a39b-3188bc5d1cc8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 68 | `qa-f0c171ef-f6c2-4f7c-9c32-7f9043d23d14` |
| 10 | `POST /v1/auth/token` | 401 | 20 | `qa-3c87f070-87c7-4a6e-85b7-2d0a98a65195` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3a6e7095-32f1-47a8-9d60-33dc74fc2059

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a6e7095-32f1-47a8-9d60-33dc74fc2059
Content-Type: application/json

--- request body ---
{"handle":"qa-f239b89c789d","displayName":"QA f239b89c789d","password":"****","region":"eu"}

--- response: 201 in 63 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a6e7095-32f1-47a8-9d60-33dc74fc2059
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 406
RateLimit-Reset: 7
Location: /v1/accounts/qa-f239b89c789d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_40729078-eb9e-4a86-9bc5-6aaa6ff9581b","handle":"qa-f239b89c789d","displayName":"QA f239b89c789d","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.170798349Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0d7fb5f6-aa9a-4236-8924-86f67fc3d868

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d7fb5f6-aa9a-4236-8924-86f67fc3d868
Content-Type: application/json

--- request body ---
{"handle":"qa-8d2df9b7947f","displayName":"QA 8d2df9b7947f","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d7fb5f6-aa9a-4236-8924-86f67fc3d868
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 395
RateLimit-Reset: 7
Location: /v1/accounts/qa-8d2df9b7947f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_993205a2-9251-4279-af63-20462173bfb3","handle":"qa-8d2df9b7947f","displayName":"QA 8d2df9b7947f","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.236258889Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f23cb4fc-447a-4a48-b19a-df86112ccba2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f23cb4fc-447a-4a48-b19a-df86112ccba2
Content-Type: application/json

--- request body ---
{"handle":"qa-f239b89c789d","password":"****"}

--- response: 200 in 43 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-f23cb4fc-447a-4a48-b19a-df86112ccba2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 389
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_40729078-eb9e-4a86-9bc5-6aaa6ff9581b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f37e3758-0f5a-40d5-96de-dd32da591e4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f37e3758-0f5a-40d5-96de-dd32da591e4d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8d2df9b7947f","subject":"Error contract","message":"Hi"}

--- response: 201 in 15 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-f37e3758-0f5a-40d5-96de-dd32da591e4d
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
Location: /v1/conversations/cnv_a9b894bc-7806-4e22-92ef-f78389a8338d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a9b894bc-7806-4e22-92ef-f78389a8338d","subject":"Error contract","status":"open","region":"eu","participants":["qa-f239b89c789d","qa-8d2df9b7947f"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:22.354713461Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-cd6e9b1d-2c03-4964-a6d7-1a6e2e122632

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd6e9b1d-2c03-4964-a6d7-1a6e2e122632
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8d2df9b7947f","subject":" ","message":"Hi"}

--- response: 422 in 20 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cd6e9b1d-2c03-4964-a6d7-1a6e2e122632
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
Content-Length: 315

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations","correlationId":"qa-cd6e9b1d-2c03-4964-a6d7-1a6e2e122632","errors":[{"field":"subject","message":"1-120 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-98973e12-f439-4e05-972a-97a5e1a71800

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98973e12-f439-4e05-972a-97a5e1a71800
Content-Type: application/json

--- request body ---
{"handle":"qa-8d2df9b7947f","password":"****"}

--- response: 200 in 24 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-98973e12-f439-4e05-972a-97a5e1a71800
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 364
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_993205a2-9251-4279-af63-20462173bfb3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5c54c366-31ff-4cdf-b04b-6c318aa7f81e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c54c366-31ff-4cdf-b04b-6c318aa7f81e
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5c54c366-31ff-4cdf-b04b-6c318aa7f81e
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
correlation: qa-a52434a7-0f1a-4d5f-a39b-3188bc5d1cc8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a52434a7-0f1a-4d5f-a39b-3188bc5d1cc8
Content-Type: application/json

--- request body ---
{"handle":"qa-8d2df9b7947f","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a52434a7-0f1a-4d5f-a39b-3188bc5d1cc8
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a52434a7-0f1a-4d5f-a39b-3188bc5d1cc8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f0c171ef-f6c2-4f7c-9c32-7f9043d23d14

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f0c171ef-f6c2-4f7c-9c32-7f9043d23d14
Content-Type: application/json

--- response: 204 in 68 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f0c171ef-f6c2-4f7c-9c32-7f9043d23d14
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
correlation: qa-3c87f070-87c7-4a6e-85b7-2d0a98a65195

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c87f070-87c7-4a6e-85b7-2d0a98a65195
Content-Type: application/json

--- request body ---
{"handle":"qa-f239b89c789d","password":"****"}

--- response: 401 in 20 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3c87f070-87c7-4a6e-85b7-2d0a98a65195
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 344
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3c87f070-87c7-4a6e-85b7-2d0a98a65195"}
```
