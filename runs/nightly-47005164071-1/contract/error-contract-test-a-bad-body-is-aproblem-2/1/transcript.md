# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 41 | `qa-d0793a6c-cfce-4bdb-8552-9f695c30756d` |
| 2 | `POST /v1/accounts` | 201 | 36 | `qa-6fff5361-bf9b-4de6-867d-d708456f15a6` |
| 3 | `POST /v1/auth/token` | 200 | 29 | `qa-69d9cac1-c0a5-45bd-a129-e1093746cb8a` |
| 4 | `POST /v1/conversations` | 201 | 34 | `qa-a0d9732d-4b37-43e6-986c-5aa59b9f7b29` |
| 5 | `POST /v1/auth/token` | 422 | 28 | `qa-690e57b2-5de4-4481-ba3c-3e3c784c8409` |
| 6 | `POST /v1/auth/token` | 200 | 18 | `qa-e3306390-214c-4584-812f-b844b9fbbb8e` |
| 7 | `DELETE /v1/accounts/me` | 204 | 25 | `qa-5399c0b2-1d77-4dad-b1bf-b1e34a0d58a5` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-c7666089-b2c3-41d0-a837-9d11af02308d` |
| 9 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-82eb792e-d859-4c53-aafb-fee8c9d36a4a` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-47dd7141-ee5e-4d66-9afb-a8ace986ca9d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d0793a6c-cfce-4bdb-8552-9f695c30756d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0793a6c-cfce-4bdb-8552-9f695c30756d
Content-Type: application/json

--- request body ---
{"handle":"qa-68d1cbc12bb8","displayName":"QA 68d1cbc12bb8","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0793a6c-cfce-4bdb-8552-9f695c30756d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 10
Location: /v1/accounts/qa-68d1cbc12bb8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d7633720-fe8d-43f6-885b-526fe324af94","handle":"qa-68d1cbc12bb8","displayName":"QA 68d1cbc12bb8","region":"eu","role":"user","createdAt":"2026-12-03T00:40:39.922646278Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6fff5361-bf9b-4de6-867d-d708456f15a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6fff5361-bf9b-4de6-867d-d708456f15a6
Content-Type: application/json

--- request body ---
{"handle":"qa-41e3e263fb72","displayName":"QA 41e3e263fb72","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-6fff5361-bf9b-4de6-867d-d708456f15a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 10
Location: /v1/accounts/qa-41e3e263fb72
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f69fb90d-4954-4192-9dba-7c188de30eed","handle":"qa-41e3e263fb72","displayName":"QA 41e3e263fb72","region":"eu","role":"user","createdAt":"2026-12-03T00:40:39.963062426Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-69d9cac1-c0a5-45bd-a129-e1093746cb8a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69d9cac1-c0a5-45bd-a129-e1093746cb8a
Content-Type: application/json

--- request body ---
{"handle":"qa-68d1cbc12bb8","password":"****"}

--- response: 200 in 29 ms ---
Date: Thu, 03 Dec 2026 00:40:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-69d9cac1-c0a5-45bd-a129-e1093746cb8a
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d7633720-fe8d-43f6-885b-526fe324af94"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a0d9732d-4b37-43e6-986c-5aa59b9f7b29

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0d9732d-4b37-43e6-986c-5aa59b9f7b29
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-41e3e263fb72","subject":"Error contract","message":"Hi"}

--- response: 201 in 34 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-a0d9732d-4b37-43e6-986c-5aa59b9f7b29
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
Location: /v1/conversations/cnv_42502121-5bc8-431c-aec7-6d16f6713bc0
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_42502121-5bc8-431c-aec7-6d16f6713bc0","subject":"Error contract","status":"open","region":"eu","participants":["qa-68d1cbc12bb8","qa-41e3e263fb72"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-03T00:40:40.046898415Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-690e57b2-5de4-4481-ba3c-3e3c784c8409

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-690e57b2-5de4-4481-ba3c-3e3c784c8409
Content-Type: application/json

--- request body ---
{"handle":"qa-68d1cbc12bb8","password":"****","ttlSeconds":0}

--- response: 422 in 28 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-690e57b2-5de4-4481-ba3c-3e3c784c8409
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 540
RateLimit-Reset: 10
Content-Length: 294

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/auth/token","correlationId":"qa-690e57b2-5de4-4481-ba3c-3e3c784c8409","errors":[{"field":"ttlSeconds","message":"1-3600"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e3306390-214c-4584-812f-b844b9fbbb8e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3306390-214c-4584-812f-b844b9fbbb8e
Content-Type: application/json

--- request body ---
{"handle":"qa-41e3e263fb72","password":"****"}

--- response: 200 in 18 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3306390-214c-4584-812f-b844b9fbbb8e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 507
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f69fb90d-4954-4192-9dba-7c188de30eed"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5399c0b2-1d77-4dad-b1bf-b1e34a0d58a5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5399c0b2-1d77-4dad-b1bf-b1e34a0d58a5
Content-Type: application/json

--- response: 204 in 25 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5399c0b2-1d77-4dad-b1bf-b1e34a0d58a5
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
correlation: qa-c7666089-b2c3-41d0-a837-9d11af02308d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c7666089-b2c3-41d0-a837-9d11af02308d
Content-Type: application/json

--- request body ---
{"handle":"qa-41e3e263fb72","password":"****"}

--- response: 401 in 19 ms ---
Date: Thu, 03 Dec 2026 00:40:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c7666089-b2c3-41d0-a837-9d11af02308d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 495
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c7666089-b2c3-41d0-a837-9d11af02308d"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-82eb792e-d859-4c53-aafb-fee8c9d36a4a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-82eb792e-d859-4c53-aafb-fee8c9d36a4a
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: text/plain
X-Correlation-Id: qa-82eb792e-d859-4c53-aafb-fee8c9d36a4a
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
correlation: qa-47dd7141-ee5e-4d66-9afb-a8ace986ca9d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-47dd7141-ee5e-4d66-9afb-a8ace986ca9d
Content-Type: application/json

--- request body ---
{"handle":"qa-68d1cbc12bb8","password":"****"}

--- response: 401 in 16 ms ---
Date: Thu, 03 Dec 2026 00:40:41 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-47dd7141-ee5e-4d66-9afb-a8ace986ca9d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 474
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-47dd7141-ee5e-4d66-9afb-a8ace986ca9d"}
```
