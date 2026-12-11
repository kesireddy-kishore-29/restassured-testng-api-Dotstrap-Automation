# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [PATCH /v1/accounts/me, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[8]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 37 | `qa-fd92af23-4268-45ff-9292-c58b19b51f57` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-6de49af8-2741-4e12-b98d-5ce42fe83fce` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-31279d12-7408-47dc-a4c8-2d28cb105e25` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-01e26285-d5fe-4730-b79c-4b1590df11fc` |
| 5 | `PATCH /v1/accounts/me` | 422 | 36 | `qa-e3d83517-df9a-4d6e-8e6e-b7d59cc9fd40` |
| 6 | `POST /v1/auth/token` | 200 | 65 | `qa-5bd60023-5434-46a3-a1e7-b3d2d6024db5` |
| 7 | `DELETE /v1/accounts/me` | 204 | 15 | `qa-57fd0000-6115-477b-ab40-6a46fbd8b4bf` |
| 8 | `POST /v1/auth/token` | 401 | 25 | `qa-e1ca9ae5-c452-4f74-abe1-5d9c62ebd2d9` |
| 9 | `DELETE /v1/accounts/me` | 204 | 28 | `qa-b50ad265-ee3f-4a6e-918a-21322d903d17` |
| 10 | `POST /v1/auth/token` | 401 | 20 | `qa-94e89003-556e-4b24-adea-45caa757ef58` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fd92af23-4268-45ff-9292-c58b19b51f57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fd92af23-4268-45ff-9292-c58b19b51f57
Content-Type: application/json

--- request body ---
{"handle":"qa-5b9b54981424","displayName":"QA 5b9b54981424","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Fri, 11 Dec 2026 18:22:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-fd92af23-4268-45ff-9292-c58b19b51f57
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 414
RateLimit-Reset: 7
Location: /v1/accounts/qa-5b9b54981424
X-Served-Region: eu
Content-Length: 181

{"id":"acc_721312ed-e05c-410a-bf4b-eca12430c846","handle":"qa-5b9b54981424","displayName":"QA 5b9b54981424","region":"eu","role":"user","createdAt":"2026-12-11T18:22:17.981099054Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6de49af8-2741-4e12-b98d-5ce42fe83fce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6de49af8-2741-4e12-b98d-5ce42fe83fce
Content-Type: application/json

--- request body ---
{"handle":"qa-1c043396f9b5","displayName":"QA 1c043396f9b5","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-6de49af8-2741-4e12-b98d-5ce42fe83fce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 405
RateLimit-Reset: 7
Location: /v1/accounts/qa-1c043396f9b5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_4993cee6-a701-4284-b260-bbedca4cb6c8","handle":"qa-1c043396f9b5","displayName":"QA 1c043396f9b5","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.040061873Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-31279d12-7408-47dc-a4c8-2d28cb105e25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-31279d12-7408-47dc-a4c8-2d28cb105e25
Content-Type: application/json

--- request body ---
{"handle":"qa-5b9b54981424","password":"****"}

--- response: 200 in 25 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-31279d12-7408-47dc-a4c8-2d28cb105e25
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 401
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_721312ed-e05c-410a-bf4b-eca12430c846"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-01e26285-d5fe-4730-b79c-4b1590df11fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01e26285-d5fe-4730-b79c-4b1590df11fc
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1c043396f9b5","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-01e26285-d5fe-4730-b79c-4b1590df11fc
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
Location: /v1/conversations/cnv_90a41468-671d-4914-8ce8-669d9016be70
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_90a41468-671d-4914-8ce8-669d9016be70","subject":"Error contract","status":"open","region":"eu","participants":["qa-5b9b54981424","qa-1c043396f9b5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:18.098130010Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-e3d83517-df9a-4d6e-8e6e-b7d59cc9fd40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3d83517-df9a-4d6e-8e6e-b7d59cc9fd40
Content-Type: application/json

--- request body ---
{"displayName":"   "}

--- response: 422 in 36 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e3d83517-df9a-4d6e-8e6e-b7d59cc9fd40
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
Content-Length: 316

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts/me","correlationId":"qa-e3d83517-df9a-4d6e-8e6e-b7d59cc9fd40","errors":[{"field":"displayName","message":"1-60 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5bd60023-5434-46a3-a1e7-b3d2d6024db5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bd60023-5434-46a3-a1e7-b3d2d6024db5
Content-Type: application/json

--- request body ---
{"handle":"qa-1c043396f9b5","password":"****"}

--- response: 200 in 65 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-5bd60023-5434-46a3-a1e7-b3d2d6024db5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 378
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_4993cee6-a701-4284-b260-bbedca4cb6c8"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-57fd0000-6115-477b-ab40-6a46fbd8b4bf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57fd0000-6115-477b-ab40-6a46fbd8b4bf
Content-Type: application/json

--- response: 204 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-57fd0000-6115-477b-ab40-6a46fbd8b4bf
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
correlation: qa-e1ca9ae5-c452-4f74-abe1-5d9c62ebd2d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1ca9ae5-c452-4f74-abe1-5d9c62ebd2d9
Content-Type: application/json

--- request body ---
{"handle":"qa-1c043396f9b5","password":"****"}

--- response: 401 in 25 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e1ca9ae5-c452-4f74-abe1-5d9c62ebd2d9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 369
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e1ca9ae5-c452-4f74-abe1-5d9c62ebd2d9"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b50ad265-ee3f-4a6e-918a-21322d903d17

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b50ad265-ee3f-4a6e-918a-21322d903d17
Content-Type: application/json

--- response: 204 in 28 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b50ad265-ee3f-4a6e-918a-21322d903d17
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
correlation: qa-94e89003-556e-4b24-adea-45caa757ef58

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94e89003-556e-4b24-adea-45caa757ef58
Content-Type: application/json

--- request body ---
{"handle":"qa-5b9b54981424","password":"****"}

--- response: 401 in 20 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-94e89003-556e-4b24-adea-45caa757ef58
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 359
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-94e89003-556e-4b24-adea-45caa757ef58"}
```
