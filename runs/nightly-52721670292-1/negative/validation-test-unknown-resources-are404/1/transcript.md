# Transcript: Unknown conversations and handles are 404 problems

| | |
|---|---|
| Test | `com.qaautomation.tests.negative.ValidationTest#unknownResourcesAre404` |
| Features | FEAT-ERR-01 |
| Attempt | 1 |
| Status | passed |
| Calls | 6 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-5257d557-e83e-41cf-b007-69d0bea11b5b` |
| 2 | `POST /v1/auth/token` | 200 | 13 | `qa-be9f9ef8-c52a-42fd-81f6-eccd40f2023e` |
| 3 | `GET /v1/conversations/{id}` | 404 | 13 | `qa-7070ea6f-113f-40e9-add1-dde3b1e8de20` |
| 4 | `GET /v1/accounts/{handle}` | 404 | 14 | `qa-c01d37a4-c409-4bd0-9c08-b435f902aa41` |
| 5 | `DELETE /v1/accounts/me` | 204 | 6 | `qa-674b0760-5945-4873-b00a-8f496a23e977` |
| 6 | `POST /v1/auth/token` | 401 | 8 | `qa-bcab1897-2e6c-4eba-b1a8-1ac2c7909841` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5257d557-e83e-41cf-b007-69d0bea11b5b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5257d557-e83e-41cf-b007-69d0bea11b5b
Content-Type: application/json

--- request body ---
{"handle":"qa-5bc8980dd599","displayName":"QA 5bc8980dd599","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-5257d557-e83e-41cf-b007-69d0bea11b5b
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
Location: /v1/accounts/qa-5bc8980dd599
X-Served-Region: eu
Content-Length: 181

{"id":"acc_43de4cc7-9b65-4128-81e2-326e468915b1","handle":"qa-5bc8980dd599","displayName":"QA 5bc8980dd599","region":"eu","role":"user","createdAt":"2026-12-30T09:31:24.882925461Z"}
```

## 2. POST /v1/auth/token

```text
#2 POST http://localhost:7070/v1/auth/token
correlation: qa-be9f9ef8-c52a-42fd-81f6-eccd40f2023e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be9f9ef8-c52a-42fd-81f6-eccd40f2023e
Content-Type: application/json

--- request body ---
{"handle":"qa-5bc8980dd599","password":"****"}

--- response: 200 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-be9f9ef8-c52a-42fd-81f6-eccd40f2023e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_43de4cc7-9b65-4128-81e2-326e468915b1"}
```

## 3. GET /v1/conversations/{id}

```text
#3 GET http://localhost:7070/v1/conversations/cnv_does-not-exist
correlation: qa-7070ea6f-113f-40e9-add1-dde3b1e8de20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7070ea6f-113f-40e9-add1-dde3b1e8de20
Content-Type: application/json

--- response: 404 in 13 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7070ea6f-113f-40e9-add1-dde3b1e8de20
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
Content-Length: 253

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No conversation 'cnv_does-not-exist'.","instance":"/v1/conversations/cnv_does-not-exist","correlationId":"qa-7070ea6f-113f-40e9-add1-dde3b1e8de20"}
```

## 4. GET /v1/accounts/{handle}

```text
#4 GET http://localhost:7070/v1/accounts/qa-nobody-here
correlation: qa-c01d37a4-c409-4bd0-9c08-b435f902aa41

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c01d37a4-c409-4bd0-9c08-b435f902aa41
Content-Type: application/json

--- response: 404 in 14 ms ---
Date: Wed, 30 Dec 2026 09:31:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c01d37a4-c409-4bd0-9c08-b435f902aa41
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
Content-Length: 247

{"type":"https://reference-service.example/problems/not-found","title":"Not found","status":404,"detail":"No account with handle 'qa-nobody-here'.","instance":"/v1/accounts/qa-nobody-here","correlationId":"qa-c01d37a4-c409-4bd0-9c08-b435f902aa41"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-674b0760-5945-4873-b00a-8f496a23e977

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-674b0760-5945-4873-b00a-8f496a23e977
Content-Type: application/json

--- response: 204 in 6 ms ---
Date: Wed, 30 Dec 2026 09:31:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-674b0760-5945-4873-b00a-8f496a23e977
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

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-bcab1897-2e6c-4eba-b1a8-1ac2c7909841

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bcab1897-2e6c-4eba-b1a8-1ac2c7909841
Content-Type: application/json

--- request body ---
{"handle":"qa-5bc8980dd599","password":"****"}

--- response: 401 in 8 ms ---
Date: Wed, 30 Dec 2026 09:31:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bcab1897-2e6c-4eba-b1a8-1ac2c7909841
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bcab1897-2e6c-4eba-b1a8-1ac2c7909841"}
```
