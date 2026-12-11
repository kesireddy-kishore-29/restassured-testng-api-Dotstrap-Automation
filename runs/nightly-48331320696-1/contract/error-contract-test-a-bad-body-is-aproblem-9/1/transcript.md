# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[9]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 19 | `qa-3a4b9800-4680-43c9-8d5b-6df813c70f60` |
| 2 | `POST /v1/accounts` | 201 | 16 | `qa-7ce7012e-4889-4209-8b76-7a3a41a53fb2` |
| 3 | `POST /v1/auth/token` | 200 | 25 | `qa-54527b67-c840-45c9-90bd-f2f23eb5e5a9` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-7444d322-2f09-4b50-9c12-a06496af9adc` |
| 5 | `POST /v1/conversations` | 400 | 3 | `qa-117f5e28-9192-4786-b60b-58f7a72a5b8d` |
| 6 | `POST /v1/auth/token` | 200 | 20 | `qa-fbbf2e0e-ffda-49ab-9c8e-7672c1ebc902` |
| 7 | `DELETE /v1/accounts/me` | 204 | 35 | `qa-a1434aa0-5c10-418a-b1c0-989bdbb3e35b` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-9c2d6b11-3b2f-4b00-81a8-ac52481e6505` |
| 9 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-8836fc8f-54c0-4650-ac9d-c5e38656b472` |
| 10 | `POST /v1/auth/token` | 401 | 6 | `qa-3f43aa6a-95b9-402f-bd4d-5cf10f8fea98` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3a4b9800-4680-43c9-8d5b-6df813c70f60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a4b9800-4680-43c9-8d5b-6df813c70f60
Content-Type: application/json

--- request body ---
{"handle":"qa-43595872baf5","displayName":"QA 43595872baf5","password":"****","region":"eu"}

--- response: 201 in 19 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-3a4b9800-4680-43c9-8d5b-6df813c70f60
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 406
RateLimit-Reset: 8
Location: /v1/accounts/qa-43595872baf5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9c3311af-0959-4f77-bf48-8852d370e07d","handle":"qa-43595872baf5","displayName":"QA 43595872baf5","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.740332881Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7ce7012e-4889-4209-8b76-7a3a41a53fb2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ce7012e-4889-4209-8b76-7a3a41a53fb2
Content-Type: application/json

--- request body ---
{"handle":"qa-cfd84afe7d73","displayName":"QA cfd84afe7d73","password":"****","region":"eu"}

--- response: 201 in 16 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ce7012e-4889-4209-8b76-7a3a41a53fb2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 398
RateLimit-Reset: 8
Location: /v1/accounts/qa-cfd84afe7d73
X-Served-Region: eu
Content-Length: 181

{"id":"acc_55b7cc4e-2fdc-4ce0-8868-d9fcc7f2c8ab","handle":"qa-cfd84afe7d73","displayName":"QA cfd84afe7d73","region":"eu","role":"user","createdAt":"2026-12-09T15:03:20.787393716Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-54527b67-c840-45c9-90bd-f2f23eb5e5a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-54527b67-c840-45c9-90bd-f2f23eb5e5a9
Content-Type: application/json

--- request body ---
{"handle":"qa-43595872baf5","password":"****"}

--- response: 200 in 25 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-54527b67-c840-45c9-90bd-f2f23eb5e5a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 392
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9c3311af-0959-4f77-bf48-8852d370e07d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-7444d322-2f09-4b50-9c12-a06496af9adc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7444d322-2f09-4b50-9c12-a06496af9adc
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cfd84afe7d73","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-7444d322-2f09-4b50-9c12-a06496af9adc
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
Location: /v1/conversations/cnv_52e20e7e-acc5-47d3-8968-2a8afb7e9c82
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_52e20e7e-acc5-47d3-8968-2a8afb7e9c82","subject":"Error contract","status":"open","region":"eu","participants":["qa-43595872baf5","qa-cfd84afe7d73"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:20.843775402Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-117f5e28-9192-4786-b60b-58f7a72a5b8d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-117f5e28-9192-4786-b60b-58f7a72a5b8d
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 3 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-117f5e28-9192-4786-b60b-58f7a72a5b8d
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
Content-Length: 258

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/conversations","correlationId":"qa-117f5e28-9192-4786-b60b-58f7a72a5b8d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fbbf2e0e-ffda-49ab-9c8e-7672c1ebc902

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fbbf2e0e-ffda-49ab-9c8e-7672c1ebc902
Content-Type: application/json

--- request body ---
{"handle":"qa-cfd84afe7d73","password":"****"}

--- response: 200 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-fbbf2e0e-ffda-49ab-9c8e-7672c1ebc902
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 379
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_55b7cc4e-2fdc-4ce0-8868-d9fcc7f2c8ab"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a1434aa0-5c10-418a-b1c0-989bdbb3e35b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a1434aa0-5c10-418a-b1c0-989bdbb3e35b
Content-Type: application/json

--- response: 204 in 35 ms ---
Date: Wed, 09 Dec 2026 15:03:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a1434aa0-5c10-418a-b1c0-989bdbb3e35b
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
correlation: qa-9c2d6b11-3b2f-4b00-81a8-ac52481e6505

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c2d6b11-3b2f-4b00-81a8-ac52481e6505
Content-Type: application/json

--- request body ---
{"handle":"qa-cfd84afe7d73","password":"****"}

--- response: 401 in 13 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9c2d6b11-3b2f-4b00-81a8-ac52481e6505
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 373
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9c2d6b11-3b2f-4b00-81a8-ac52481e6505"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8836fc8f-54c0-4650-ac9d-c5e38656b472

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8836fc8f-54c0-4650-ac9d-c5e38656b472
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8836fc8f-54c0-4650-ac9d-c5e38656b472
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
correlation: qa-3f43aa6a-95b9-402f-bd4d-5cf10f8fea98

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3f43aa6a-95b9-402f-bd4d-5cf10f8fea98
Content-Type: application/json

--- request body ---
{"handle":"qa-43595872baf5","password":"****"}

--- response: 401 in 6 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3f43aa6a-95b9-402f-bd4d-5cf10f8fea98
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 366
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3f43aa6a-95b9-402f-bd4d-5cf10f8fea98"}
```
