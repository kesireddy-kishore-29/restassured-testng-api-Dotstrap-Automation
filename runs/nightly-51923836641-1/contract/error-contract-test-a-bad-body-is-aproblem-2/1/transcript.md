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
| 1 | `POST /v1/accounts` | 201 | 493 | `qa-9149ec95-781b-48b5-85e4-771ceadf34d9` |
| 2 | `POST /v1/accounts` | 201 | 107 | `qa-f369851f-7e1c-40c3-82f7-2d5baa841ae5` |
| 3 | `POST /v1/auth/token` | 200 | 74 | `qa-14946aa3-de35-4d75-9bcd-166831243371` |
| 4 | `POST /v1/conversations` | 201 | 65 | `qa-8adb037e-7d1e-489d-901e-2d135b725b0d` |
| 5 | `POST /v1/auth/token` | 422 | 69 | `qa-c3242ce4-2525-40e0-9c22-d2da4fc8946b` |
| 6 | `POST /v1/auth/token` | 200 | 38 | `qa-431752b7-dbff-4522-a515-7daa8e3d68e6` |
| 7 | `DELETE /v1/accounts/me` | 204 | 35 | `qa-0956d56c-f9ba-41ea-9a04-00d0b4e542bd` |
| 8 | `POST /v1/auth/token` | 401 | 28 | `qa-9c36abcd-ab83-46d9-9b55-44852b778776` |
| 9 | `DELETE /v1/accounts/me` | 204 | 44 | `qa-23dfc0a7-f993-4307-aa12-c9d81194e14b` |
| 10 | `POST /v1/auth/token` | 401 | 29 | `qa-1c3a126c-4f81-4a9b-bd7f-4d35b2e0900d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9149ec95-781b-48b5-85e4-771ceadf34d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9149ec95-781b-48b5-85e4-771ceadf34d9
Content-Type: application/json

--- request body ---
{"handle":"qa-8840c33bc24f","displayName":"QA 8840c33bc24f","password":"****","region":"eu"}

--- response: 201 in 493 ms ---
Date: Sat, 26 Dec 2026 08:47:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-9149ec95-781b-48b5-85e4-771ceadf34d9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 596
RateLimit-Reset: 10
Location: /v1/accounts/qa-8840c33bc24f
X-Served-Region: eu
Content-Length: 181

{"id":"acc_53b81b4f-d0bc-458c-b8d9-234da69c7ec4","handle":"qa-8840c33bc24f","displayName":"QA 8840c33bc24f","region":"eu","role":"user","createdAt":"2026-12-26T08:47:52.691829742Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f369851f-7e1c-40c3-82f7-2d5baa841ae5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f369851f-7e1c-40c3-82f7-2d5baa841ae5
Content-Type: application/json

--- request body ---
{"handle":"qa-c66eb1863b92","displayName":"QA c66eb1863b92","password":"****","region":"eu"}

--- response: 201 in 107 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-f369851f-7e1c-40c3-82f7-2d5baa841ae5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Location: /v1/accounts/qa-c66eb1863b92
X-Served-Region: eu
Content-Length: 181

{"id":"acc_92710a2a-6d1d-4747-a05a-6522f676735d","handle":"qa-c66eb1863b92","displayName":"QA c66eb1863b92","region":"eu","role":"user","createdAt":"2026-12-26T08:47:53.221825417Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-14946aa3-de35-4d75-9bcd-166831243371

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14946aa3-de35-4d75-9bcd-166831243371
Content-Type: application/json

--- request body ---
{"handle":"qa-8840c33bc24f","password":"****"}

--- response: 200 in 74 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-14946aa3-de35-4d75-9bcd-166831243371
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 562
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_53b81b4f-d0bc-458c-b8d9-234da69c7ec4"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8adb037e-7d1e-489d-901e-2d135b725b0d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8adb037e-7d1e-489d-901e-2d135b725b0d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c66eb1863b92","subject":"Error contract","message":"Hi"}

--- response: 201 in 65 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-8adb037e-7d1e-489d-901e-2d135b725b0d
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
Location: /v1/conversations/cnv_72e550f1-4668-465a-9a54-ff7c25d48fdd
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_72e550f1-4668-465a-9a54-ff7c25d48fdd","subject":"Error contract","status":"open","region":"eu","participants":["qa-8840c33bc24f","qa-c66eb1863b92"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:53.474182883Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-c3242ce4-2525-40e0-9c22-d2da4fc8946b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c3242ce4-2525-40e0-9c22-d2da4fc8946b
Content-Type: application/json

--- request body ---
{"handle":"qa-8840c33bc24f","password":"****","ttlSeconds":0}

--- response: 422 in 69 ms ---
Date: Sat, 26 Dec 2026 08:47:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c3242ce4-2525-40e0-9c22-d2da4fc8946b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 554
RateLimit-Reset: 10
Content-Length: 294

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/auth/token","correlationId":"qa-c3242ce4-2525-40e0-9c22-d2da4fc8946b","errors":[{"field":"ttlSeconds","message":"1-3600"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-431752b7-dbff-4522-a515-7daa8e3d68e6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-431752b7-dbff-4522-a515-7daa8e3d68e6
Content-Type: application/json

--- request body ---
{"handle":"qa-c66eb1863b92","password":"****"}

--- response: 200 in 38 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-431752b7-dbff-4522-a515-7daa8e3d68e6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 541
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_92710a2a-6d1d-4747-a05a-6522f676735d"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0956d56c-f9ba-41ea-9a04-00d0b4e542bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0956d56c-f9ba-41ea-9a04-00d0b4e542bd
Content-Type: application/json

--- response: 204 in 35 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0956d56c-f9ba-41ea-9a04-00d0b4e542bd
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
correlation: qa-9c36abcd-ab83-46d9-9b55-44852b778776

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c36abcd-ab83-46d9-9b55-44852b778776
Content-Type: application/json

--- request body ---
{"handle":"qa-c66eb1863b92","password":"****"}

--- response: 401 in 28 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9c36abcd-ab83-46d9-9b55-44852b778776
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 527
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9c36abcd-ab83-46d9-9b55-44852b778776"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-23dfc0a7-f993-4307-aa12-c9d81194e14b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23dfc0a7-f993-4307-aa12-c9d81194e14b
Content-Type: application/json

--- response: 204 in 44 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-23dfc0a7-f993-4307-aa12-c9d81194e14b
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
correlation: qa-1c3a126c-4f81-4a9b-bd7f-4d35b2e0900d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c3a126c-4f81-4a9b-bd7f-4d35b2e0900d
Content-Type: application/json

--- request body ---
{"handle":"qa-8840c33bc24f","password":"****"}

--- response: 401 in 29 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1c3a126c-4f81-4a9b-bd7f-4d35b2e0900d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 511
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1c3a126c-4f81-4a9b-bd7f-4d35b2e0900d"}
```
