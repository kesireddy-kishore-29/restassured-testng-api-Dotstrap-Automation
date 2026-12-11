# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[5]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 66 | `qa-fe655092-4c14-4753-9e86-8efecdc5a499` |
| 2 | `POST /v1/accounts` | 201 | 44 | `qa-103230e6-1fac-42ee-9b38-032920c5dd36` |
| 3 | `POST /v1/auth/token` | 200 | 64 | `qa-c2a36a15-de85-4c55-8946-6dc306666c1b` |
| 4 | `POST /v1/conversations` | 201 | 29 | `qa-74c2b67b-15d2-407b-b6d1-35b960c6a3c6` |
| 5 | `POST /v1/accounts` | 422 | 17 | `qa-d3bcd9ed-6748-4465-b0b4-bfd885f546bb` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-a4c6b43c-b628-423c-9908-eeaed5e4b8d7` |
| 7 | `DELETE /v1/accounts/me` | 204 | 54 | `qa-01072ed1-ad2b-41d3-ba32-c25c21b02685` |
| 8 | `POST /v1/auth/token` | 401 | 31 | `qa-05666e32-4208-4e18-8540-48ae611e73e3` |
| 9 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-bafb0870-9196-4174-aa58-6a4083faa541` |
| 10 | `POST /v1/auth/token` | 401 | 22 | `qa-c440b700-1c13-4247-9c5c-40891b447d2e` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fe655092-4c14-4753-9e86-8efecdc5a499

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe655092-4c14-4753-9e86-8efecdc5a499
Content-Type: application/json

--- request body ---
{"handle":"qa-a82b22200cda","displayName":"QA a82b22200cda","password":"****","region":"eu"}

--- response: 201 in 66 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe655092-4c14-4753-9e86-8efecdc5a499
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 475
RateLimit-Reset: 7
Location: /v1/accounts/qa-a82b22200cda
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a6d77091-2d87-4e4d-992a-d1f1e1a492dc","handle":"qa-a82b22200cda","displayName":"QA a82b22200cda","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.614291533Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-103230e6-1fac-42ee-9b38-032920c5dd36

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-103230e6-1fac-42ee-9b38-032920c5dd36
Content-Type: application/json

--- request body ---
{"handle":"qa-68ad4cff4598","displayName":"QA 68ad4cff4598","password":"****","region":"eu"}

--- response: 201 in 44 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-103230e6-1fac-42ee-9b38-032920c5dd36
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 463
RateLimit-Reset: 7
Location: /v1/accounts/qa-68ad4cff4598
X-Served-Region: eu
Content-Length: 181

{"id":"acc_82dd14c5-44a1-41bd-a2bb-bbb7730e05c0","handle":"qa-68ad4cff4598","displayName":"QA 68ad4cff4598","region":"eu","role":"user","createdAt":"2026-12-04T03:19:54.683685014Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c2a36a15-de85-4c55-8946-6dc306666c1b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2a36a15-de85-4c55-8946-6dc306666c1b
Content-Type: application/json

--- request body ---
{"handle":"qa-a82b22200cda","password":"****"}

--- response: 200 in 64 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2a36a15-de85-4c55-8946-6dc306666c1b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 451
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a6d77091-2d87-4e4d-992a-d1f1e1a492dc"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-74c2b67b-15d2-407b-b6d1-35b960c6a3c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-74c2b67b-15d2-407b-b6d1-35b960c6a3c6
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-68ad4cff4598","subject":"Error contract","message":"Hi"}

--- response: 201 in 29 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-74c2b67b-15d2-407b-b6d1-35b960c6a3c6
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
Location: /v1/conversations/cnv_e5f95b29-d3a9-48c6-a949-00f879558d3d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e5f95b29-d3a9-48c6-a949-00f879558d3d","subject":"Error contract","status":"open","region":"eu","participants":["qa-a82b22200cda","qa-68ad4cff4598"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:54.848831857Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-d3bcd9ed-6748-4465-b0b4-bfd885f546bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d3bcd9ed-6748-4465-b0b4-bfd885f546bb
Content-Type: application/json

--- request body ---
{"handle":"ab","displayName":"Name","password":"****","region":"eu"}

--- response: 422 in 17 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d3bcd9ed-6748-4465-b0b4-bfd885f546bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 445
RateLimit-Reset: 7
Content-Length: 338

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/accounts","correlationId":"qa-d3bcd9ed-6748-4465-b0b4-bfd885f546bb","errors":[{"field":"handle","message":"3-30 characters: a-z, 0-9 and '-', not starting with '-'"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a4c6b43c-b628-423c-9908-eeaed5e4b8d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4c6b43c-b628-423c-9908-eeaed5e4b8d7
Content-Type: application/json

--- request body ---
{"handle":"qa-68ad4cff4598","password":"****"}

--- response: 200 in 28 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-a4c6b43c-b628-423c-9908-eeaed5e4b8d7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 432
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_82dd14c5-44a1-41bd-a2bb-bbb7730e05c0"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-01072ed1-ad2b-41d3-ba32-c25c21b02685

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-01072ed1-ad2b-41d3-ba32-c25c21b02685
Content-Type: application/json

--- response: 204 in 54 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-01072ed1-ad2b-41d3-ba32-c25c21b02685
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
correlation: qa-05666e32-4208-4e18-8540-48ae611e73e3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-05666e32-4208-4e18-8540-48ae611e73e3
Content-Type: application/json

--- request body ---
{"handle":"qa-68ad4cff4598","password":"****"}

--- response: 401 in 31 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-05666e32-4208-4e18-8540-48ae611e73e3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 422
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-05666e32-4208-4e18-8540-48ae611e73e3"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bafb0870-9196-4174-aa58-6a4083faa541

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bafb0870-9196-4174-aa58-6a4083faa541
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bafb0870-9196-4174-aa58-6a4083faa541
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
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-c440b700-1c13-4247-9c5c-40891b447d2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c440b700-1c13-4247-9c5c-40891b447d2e
Content-Type: application/json

--- request body ---
{"handle":"qa-a82b22200cda","password":"****"}

--- response: 401 in 22 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c440b700-1c13-4247-9c5c-40891b447d2e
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c440b700-1c13-4247-9c5c-40891b447d2e"}
```
