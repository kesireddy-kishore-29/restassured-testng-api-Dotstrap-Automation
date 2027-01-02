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
| 1 | `POST /v1/accounts` | 201 | 18 | `qa-eee94c3d-daaa-4dda-9bed-13601c0ecf29` |
| 2 | `POST /v1/accounts` | 201 | 25 | `qa-547b0ef2-b73e-485a-a9e2-39030f453546` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-9c1b6e38-df6e-4af0-be1e-46e1d7ec5412` |
| 4 | `POST /v1/conversations` | 201 | 29 | `qa-8014a746-9e08-4538-b3e3-38ad1b7c7d69` |
| 5 | `POST /v1/accounts` | 415 | 20 | `qa-a5a6c06e-087d-4c65-a3bc-e16d9df123cb` |
| 6 | `POST /v1/auth/token` | 200 | 18 | `qa-6265acb8-be88-4ff9-9856-73023b7cd240` |
| 7 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-bb54ae16-ce81-4285-9e45-505685b46c4d` |
| 8 | `POST /v1/auth/token` | 401 | 44 | `qa-73f9b52a-6f4d-42fb-a442-e3467cadba0f` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-3a46aee4-0bc0-4803-a386-251d01c352a3` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-e34f10ff-236e-4a62-bbd1-c51088961e39` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-eee94c3d-daaa-4dda-9bed-13601c0ecf29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eee94c3d-daaa-4dda-9bed-13601c0ecf29
Content-Type: application/json

--- request body ---
{"handle":"qa-fe3bcf0910cc","displayName":"QA fe3bcf0910cc","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-eee94c3d-daaa-4dda-9bed-13601c0ecf29
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 507
RateLimit-Reset: 8
Location: /v1/accounts/qa-fe3bcf0910cc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_b3fc241d-3060-42d4-b1ba-5f7d411c1f50","handle":"qa-fe3bcf0910cc","displayName":"QA fe3bcf0910cc","region":"eu","role":"user","createdAt":"2026-12-26T08:47:54.744934302Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-547b0ef2-b73e-485a-a9e2-39030f453546

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-547b0ef2-b73e-485a-a9e2-39030f453546
Content-Type: application/json

--- request body ---
{"handle":"qa-da286a8dc981","displayName":"QA da286a8dc981","password":"****","region":"eu"}

--- response: 201 in 25 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-547b0ef2-b73e-485a-a9e2-39030f453546
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 497
RateLimit-Reset: 8
Location: /v1/accounts/qa-da286a8dc981
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7a10e229-2f6b-4c42-b9cc-959625e1440a","handle":"qa-da286a8dc981","displayName":"QA da286a8dc981","region":"eu","role":"user","createdAt":"2026-12-26T08:47:54.797491057Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-9c1b6e38-df6e-4af0-be1e-46e1d7ec5412

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c1b6e38-df6e-4af0-be1e-46e1d7ec5412
Content-Type: application/json

--- request body ---
{"handle":"qa-fe3bcf0910cc","password":"****"}

--- response: 200 in 28 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-9c1b6e38-df6e-4af0-be1e-46e1d7ec5412
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 490
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_b3fc241d-3060-42d4-b1ba-5f7d411c1f50"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8014a746-9e08-4538-b3e3-38ad1b7c7d69

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8014a746-9e08-4538-b3e3-38ad1b7c7d69
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-da286a8dc981","subject":"Error contract","message":"Hi"}

--- response: 201 in 29 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-8014a746-9e08-4538-b3e3-38ad1b7c7d69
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
Location: /v1/conversations/cnv_99f1e829-8e17-429b-852f-8d6308aba459
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_99f1e829-8e17-429b-852f-8d6308aba459","subject":"Error contract","status":"open","region":"eu","participants":["qa-fe3bcf0910cc","qa-da286a8dc981"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:54.922620934Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-a5a6c06e-087d-4c65-a3bc-e16d9df123cb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5a6c06e-087d-4c65-a3bc-e16d9df123cb
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 20 ms ---
Date: Sat, 26 Dec 2026 08:47:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a5a6c06e-087d-4c65-a3bc-e16d9df123cb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 472
RateLimit-Reset: 8
Content-Length: 252

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts","correlationId":"qa-a5a6c06e-087d-4c65-a3bc-e16d9df123cb"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6265acb8-be88-4ff9-9856-73023b7cd240

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6265acb8-be88-4ff9-9856-73023b7cd240
Content-Type: application/json

--- request body ---
{"handle":"qa-da286a8dc981","password":"****"}

--- response: 200 in 18 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-6265acb8-be88-4ff9-9856-73023b7cd240
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 466
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7a10e229-2f6b-4c42-b9cc-959625e1440a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bb54ae16-ce81-4285-9e45-505685b46c4d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bb54ae16-ce81-4285-9e45-505685b46c4d
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bb54ae16-ce81-4285-9e45-505685b46c4d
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
correlation: qa-73f9b52a-6f4d-42fb-a442-e3467cadba0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-73f9b52a-6f4d-42fb-a442-e3467cadba0f
Content-Type: application/json

--- request body ---
{"handle":"qa-da286a8dc981","password":"****"}

--- response: 401 in 44 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-73f9b52a-6f4d-42fb-a442-e3467cadba0f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 461
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-73f9b52a-6f4d-42fb-a442-e3467cadba0f"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3a46aee4-0bc0-4803-a386-251d01c352a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3a46aee4-0bc0-4803-a386-251d01c352a3
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3a46aee4-0bc0-4803-a386-251d01c352a3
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
correlation: qa-e34f10ff-236e-4a62-bbd1-c51088961e39

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e34f10ff-236e-4a62-bbd1-c51088961e39
Content-Type: application/json

--- request body ---
{"handle":"qa-fe3bcf0910cc","password":"****"}

--- response: 401 in 16 ms ---
Date: Sat, 26 Dec 2026 08:47:55 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e34f10ff-236e-4a62-bbd1-c51088961e39
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 456
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e34f10ff-236e-4a62-bbd1-c51088961e39"}
```
