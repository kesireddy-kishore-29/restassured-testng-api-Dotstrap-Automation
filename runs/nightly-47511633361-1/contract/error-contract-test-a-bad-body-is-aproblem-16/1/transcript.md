# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/credits/purchases, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[16]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-b708de5a-6cee-43b3-9b9c-1b7345912b9b` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-7db1f689-e12c-4226-b93f-9858d61d078e` |
| 3 | `POST /v1/auth/token` | 200 | 9 | `qa-4e019a98-4bc8-4755-a25c-8f80dc0ade66` |
| 4 | `POST /v1/conversations` | 201 | 8 | `qa-121fb856-2cd8-4a7d-a823-b5d1dff50a7b` |
| 5 | `POST /v1/credits/purchases` | 415 | 11 | `qa-475ebbe2-8b47-4d0b-a572-8dd26b44a19e` |
| 6 | `POST /v1/auth/token` | 200 | 11 | `qa-c971bf53-a859-4c9f-a7f4-191c662b6d9c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-e5f6e856-5da0-44b6-b290-98c8998a93d8` |
| 8 | `POST /v1/auth/token` | 401 | 6 | `qa-7c085743-beaa-4e80-bcce-39f1660b96d5` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-a08cc4b8-a01a-40b3-9b67-0d1879f20ada` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-23fbb511-9775-46de-847b-c7882b444051` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b708de5a-6cee-43b3-9b9c-1b7345912b9b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b708de5a-6cee-43b3-9b9c-1b7345912b9b
Content-Type: application/json

--- request body ---
{"handle":"qa-56d2003be0e6","displayName":"QA 56d2003be0e6","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-b708de5a-6cee-43b3-9b9c-1b7345912b9b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 312
RateLimit-Reset: 7
Location: /v1/accounts/qa-56d2003be0e6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_91858513-33a4-4ab6-822b-a76703685ca7","handle":"qa-56d2003be0e6","displayName":"QA 56d2003be0e6","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.863685470Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7db1f689-e12c-4226-b93f-9858d61d078e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7db1f689-e12c-4226-b93f-9858d61d078e
Content-Type: application/json

--- request body ---
{"handle":"qa-f05d7148ba1d","displayName":"QA f05d7148ba1d","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-7db1f689-e12c-4226-b93f-9858d61d078e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 308
RateLimit-Reset: 7
Location: /v1/accounts/qa-f05d7148ba1d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_65c2513f-824f-4cb2-b00f-3b14dd67cae9","handle":"qa-f05d7148ba1d","displayName":"QA f05d7148ba1d","region":"eu","role":"user","createdAt":"2026-12-05T10:53:50.900065874Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4e019a98-4bc8-4755-a25c-8f80dc0ade66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4e019a98-4bc8-4755-a25c-8f80dc0ade66
Content-Type: application/json

--- request body ---
{"handle":"qa-56d2003be0e6","password":"****"}

--- response: 200 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-4e019a98-4bc8-4755-a25c-8f80dc0ade66
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 305
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_91858513-33a4-4ab6-822b-a76703685ca7"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-121fb856-2cd8-4a7d-a823-b5d1dff50a7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-121fb856-2cd8-4a7d-a823-b5d1dff50a7b
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-f05d7148ba1d","subject":"Error contract","message":"Hi"}

--- response: 201 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-121fb856-2cd8-4a7d-a823-b5d1dff50a7b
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
Location: /v1/conversations/cnv_9e984503-2649-40dd-9318-346c10caeb1c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9e984503-2649-40dd-9318-346c10caeb1c","subject":"Error contract","status":"open","region":"eu","participants":["qa-56d2003be0e6","qa-f05d7148ba1d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:50.929177065Z"}
```

## 5. POST /v1/credits/purchases

```text
#5 POST http://localhost:7070/v1/credits/purchases
correlation: qa-475ebbe2-8b47-4d0b-a572-8dd26b44a19e

--- request headers ---
Accept: application/json
Idempotency-Key: qa-10ef6dbe763045679c8e7284060c261e
X-Correlation-Id: qa-475ebbe2-8b47-4d0b-a572-8dd26b44a19e
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-475ebbe2-8b47-4d0b-a572-8dd26b44a19e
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
Content-Length: 261

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/credits/purchases","correlationId":"qa-475ebbe2-8b47-4d0b-a572-8dd26b44a19e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-c971bf53-a859-4c9f-a7f4-191c662b6d9c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c971bf53-a859-4c9f-a7f4-191c662b6d9c
Content-Type: application/json

--- request body ---
{"handle":"qa-f05d7148ba1d","password":"****"}

--- response: 200 in 11 ms ---
Date: Sat, 05 Dec 2026 10:53:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-c971bf53-a859-4c9f-a7f4-191c662b6d9c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 298
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_65c2513f-824f-4cb2-b00f-3b14dd67cae9"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e5f6e856-5da0-44b6-b290-98c8998a93d8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e5f6e856-5da0-44b6-b290-98c8998a93d8
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e5f6e856-5da0-44b6-b290-98c8998a93d8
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
correlation: qa-7c085743-beaa-4e80-bcce-39f1660b96d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7c085743-beaa-4e80-bcce-39f1660b96d5
Content-Type: application/json

--- request body ---
{"handle":"qa-f05d7148ba1d","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7c085743-beaa-4e80-bcce-39f1660b96d5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 294
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7c085743-beaa-4e80-bcce-39f1660b96d5"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a08cc4b8-a01a-40b3-9b67-0d1879f20ada

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a08cc4b8-a01a-40b3-9b67-0d1879f20ada
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a08cc4b8-a01a-40b3-9b67-0d1879f20ada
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
correlation: qa-23fbb511-9775-46de-847b-c7882b444051

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23fbb511-9775-46de-847b-c7882b444051
Content-Type: application/json

--- request body ---
{"handle":"qa-56d2003be0e6","password":"****"}

--- response: 401 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-23fbb511-9775-46de-847b-c7882b444051
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 292
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-23fbb511-9775-46de-847b-c7882b444051"}
```
