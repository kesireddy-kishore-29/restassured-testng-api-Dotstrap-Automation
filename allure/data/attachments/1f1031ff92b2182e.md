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
| 1 | `POST /v1/accounts` | 201 | 21 | `qa-807bcf2a-36f2-495d-a1bf-d119b19358da` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-9d436333-9311-4f6f-a98b-b48ed55755a8` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-c78cf4df-0f5a-447f-bd17-4bf7a16fdf73` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-e232f5ad-6d00-4634-b83e-97f00ff82d4f` |
| 5 | `POST /v1/conversations` | 422 | 11 | `qa-dc2b0d69-aade-4195-87ea-788f85366ba1` |
| 6 | `POST /v1/auth/token` | 200 | 48 | `qa-406f170b-b73d-4c08-9188-82ff1255dc3d` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-1ede8224-b785-480c-921d-adf44a0709e7` |
| 8 | `POST /v1/auth/token` | 401 | 18 | `qa-93cefed2-f912-4569-99df-b111cd4c5c8a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-380281b9-f72f-451a-8a4b-7316cf469619` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-358d9380-60cf-4989-8f03-de524092ba6a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-807bcf2a-36f2-495d-a1bf-d119b19358da

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-807bcf2a-36f2-495d-a1bf-d119b19358da
Content-Type: application/json

--- request body ---
{"handle":"qa-43b94868f625","displayName":"QA 43b94868f625","password":"****","region":"eu"}

--- response: 201 in 21 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-807bcf2a-36f2-495d-a1bf-d119b19358da
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 422
RateLimit-Reset: 8
Location: /v1/accounts/qa-43b94868f625
X-Served-Region: eu
Content-Length: 181

{"id":"acc_88aae39e-2e3c-46ff-8103-f81a00347d50","handle":"qa-43b94868f625","displayName":"QA 43b94868f625","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.027943819Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-9d436333-9311-4f6f-a98b-b48ed55755a8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9d436333-9311-4f6f-a98b-b48ed55755a8
Content-Type: application/json

--- request body ---
{"handle":"qa-c372fd2db303","displayName":"QA c372fd2db303","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-9d436333-9311-4f6f-a98b-b48ed55755a8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 415
RateLimit-Reset: 8
Location: /v1/accounts/qa-c372fd2db303
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ff121419-fbdb-4147-8b6f-985233008175","handle":"qa-c372fd2db303","displayName":"QA c372fd2db303","region":"eu","role":"user","createdAt":"2027-01-02T09:20:01.065678583Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c78cf4df-0f5a-447f-bd17-4bf7a16fdf73

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c78cf4df-0f5a-447f-bd17-4bf7a16fdf73
Content-Type: application/json

--- request body ---
{"handle":"qa-43b94868f625","password":"****"}

--- response: 200 in 31 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-c78cf4df-0f5a-447f-bd17-4bf7a16fdf73
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 411
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_88aae39e-2e3c-46ff-8103-f81a00347d50"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e232f5ad-6d00-4634-b83e-97f00ff82d4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e232f5ad-6d00-4634-b83e-97f00ff82d4f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c372fd2db303","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-e232f5ad-6d00-4634-b83e-97f00ff82d4f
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
Location: /v1/conversations/cnv_c2668fc0-88b5-4072-9343-587293bdf37f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c2668fc0-88b5-4072-9343-587293bdf37f","subject":"Error contract","status":"open","region":"eu","participants":["qa-43b94868f625","qa-c372fd2db303"],"messageCount":1,"unreadCount":0,"createdAt":"2027-01-02T09:20:01.128712362Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-dc2b0d69-aade-4195-87ea-788f85366ba1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dc2b0d69-aade-4195-87ea-788f85366ba1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c372fd2db303","subject":" ","message":"Hi"}

--- response: 422 in 11 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dc2b0d69-aade-4195-87ea-788f85366ba1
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations","correlationId":"qa-dc2b0d69-aade-4195-87ea-788f85366ba1","errors":[{"field":"subject","message":"1-120 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-406f170b-b73d-4c08-9188-82ff1255dc3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-406f170b-b73d-4c08-9188-82ff1255dc3d
Content-Type: application/json

--- request body ---
{"handle":"qa-c372fd2db303","password":"****"}

--- response: 200 in 48 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-406f170b-b73d-4c08-9188-82ff1255dc3d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 397
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ff121419-fbdb-4147-8b6f-985233008175"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1ede8224-b785-480c-921d-adf44a0709e7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ede8224-b785-480c-921d-adf44a0709e7
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1ede8224-b785-480c-921d-adf44a0709e7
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
correlation: qa-93cefed2-f912-4569-99df-b111cd4c5c8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93cefed2-f912-4569-99df-b111cd4c5c8a
Content-Type: application/json

--- request body ---
{"handle":"qa-c372fd2db303","password":"****"}

--- response: 401 in 18 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-93cefed2-f912-4569-99df-b111cd4c5c8a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 385
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-93cefed2-f912-4569-99df-b111cd4c5c8a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-380281b9-f72f-451a-8a4b-7316cf469619

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-380281b9-f72f-451a-8a4b-7316cf469619
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: text/plain
X-Correlation-Id: qa-380281b9-f72f-451a-8a4b-7316cf469619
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
correlation: qa-358d9380-60cf-4989-8f03-de524092ba6a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-358d9380-60cf-4989-8f03-de524092ba6a
Content-Type: application/json

--- request body ---
{"handle":"qa-43b94868f625","password":"****"}

--- response: 401 in 13 ms ---
Date: Sat, 02 Jan 2027 09:20:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-358d9380-60cf-4989-8f03-de524092ba6a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 376
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-358d9380-60cf-4989-8f03-de524092ba6a"}
```
