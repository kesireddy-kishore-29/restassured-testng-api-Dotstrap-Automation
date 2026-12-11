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
| 1 | `POST /v1/accounts` | 201 | 48 | `qa-75b7928d-5a8f-4851-b1bb-ccf7f62bf099` |
| 2 | `POST /v1/accounts` | 201 | 43 | `qa-ade0e916-808d-48c1-9c0b-4c4456b603c9` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-fdcbfdc3-2759-4d2d-950d-1dad851411c1` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-2262bfcd-9b0c-40db-8f9f-8f756090140b` |
| 5 | `PATCH /v1/accounts/me` | 400 | 13 | `qa-ba323d70-c712-4ff5-acc9-1e2f53e61e4d` |
| 6 | `POST /v1/auth/token` | 200 | 25 | `qa-fb6bae9e-7ce1-41b9-84d2-d919f517da85` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-5e0ae4c1-1c1e-49c7-b60e-c8e98f615175` |
| 8 | `POST /v1/auth/token` | 401 | 24 | `qa-02e5dc65-adba-4386-9b44-6a7e1fbfa8ad` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-e92ed380-a2b6-4d5f-a760-65fe48bc619b` |
| 10 | `POST /v1/auth/token` | 401 | 22 | `qa-ae02943c-511a-4720-bcf7-6ce0a23757b1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-75b7928d-5a8f-4851-b1bb-ccf7f62bf099

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-75b7928d-5a8f-4851-b1bb-ccf7f62bf099
Content-Type: application/json

--- request body ---
{"handle":"qa-4e1fff1ece68","displayName":"QA 4e1fff1ece68","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-75b7928d-5a8f-4851-b1bb-ccf7f62bf099
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 468
RateLimit-Reset: 8
Location: /v1/accounts/qa-4e1fff1ece68
X-Served-Region: eu
Content-Length: 181

{"id":"acc_99967682-6eca-4357-aa50-404eb0234970","handle":"qa-4e1fff1ece68","displayName":"QA 4e1fff1ece68","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.474541211Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ade0e916-808d-48c1-9c0b-4c4456b603c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ade0e916-808d-48c1-9c0b-4c4456b603c9
Content-Type: application/json

--- request body ---
{"handle":"qa-d5866a3b6fc4","displayName":"QA d5866a3b6fc4","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-ade0e916-808d-48c1-9c0b-4c4456b603c9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 457
RateLimit-Reset: 7
Location: /v1/accounts/qa-d5866a3b6fc4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_74a6d425-cf02-4c2a-9598-38edc04752b4","handle":"qa-d5866a3b6fc4","displayName":"QA d5866a3b6fc4","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.534609500Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-fdcbfdc3-2759-4d2d-950d-1dad851411c1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fdcbfdc3-2759-4d2d-950d-1dad851411c1
Content-Type: application/json

--- request body ---
{"handle":"qa-4e1fff1ece68","password":"****"}

--- response: 200 in 31 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-fdcbfdc3-2759-4d2d-950d-1dad851411c1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 450
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_99967682-6eca-4357-aa50-404eb0234970"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2262bfcd-9b0c-40db-8f9f-8f756090140b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2262bfcd-9b0c-40db-8f9f-8f756090140b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d5866a3b6fc4","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-2262bfcd-9b0c-40db-8f9f-8f756090140b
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
Location: /v1/conversations/cnv_02efa17f-aa21-4197-920e-fe165c3be802
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_02efa17f-aa21-4197-920e-fe165c3be802","subject":"Error contract","status":"open","region":"eu","participants":["qa-4e1fff1ece68","qa-d5866a3b6fc4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:17.605227778Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-ba323d70-c712-4ff5-acc9-1e2f53e61e4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ba323d70-c712-4ff5-acc9-1e2f53e61e4d
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 13 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ba323d70-c712-4ff5-acc9-1e2f53e61e4d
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

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts/me","correlationId":"qa-ba323d70-c712-4ff5-acc9-1e2f53e61e4d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fb6bae9e-7ce1-41b9-84d2-d919f517da85

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fb6bae9e-7ce1-41b9-84d2-d919f517da85
Content-Type: application/json

--- request body ---
{"handle":"qa-d5866a3b6fc4","password":"****"}

--- response: 200 in 25 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-fb6bae9e-7ce1-41b9-84d2-d919f517da85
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_74a6d425-cf02-4c2a-9598-38edc04752b4"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5e0ae4c1-1c1e-49c7-b60e-c8e98f615175

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5e0ae4c1-1c1e-49c7-b60e-c8e98f615175
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5e0ae4c1-1c1e-49c7-b60e-c8e98f615175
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
correlation: qa-02e5dc65-adba-4386-9b44-6a7e1fbfa8ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02e5dc65-adba-4386-9b44-6a7e1fbfa8ad
Content-Type: application/json

--- request body ---
{"handle":"qa-d5866a3b6fc4","password":"****"}

--- response: 401 in 24 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-02e5dc65-adba-4386-9b44-6a7e1fbfa8ad
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 428
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-02e5dc65-adba-4386-9b44-6a7e1fbfa8ad"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e92ed380-a2b6-4d5f-a760-65fe48bc619b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e92ed380-a2b6-4d5f-a760-65fe48bc619b
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e92ed380-a2b6-4d5f-a760-65fe48bc619b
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
correlation: qa-ae02943c-511a-4720-bcf7-6ce0a23757b1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae02943c-511a-4720-bcf7-6ce0a23757b1
Content-Type: application/json

--- request body ---
{"handle":"qa-4e1fff1ece68","password":"****"}

--- response: 401 in 22 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ae02943c-511a-4720-bcf7-6ce0a23757b1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 421
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ae02943c-511a-4720-bcf7-6ce0a23757b1"}
```
