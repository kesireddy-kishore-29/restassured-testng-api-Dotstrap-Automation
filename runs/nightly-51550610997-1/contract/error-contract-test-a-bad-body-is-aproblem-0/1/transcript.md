# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[0]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 487 | `qa-386aa7d7-dbc6-4eba-97a5-551b56715b5e` |
| 2 | `POST /v1/accounts` | 201 | 36 | `qa-35cf1325-75f1-48ff-a63d-cdeae0461597` |
| 3 | `POST /v1/auth/token` | 200 | 67 | `qa-22fb0b64-3e39-4075-aae4-c3c16aa9bd61` |
| 4 | `POST /v1/conversations` | 201 | 68 | `qa-493d19cb-d5b2-46e8-b16c-0275dbdd5484` |
| 5 | `POST /v1/auth/token` | 400 | 41 | `qa-b7348dfe-b18e-477c-bcd5-437a3e6b2b8e` |
| 6 | `POST /v1/auth/token` | 200 | 44 | `qa-a04ae3e7-f3c8-4a43-9690-3c4b3db0b2d5` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-b276e449-2364-42c9-95fe-d4598e05b674` |
| 8 | `POST /v1/auth/token` | 401 | 27 | `qa-6d8cc8b2-5e1d-402b-b2ee-71e3999d0769` |
| 9 | `DELETE /v1/accounts/me` | 204 | 39 | `qa-694b0c87-33f4-4e42-be94-5ad9a4df51d9` |
| 10 | `POST /v1/auth/token` | 401 | 31 | `qa-16ee7092-a789-46e3-8657-f3637ab1f9ae` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-386aa7d7-dbc6-4eba-97a5-551b56715b5e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-386aa7d7-dbc6-4eba-97a5-551b56715b5e
Content-Type: application/json

--- request body ---
{"handle":"qa-f2635ee29567","displayName":"QA f2635ee29567","password":"****","region":"eu"}

--- response: 201 in 487 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-386aa7d7-dbc6-4eba-97a5-551b56715b5e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 598
RateLimit-Reset: 10
Location: /v1/accounts/qa-f2635ee29567
X-Served-Region: eu
Content-Length: 181

{"id":"acc_14b4ce6b-8991-4dc5-a991-6f1ef62c5215","handle":"qa-f2635ee29567","displayName":"QA f2635ee29567","region":"eu","role":"user","createdAt":"2026-12-24T08:59:17.458044950Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-35cf1325-75f1-48ff-a63d-cdeae0461597

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35cf1325-75f1-48ff-a63d-cdeae0461597
Content-Type: application/json

--- request body ---
{"handle":"qa-ca2e49fee4cb","displayName":"QA ca2e49fee4cb","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-35cf1325-75f1-48ff-a63d-cdeae0461597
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
Location: /v1/accounts/qa-ca2e49fee4cb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_fd2d73b0-8bf1-432e-9c16-53ba44b4d6ce","handle":"qa-ca2e49fee4cb","displayName":"QA ca2e49fee4cb","region":"eu","role":"user","createdAt":"2026-12-24T08:59:17.862649850Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-22fb0b64-3e39-4075-aae4-c3c16aa9bd61

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-22fb0b64-3e39-4075-aae4-c3c16aa9bd61
Content-Type: application/json

--- request body ---
{"handle":"qa-f2635ee29567","password":"****"}

--- response: 200 in 67 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-22fb0b64-3e39-4075-aae4-c3c16aa9bd61
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 564
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_14b4ce6b-8991-4dc5-a991-6f1ef62c5215"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-493d19cb-d5b2-46e8-b16c-0275dbdd5484

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-493d19cb-d5b2-46e8-b16c-0275dbdd5484
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-ca2e49fee4cb","subject":"Error contract","message":"Hi"}

--- response: 201 in 68 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-493d19cb-d5b2-46e8-b16c-0275dbdd5484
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
Location: /v1/conversations/cnv_5130821e-541c-40f9-9cbc-b2b0787042d3
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5130821e-541c-40f9-9cbc-b2b0787042d3","subject":"Error contract","status":"open","region":"eu","participants":["qa-f2635ee29567","qa-ca2e49fee4cb"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:18.094876012Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-b7348dfe-b18e-477c-bcd5-437a3e6b2b8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7348dfe-b18e-477c-bcd5-437a3e6b2b8e
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 41 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b7348dfe-b18e-477c-bcd5-437a3e6b2b8e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 555
RateLimit-Reset: 10
Content-Length: 255

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/auth/token","correlationId":"qa-b7348dfe-b18e-477c-bcd5-437a3e6b2b8e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a04ae3e7-f3c8-4a43-9690-3c4b3db0b2d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a04ae3e7-f3c8-4a43-9690-3c4b3db0b2d5
Content-Type: application/json

--- request body ---
{"handle":"qa-ca2e49fee4cb","password":"****"}

--- response: 200 in 44 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-a04ae3e7-f3c8-4a43-9690-3c4b3db0b2d5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 545
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_fd2d73b0-8bf1-432e-9c16-53ba44b4d6ce"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b276e449-2364-42c9-95fe-d4598e05b674

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b276e449-2364-42c9-95fe-d4598e05b674
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b276e449-2364-42c9-95fe-d4598e05b674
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
correlation: qa-6d8cc8b2-5e1d-402b-b2ee-71e3999d0769

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d8cc8b2-5e1d-402b-b2ee-71e3999d0769
Content-Type: application/json

--- request body ---
{"handle":"qa-ca2e49fee4cb","password":"****"}

--- response: 401 in 27 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6d8cc8b2-5e1d-402b-b2ee-71e3999d0769
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 535
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6d8cc8b2-5e1d-402b-b2ee-71e3999d0769"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-694b0c87-33f4-4e42-be94-5ad9a4df51d9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-694b0c87-33f4-4e42-be94-5ad9a4df51d9
Content-Type: application/json

--- response: 204 in 39 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-694b0c87-33f4-4e42-be94-5ad9a4df51d9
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
correlation: qa-16ee7092-a789-46e3-8657-f3637ab1f9ae

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16ee7092-a789-46e3-8657-f3637ab1f9ae
Content-Type: application/json

--- request body ---
{"handle":"qa-f2635ee29567","password":"****"}

--- response: 401 in 31 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-16ee7092-a789-46e3-8657-f3637ab1f9ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 521
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-16ee7092-a789-46e3-8657-f3637ab1f9ae"}
```
