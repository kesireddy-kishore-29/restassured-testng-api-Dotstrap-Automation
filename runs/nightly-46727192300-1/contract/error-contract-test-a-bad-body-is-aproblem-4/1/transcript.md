# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[4]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-95bca87c-eb3a-4077-a471-22012c02bca1` |
| 2 | `POST /v1/accounts` | 201 | 72 | `qa-b42903ad-8932-4fa5-aca7-c852c12a889b` |
| 3 | `POST /v1/auth/token` | 200 | 40 | `qa-7c1343f4-eb4e-4dd0-8d67-a12082e0f8b3` |
| 4 | `POST /v1/conversations` | 201 | 20 | `qa-70010c23-3166-42ff-970e-0e0cdc830c92` |
| 5 | `POST /v1/accounts` | 415 | 40 | `qa-07ef8c76-876b-4b24-92a2-3f3971f4683c` |
| 6 | `POST /v1/auth/token` | 200 | 44 | `qa-577b23c0-7d1e-4194-9426-5d593dc49a79` |
| 7 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-f7fa3cde-f63f-4fc7-92fc-909809f6f171` |
| 8 | `POST /v1/auth/token` | 401 | 26 | `qa-9781677a-06cb-4e95-b5e0-58b3e04e84c6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-eba5205a-be4c-4ebd-aec4-aa7da22c3025` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-1f9f115f-c701-4067-8ae9-20d2599eba59` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-95bca87c-eb3a-4077-a471-22012c02bca1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-95bca87c-eb3a-4077-a471-22012c02bca1
Content-Type: application/json

--- request body ---
{"handle":"qa-3710e389e958","displayName":"QA 3710e389e958","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-95bca87c-eb3a-4077-a471-22012c02bca1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 485
RateLimit-Reset: 7
Location: /v1/accounts/qa-3710e389e958
X-Served-Region: eu
Content-Length: 181

{"id":"acc_948a5d1d-9e28-4632-896d-395841621b8f","handle":"qa-3710e389e958","displayName":"QA 3710e389e958","region":"eu","role":"user","createdAt":"2026-12-01T19:31:41.756407832Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b42903ad-8932-4fa5-aca7-c852c12a889b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b42903ad-8932-4fa5-aca7-c852c12a889b
Content-Type: application/json

--- request body ---
{"handle":"qa-9fcaef461377","displayName":"QA 9fcaef461377","password":"****","region":"eu"}

--- response: 201 in 72 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-b42903ad-8932-4fa5-aca7-c852c12a889b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 472
RateLimit-Reset: 7
Location: /v1/accounts/qa-9fcaef461377
X-Served-Region: eu
Content-Length: 181

{"id":"acc_671c97c7-dbed-4a20-9b4b-9e206e73c9f2","handle":"qa-9fcaef461377","displayName":"QA 9fcaef461377","region":"eu","role":"user","createdAt":"2026-12-01T19:31:41.846326457Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-7c1343f4-eb4e-4dd0-8d67-a12082e0f8b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c1343f4-eb4e-4dd0-8d67-a12082e0f8b3
Content-Type: application/json

--- request body ---
{"handle":"qa-3710e389e958","password":"****"}

--- response: 200 in 40 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-7c1343f4-eb4e-4dd0-8d67-a12082e0f8b3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 461
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_948a5d1d-9e28-4632-896d-395841621b8f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-70010c23-3166-42ff-970e-0e0cdc830c92

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-70010c23-3166-42ff-970e-0e0cdc830c92
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9fcaef461377","subject":"Error contract","message":"Hi"}

--- response: 201 in 20 ms ---
Date: Tue, 01 Dec 2026 19:31:41 GMT
Content-Type: application/json
X-Correlation-Id: qa-70010c23-3166-42ff-970e-0e0cdc830c92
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
Location: /v1/conversations/cnv_c815b0e6-12fe-4578-9702-d96d8233ee32
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c815b0e6-12fe-4578-9702-d96d8233ee32","subject":"Error contract","status":"open","region":"eu","participants":["qa-3710e389e958","qa-9fcaef461377"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:41.975896663Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-07ef8c76-876b-4b24-92a2-3f3971f4683c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07ef8c76-876b-4b24-92a2-3f3971f4683c
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 40 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-07ef8c76-876b-4b24-92a2-3f3971f4683c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 447
RateLimit-Reset: 7
Content-Length: 252

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts","correlationId":"qa-07ef8c76-876b-4b24-92a2-3f3971f4683c"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-577b23c0-7d1e-4194-9426-5d593dc49a79

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-577b23c0-7d1e-4194-9426-5d593dc49a79
Content-Type: application/json

--- request body ---
{"handle":"qa-9fcaef461377","password":"****"}

--- response: 200 in 44 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-577b23c0-7d1e-4194-9426-5d593dc49a79
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 433
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_671c97c7-dbed-4a20-9b4b-9e206e73c9f2"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f7fa3cde-f63f-4fc7-92fc-909809f6f171

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f7fa3cde-f63f-4fc7-92fc-909809f6f171
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f7fa3cde-f63f-4fc7-92fc-909809f6f171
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
correlation: qa-9781677a-06cb-4e95-b5e0-58b3e04e84c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9781677a-06cb-4e95-b5e0-58b3e04e84c6
Content-Type: application/json

--- request body ---
{"handle":"qa-9fcaef461377","password":"****"}

--- response: 401 in 26 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9781677a-06cb-4e95-b5e0-58b3e04e84c6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 423
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9781677a-06cb-4e95-b5e0-58b3e04e84c6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-eba5205a-be4c-4ebd-aec4-aa7da22c3025

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eba5205a-be4c-4ebd-aec4-aa7da22c3025
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-eba5205a-be4c-4ebd-aec4-aa7da22c3025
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
correlation: qa-1f9f115f-c701-4067-8ae9-20d2599eba59

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f9f115f-c701-4067-8ae9-20d2599eba59
Content-Type: application/json

--- request body ---
{"handle":"qa-3710e389e958","password":"****"}

--- response: 401 in 14 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-1f9f115f-c701-4067-8ae9-20d2599eba59
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 417
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-1f9f115f-c701-4067-8ae9-20d2599eba59"}
```
