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
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-1787b68c-5974-4f71-b541-19ac357bc733` |
| 2 | `POST /v1/accounts` | 201 | 16 | `qa-293e6f19-31cc-4321-a336-ba91fb01f96e` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-b5fb7447-5cab-4c70-8cc3-7323b05989c9` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-6e88e06e-686a-4f83-aef9-fbe67f43119e` |
| 5 | `POST /v1/conversations` | 422 | 24 | `qa-7684c5e3-186c-41d4-bb25-cd9afd3c4d06` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-94472e7d-5615-4b55-be4c-1738cfa2c134` |
| 7 | `DELETE /v1/accounts/me` | 204 | 19 | `qa-3d8ce3dd-897a-4f7c-b6e9-97e9456aeb63` |
| 8 | `POST /v1/auth/token` | 401 | 22 | `qa-15eda1b0-d009-493c-aa4e-31aa28eee9e9` |
| 9 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-2fcbeb81-ceb5-45fb-a5ad-45ac74c96a9a` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-d1ea0132-8774-451f-a0a9-34bdb81655c7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1787b68c-5974-4f71-b541-19ac357bc733

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1787b68c-5974-4f71-b541-19ac357bc733
Content-Type: application/json

--- request body ---
{"handle":"qa-64b0f9707747","displayName":"QA 64b0f9707747","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-1787b68c-5974-4f71-b541-19ac357bc733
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
Location: /v1/accounts/qa-64b0f9707747
X-Served-Region: eu
Content-Length: 181

{"id":"acc_793475e7-c949-4bca-a7f9-9233c327bad0","handle":"qa-64b0f9707747","displayName":"QA 64b0f9707747","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.576631399Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-293e6f19-31cc-4321-a336-ba91fb01f96e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-293e6f19-31cc-4321-a336-ba91fb01f96e
Content-Type: application/json

--- request body ---
{"handle":"qa-0f251fa42d3d","displayName":"QA 0f251fa42d3d","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-293e6f19-31cc-4321-a336-ba91fb01f96e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 389
RateLimit-Reset: 8
Location: /v1/accounts/qa-0f251fa42d3d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f1361af6-0fa6-40db-a94e-225b00e0ad65","handle":"qa-0f251fa42d3d","displayName":"QA 0f251fa42d3d","region":"eu","role":"user","createdAt":"2026-12-03T00:40:41.616634363Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-b5fb7447-5cab-4c70-8cc3-7323b05989c9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5fb7447-5cab-4c70-8cc3-7323b05989c9
Content-Type: application/json

--- request body ---
{"handle":"qa-64b0f9707747","password":"****"}

--- response: 200 in 25 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5fb7447-5cab-4c70-8cc3-7323b05989c9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 386
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_793475e7-c949-4bca-a7f9-9233c327bad0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-6e88e06e-686a-4f83-aef9-fbe67f43119e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6e88e06e-686a-4f83-aef9-fbe67f43119e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0f251fa42d3d","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-6e88e06e-686a-4f83-aef9-fbe67f43119e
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
Location: /v1/conversations/cnv_a20e3b92-c306-451f-bd1a-174cccc86a94
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a20e3b92-c306-451f-bd1a-174cccc86a94","subject":"Error contract","status":"open","region":"eu","participants":["qa-64b0f9707747","qa-0f251fa42d3d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:41.664514762Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-7684c5e3-186c-41d4-bb25-cd9afd3c4d06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7684c5e3-186c-41d4-bb25-cd9afd3c4d06
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-0f251fa42d3d","subject":" ","message":"Hi"}

--- response: 422 in 24 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7684c5e3-186c-41d4-bb25-cd9afd3c4d06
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations","correlationId":"qa-7684c5e3-186c-41d4-bb25-cd9afd3c4d06","errors":[{"field":"subject","message":"1-120 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-94472e7d-5615-4b55-be4c-1738cfa2c134

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94472e7d-5615-4b55-be4c-1738cfa2c134
Content-Type: application/json

--- request body ---
{"handle":"qa-0f251fa42d3d","password":"****"}

--- response: 200 in 16 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-94472e7d-5615-4b55-be4c-1738cfa2c134
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 354
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f1361af6-0fa6-40db-a94e-225b00e0ad65"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3d8ce3dd-897a-4f7c-b6e9-97e9456aeb63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3d8ce3dd-897a-4f7c-b6e9-97e9456aeb63
Content-Type: application/json

--- response: 204 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3d8ce3dd-897a-4f7c-b6e9-97e9456aeb63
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
correlation: qa-15eda1b0-d009-493c-aa4e-31aa28eee9e9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15eda1b0-d009-493c-aa4e-31aa28eee9e9
Content-Type: application/json

--- request body ---
{"handle":"qa-0f251fa42d3d","password":"****"}

--- response: 401 in 22 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-15eda1b0-d009-493c-aa4e-31aa28eee9e9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 347
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-15eda1b0-d009-493c-aa4e-31aa28eee9e9"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2fcbeb81-ceb5-45fb-a5ad-45ac74c96a9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2fcbeb81-ceb5-45fb-a5ad-45ac74c96a9a
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2fcbeb81-ceb5-45fb-a5ad-45ac74c96a9a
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
correlation: qa-d1ea0132-8774-451f-a0a9-34bdb81655c7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1ea0132-8774-451f-a0a9-34bdb81655c7
Content-Type: application/json

--- request body ---
{"handle":"qa-64b0f9707747","password":"****"}

--- response: 401 in 9 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d1ea0132-8774-451f-a0a9-34bdb81655c7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 344
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d1ea0132-8774-451f-a0a9-34bdb81655c7"}
```
