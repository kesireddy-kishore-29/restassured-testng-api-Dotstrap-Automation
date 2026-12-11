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
| 1 | `POST /v1/accounts` | 201 | 47 | `qa-3e555394-aa01-4aa0-bf85-04ee3314a0b8` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-7666d077-a28d-4160-ab3a-132fb0366a40` |
| 3 | `POST /v1/auth/token` | 200 | 28 | `qa-efd2bc1e-4677-4bf6-8113-530e0521a509` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-8753c150-f5b8-4079-965b-7937e05f87f1` |
| 5 | `POST /v1/accounts` | 415 | 14 | `qa-0806edfa-8976-46f7-a318-30c742f76488` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-3e7e9a45-478c-438b-9106-b91088ec68a3` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-79ff9280-9961-4db6-9856-05d46e5d4b7e` |
| 8 | `POST /v1/auth/token` | 401 | 6 | `qa-471190c2-120b-45cf-9692-0111fc9091a6` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-f8d79f10-37ec-4e4f-8819-52142ba8ee57` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-07453d72-0a8a-4612-9114-9a581f76cd42` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-3e555394-aa01-4aa0-bf85-04ee3314a0b8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e555394-aa01-4aa0-bf85-04ee3314a0b8
Content-Type: application/json

--- request body ---
{"handle":"qa-b8acd918e5ca","displayName":"QA b8acd918e5ca","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e555394-aa01-4aa0-bf85-04ee3314a0b8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 477
RateLimit-Reset: 8
Location: /v1/accounts/qa-b8acd918e5ca
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ce55d6d2-e980-4dba-a667-ade934076caa","handle":"qa-b8acd918e5ca","displayName":"QA b8acd918e5ca","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.509723136Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7666d077-a28d-4160-ab3a-132fb0366a40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7666d077-a28d-4160-ab3a-132fb0366a40
Content-Type: application/json

--- request body ---
{"handle":"qa-285661ec0bf5","displayName":"QA 285661ec0bf5","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-7666d077-a28d-4160-ab3a-132fb0366a40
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
Location: /v1/accounts/qa-285661ec0bf5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d2ca07a9-8ed4-4ebd-8202-279b08e9cdef","handle":"qa-285661ec0bf5","displayName":"QA 285661ec0bf5","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.565729139Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-efd2bc1e-4677-4bf6-8113-530e0521a509

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-efd2bc1e-4677-4bf6-8113-530e0521a509
Content-Type: application/json

--- request body ---
{"handle":"qa-b8acd918e5ca","password":"****"}

--- response: 200 in 28 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-efd2bc1e-4677-4bf6-8113-530e0521a509
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 455
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ce55d6d2-e980-4dba-a667-ade934076caa"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8753c150-f5b8-4079-965b-7937e05f87f1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8753c150-f5b8-4079-965b-7937e05f87f1
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-285661ec0bf5","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-8753c150-f5b8-4079-965b-7937e05f87f1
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
Location: /v1/conversations/cnv_f46997ae-ecc8-4871-b5e7-55bce9dcb781
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f46997ae-ecc8-4871-b5e7-55bce9dcb781","subject":"Error contract","status":"open","region":"eu","participants":["qa-b8acd918e5ca","qa-285661ec0bf5"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:49.646615482Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-0806edfa-8976-46f7-a318-30c742f76488

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0806edfa-8976-46f7-a318-30c742f76488
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0806edfa-8976-46f7-a318-30c742f76488
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 446
RateLimit-Reset: 8
Content-Length: 252

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/accounts","correlationId":"qa-0806edfa-8976-46f7-a318-30c742f76488"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-3e7e9a45-478c-438b-9106-b91088ec68a3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e7e9a45-478c-438b-9106-b91088ec68a3
Content-Type: application/json

--- request body ---
{"handle":"qa-285661ec0bf5","password":"****"}

--- response: 200 in 32 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e7e9a45-478c-438b-9106-b91088ec68a3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 434
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d2ca07a9-8ed4-4ebd-8202-279b08e9cdef"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-79ff9280-9961-4db6-9856-05d46e5d4b7e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79ff9280-9961-4db6-9856-05d46e5d4b7e
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-79ff9280-9961-4db6-9856-05d46e5d4b7e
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
correlation: qa-471190c2-120b-45cf-9692-0111fc9091a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-471190c2-120b-45cf-9692-0111fc9091a6
Content-Type: application/json

--- request body ---
{"handle":"qa-285661ec0bf5","password":"****"}

--- response: 401 in 6 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-471190c2-120b-45cf-9692-0111fc9091a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 425
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-471190c2-120b-45cf-9692-0111fc9091a6"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f8d79f10-37ec-4e4f-8819-52142ba8ee57

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f8d79f10-37ec-4e4f-8819-52142ba8ee57
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f8d79f10-37ec-4e4f-8819-52142ba8ee57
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
correlation: qa-07453d72-0a8a-4612-9114-9a581f76cd42

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-07453d72-0a8a-4612-9114-9a581f76cd42
Content-Type: application/json

--- request body ---
{"handle":"qa-b8acd918e5ca","password":"****"}

--- response: 401 in 14 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-07453d72-0a8a-4612-9114-9a581f76cd42
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 416
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-07453d72-0a8a-4612-9114-9a581f76cd42"}
```
