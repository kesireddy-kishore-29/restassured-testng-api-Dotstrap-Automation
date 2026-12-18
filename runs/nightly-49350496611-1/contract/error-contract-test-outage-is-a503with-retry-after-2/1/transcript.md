# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[2]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 13 | `qa-b4513f39-c1f1-44f2-b543-4a12b27c90be` |
| 2 | `POST /v1/accounts` | 201 | 87 | `qa-89d93c13-c568-489e-a860-96fd36c3ff5f` |
| 3 | `POST /v1/auth/token` | 200 | 77 | `qa-98caf46d-5593-432c-8f38-1d94a3d077cc` |
| 4 | `POST /v1/conversations` | 201 | 22 | `qa-a638cda5-0546-4fd2-b3a6-33600ad79fa0` |
| 5 | `GET /v1/accounts/me` | 503 | 22 | `qa-d8c2d58e-ab8e-4afb-9083-863a82a2ab84` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-5c24c6a1-a0ff-43fe-96e0-7993702a801b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 31 | `qa-a4f0367b-dcba-4fe2-8d3c-0bed7d28a1fb` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-229a5480-70ff-4f52-af5b-7fc6e33e1129` |
| 9 | `DELETE /v1/accounts/me` | 204 | 59 | `qa-188a0dee-b548-4871-a85b-f58de7f2da06` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-2f5bb801-6bfe-4963-841b-7f7e0ef65cdd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b4513f39-c1f1-44f2-b543-4a12b27c90be

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4513f39-c1f1-44f2-b543-4a12b27c90be
Content-Type: application/json

--- request body ---
{"handle":"qa-6616b6207417","displayName":"QA 6616b6207417","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-b4513f39-c1f1-44f2-b543-4a12b27c90be
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 572
RateLimit-Reset: 10
Location: /v1/accounts/qa-6616b6207417
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5628e210-205b-4695-a1ca-e02ecdebcd00","handle":"qa-6616b6207417","displayName":"QA 6616b6207417","region":"eu","role":"user","createdAt":"2026-12-14T17:40:22.921652683Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-89d93c13-c568-489e-a860-96fd36c3ff5f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-89d93c13-c568-489e-a860-96fd36c3ff5f
Content-Type: application/json

--- request body ---
{"handle":"qa-3556a947e719","displayName":"QA 3556a947e719","password":"****","region":"eu"}

--- response: 201 in 87 ms ---
Date: Mon, 14 Dec 2026 17:40:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-89d93c13-c568-489e-a860-96fd36c3ff5f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 561
RateLimit-Reset: 10
Location: /v1/accounts/qa-3556a947e719
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f63c8c69-8d8d-43db-ae62-d4c6712827b4","handle":"qa-3556a947e719","displayName":"QA 3556a947e719","region":"eu","role":"user","createdAt":"2026-12-14T17:40:22.963428567Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-98caf46d-5593-432c-8f38-1d94a3d077cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-98caf46d-5593-432c-8f38-1d94a3d077cc
Content-Type: application/json

--- request body ---
{"handle":"qa-6616b6207417","password":"****"}

--- response: 200 in 77 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-98caf46d-5593-432c-8f38-1d94a3d077cc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 538
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5628e210-205b-4695-a1ca-e02ecdebcd00"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a638cda5-0546-4fd2-b3a6-33600ad79fa0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a638cda5-0546-4fd2-b3a6-33600ad79fa0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-3556a947e719","subject":"Error contract","message":"Hi"}

--- response: 201 in 22 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-a638cda5-0546-4fd2-b3a6-33600ad79fa0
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
Location: /v1/conversations/cnv_92eb22b2-ecd5-46f1-a2e0-27eb5f248cae
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_92eb22b2-ecd5-46f1-a2e0-27eb5f248cae","subject":"Error contract","status":"open","region":"eu","participants":["qa-6616b6207417","qa-3556a947e719"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:23.151409360Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-d8c2d58e-ab8e-4afb-9083-863a82a2ab84

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: ceb8d1c3-0044-4baf-ba3b-e5171c9f2675
X-Correlation-Id: qa-d8c2d58e-ab8e-4afb-9083-863a82a2ab84
Content-Type: application/json

--- response: 503 in 22 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d8c2d58e-ab8e-4afb-9083-863a82a2ab84
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-d8c2d58e-ab8e-4afb-9083-863a82a2ab84"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5c24c6a1-a0ff-43fe-96e0-7993702a801b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5c24c6a1-a0ff-43fe-96e0-7993702a801b
Content-Type: application/json

--- request body ---
{"handle":"qa-3556a947e719","password":"****"}

--- response: 200 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-5c24c6a1-a0ff-43fe-96e0-7993702a801b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 524
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f63c8c69-8d8d-43db-ae62-d4c6712827b4"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a4f0367b-dcba-4fe2-8d3c-0bed7d28a1fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4f0367b-dcba-4fe2-8d3c-0bed7d28a1fb
Content-Type: application/json

--- response: 204 in 31 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a4f0367b-dcba-4fe2-8d3c-0bed7d28a1fb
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
correlation: qa-229a5480-70ff-4f52-af5b-7fc6e33e1129

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-229a5480-70ff-4f52-af5b-7fc6e33e1129
Content-Type: application/json

--- request body ---
{"handle":"qa-3556a947e719","password":"****"}

--- response: 401 in 21 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-229a5480-70ff-4f52-af5b-7fc6e33e1129
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 514
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-229a5480-70ff-4f52-af5b-7fc6e33e1129"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-188a0dee-b548-4871-a85b-f58de7f2da06

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-188a0dee-b548-4871-a85b-f58de7f2da06
Content-Type: application/json

--- response: 204 in 59 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: text/plain
X-Correlation-Id: qa-188a0dee-b548-4871-a85b-f58de7f2da06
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
correlation: qa-2f5bb801-6bfe-4963-841b-7f7e0ef65cdd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2f5bb801-6bfe-4963-841b-7f7e0ef65cdd
Content-Type: application/json

--- request body ---
{"handle":"qa-6616b6207417","password":"****"}

--- response: 401 in 18 ms ---
Date: Mon, 14 Dec 2026 17:40:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2f5bb801-6bfe-4963-841b-7f7e0ef65cdd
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2f5bb801-6bfe-4963-841b-7f7e0ef65cdd"}
```
