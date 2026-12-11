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
| 1 | `POST /v1/accounts` | 201 | 48 | `qa-19626b03-2c41-43f7-a0f4-aad48d236bd6` |
| 2 | `POST /v1/accounts` | 201 | 13 | `qa-19498e9e-67a9-4ff5-a63e-19a73c8fbc7d` |
| 3 | `POST /v1/auth/token` | 200 | 23 | `qa-e82e5a03-5bf5-4231-bbcf-78cad0f4e587` |
| 4 | `POST /v1/conversations` | 201 | 44 | `qa-7baa4838-03d9-4460-90bc-c6fa4a392d4b` |
| 5 | `POST /v1/conversations` | 422 | 15 | `qa-8124c072-8cc2-4755-8ad1-509013a6ac1d` |
| 6 | `POST /v1/auth/token` | 200 | 16 | `qa-ae4cbd91-9dbc-42ea-8cdf-8413806a7d9c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-bfbf4f22-2dca-40db-a1b3-39ea8eb86032` |
| 8 | `POST /v1/auth/token` | 401 | 20 | `qa-73fdb31b-b859-4999-919e-004fecf647cd` |
| 9 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-cecc916a-53a8-4258-b73c-3aea24b3d1aa` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-bc3fd88e-8a75-4c05-8710-e9dda8d4f442` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-19626b03-2c41-43f7-a0f4-aad48d236bd6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19626b03-2c41-43f7-a0f4-aad48d236bd6
Content-Type: application/json

--- request body ---
{"handle":"qa-1899b221eb32","displayName":"QA 1899b221eb32","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-19626b03-2c41-43f7-a0f4-aad48d236bd6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 402
RateLimit-Reset: 8
Location: /v1/accounts/qa-1899b221eb32
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d7a897d4-214d-43ef-9eae-c7c9e31ff352","handle":"qa-1899b221eb32","displayName":"QA 1899b221eb32","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.781854257Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-19498e9e-67a9-4ff5-a63e-19a73c8fbc7d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-19498e9e-67a9-4ff5-a63e-19a73c8fbc7d
Content-Type: application/json

--- request body ---
{"handle":"qa-9151e694d99d","displayName":"QA 9151e694d99d","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-19498e9e-67a9-4ff5-a63e-19a73c8fbc7d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 393
RateLimit-Reset: 8
Location: /v1/accounts/qa-9151e694d99d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_39ffdf38-d361-43fc-b9df-c01a0f240d35","handle":"qa-9151e694d99d","displayName":"QA 9151e694d99d","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.804816465Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-e82e5a03-5bf5-4231-bbcf-78cad0f4e587

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e82e5a03-5bf5-4231-bbcf-78cad0f4e587
Content-Type: application/json

--- request body ---
{"handle":"qa-1899b221eb32","password":"****"}

--- response: 200 in 23 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-e82e5a03-5bf5-4231-bbcf-78cad0f4e587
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d7a897d4-214d-43ef-9eae-c7c9e31ff352"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7baa4838-03d9-4460-90bc-c6fa4a392d4b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7baa4838-03d9-4460-90bc-c6fa4a392d4b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9151e694d99d","subject":"Error contract","message":"Hi"}

--- response: 201 in 44 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-7baa4838-03d9-4460-90bc-c6fa4a392d4b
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
Location: /v1/conversations/cnv_06497dab-2edc-463b-8a00-46d0fd611042
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_06497dab-2edc-463b-8a00-46d0fd611042","subject":"Error contract","status":"open","region":"eu","participants":["qa-1899b221eb32","qa-9151e694d99d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:20.891282380Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-8124c072-8cc2-4755-8ad1-509013a6ac1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8124c072-8cc2-4755-8ad1-509013a6ac1d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9151e694d99d","subject":" ","message":"Hi"}

--- response: 422 in 15 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8124c072-8cc2-4755-8ad1-509013a6ac1d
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

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/conversations","correlationId":"qa-8124c072-8cc2-4755-8ad1-509013a6ac1d","errors":[{"field":"subject","message":"1-120 characters, not blank"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ae4cbd91-9dbc-42ea-8cdf-8413806a7d9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ae4cbd91-9dbc-42ea-8cdf-8413806a7d9c
Content-Type: application/json

--- request body ---
{"handle":"qa-9151e694d99d","password":"****"}

--- response: 200 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-ae4cbd91-9dbc-42ea-8cdf-8413806a7d9c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 372
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_39ffdf38-d361-43fc-b9df-c01a0f240d35"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bfbf4f22-2dca-40db-a1b3-39ea8eb86032

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bfbf4f22-2dca-40db-a1b3-39ea8eb86032
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bfbf4f22-2dca-40db-a1b3-39ea8eb86032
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
correlation: qa-73fdb31b-b859-4999-919e-004fecf647cd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73fdb31b-b859-4999-919e-004fecf647cd
Content-Type: application/json

--- request body ---
{"handle":"qa-9151e694d99d","password":"****"}

--- response: 401 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-73fdb31b-b859-4999-919e-004fecf647cd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 363
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-73fdb31b-b859-4999-919e-004fecf647cd"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-cecc916a-53a8-4258-b73c-3aea24b3d1aa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cecc916a-53a8-4258-b73c-3aea24b3d1aa
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-cecc916a-53a8-4258-b73c-3aea24b3d1aa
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
correlation: qa-bc3fd88e-8a75-4c05-8710-e9dda8d4f442

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bc3fd88e-8a75-4c05-8710-e9dda8d4f442
Content-Type: application/json

--- request body ---
{"handle":"qa-1899b221eb32","password":"****"}

--- response: 401 in 10 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bc3fd88e-8a75-4c05-8710-e9dda8d4f442
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 355
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-bc3fd88e-8a75-4c05-8710-e9dda8d4f442"}
```
