# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[7]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 31 | `qa-f2184fed-8cd8-4209-8bd9-b410031f1098` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-0a14e69d-ee7f-44c3-b739-9bfa091fe23d` |
| 3 | `POST /v1/auth/token` | 200 | 31 | `qa-39e90a3f-b01c-4f47-93b4-a43377442f4c` |
| 4 | `POST /v1/conversations` | 201 | 23 | `qa-26b5b0a6-5741-43d4-83d2-6664db4f3717` |
| 5 | `GET /v1/conversations` | 503 | 13 | `qa-6109295c-6e8d-4195-803a-dd7d7520fcc4` |
| 6 | `POST /v1/auth/token` | 200 | 30 | `qa-84913ddf-d6e4-425c-9b48-f1cd07ca1ae6` |
| 7 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-f9db7afe-e3bc-4c46-9115-53f0b67d7be1` |
| 8 | `POST /v1/auth/token` | 401 | 12 | `qa-964683e8-2000-4c9d-9a25-6b144edf8913` |
| 9 | `DELETE /v1/accounts/me` | 204 | 33 | `qa-04cf5c9f-5da6-4cbf-9673-589b3fb2fa25` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-9b4a5864-c1eb-41ae-9dcd-1a7b0129bda4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-f2184fed-8cd8-4209-8bd9-b410031f1098

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f2184fed-8cd8-4209-8bd9-b410031f1098
Content-Type: application/json

--- request body ---
{"handle":"qa-fb17c2f1c39b","displayName":"QA fb17c2f1c39b","password":"****","region":"eu"}

--- response: 201 in 31 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-f2184fed-8cd8-4209-8bd9-b410031f1098
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 497
RateLimit-Reset: 9
Location: /v1/accounts/qa-fb17c2f1c39b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8bb1120e-6d46-4fa7-85c0-f5663e24b55b","handle":"qa-fb17c2f1c39b","displayName":"QA fb17c2f1c39b","region":"eu","role":"user","createdAt":"2026-12-18T08:28:18.652252902Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-0a14e69d-ee7f-44c3-b739-9bfa091fe23d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a14e69d-ee7f-44c3-b739-9bfa091fe23d
Content-Type: application/json

--- request body ---
{"handle":"qa-b7bcaf3aa443","displayName":"QA b7bcaf3aa443","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-0a14e69d-ee7f-44c3-b739-9bfa091fe23d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 488
RateLimit-Reset: 9
Location: /v1/accounts/qa-b7bcaf3aa443
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1e06cee8-d237-4057-8ab8-a20f6143de29","handle":"qa-b7bcaf3aa443","displayName":"QA b7bcaf3aa443","region":"eu","role":"user","createdAt":"2026-12-18T08:28:18.695007445Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-39e90a3f-b01c-4f47-93b4-a43377442f4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39e90a3f-b01c-4f47-93b4-a43377442f4c
Content-Type: application/json

--- request body ---
{"handle":"qa-fb17c2f1c39b","password":"****"}

--- response: 200 in 31 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-39e90a3f-b01c-4f47-93b4-a43377442f4c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 479
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8bb1120e-6d46-4fa7-85c0-f5663e24b55b"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-26b5b0a6-5741-43d4-83d2-6664db4f3717

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26b5b0a6-5741-43d4-83d2-6664db4f3717
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-b7bcaf3aa443","subject":"Error contract","message":"Hi"}

--- response: 201 in 23 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-26b5b0a6-5741-43d4-83d2-6664db4f3717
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
Location: /v1/conversations/cnv_3e6f2d3b-c240-4e62-98e5-186a505c45c0
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3e6f2d3b-c240-4e62-98e5-186a505c45c0","subject":"Error contract","status":"open","region":"eu","participants":["qa-fb17c2f1c39b","qa-b7bcaf3aa443"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-18T08:28:18.771319451Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-6109295c-6e8d-4195-803a-dd7d7520fcc4

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: c5910d50-12e2-4b69-946e-a4869a9537dd
X-Correlation-Id: qa-6109295c-6e8d-4195-803a-dd7d7520fcc4
Content-Type: application/json

--- response: 503 in 13 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6109295c-6e8d-4195-803a-dd7d7520fcc4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-6109295c-6e8d-4195-803a-dd7d7520fcc4"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-84913ddf-d6e4-425c-9b48-f1cd07ca1ae6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-84913ddf-d6e4-425c-9b48-f1cd07ca1ae6
Content-Type: application/json

--- request body ---
{"handle":"qa-b7bcaf3aa443","password":"****"}

--- response: 200 in 30 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-84913ddf-d6e4-425c-9b48-f1cd07ca1ae6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 464
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1e06cee8-d237-4057-8ab8-a20f6143de29"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f9db7afe-e3bc-4c46-9115-53f0b67d7be1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9db7afe-e3bc-4c46-9115-53f0b67d7be1
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f9db7afe-e3bc-4c46-9115-53f0b67d7be1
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
correlation: qa-964683e8-2000-4c9d-9a25-6b144edf8913

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-964683e8-2000-4c9d-9a25-6b144edf8913
Content-Type: application/json

--- request body ---
{"handle":"qa-b7bcaf3aa443","password":"****"}

--- response: 401 in 12 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-964683e8-2000-4c9d-9a25-6b144edf8913
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 460
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-964683e8-2000-4c9d-9a25-6b144edf8913"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-04cf5c9f-5da6-4cbf-9673-589b3fb2fa25

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-04cf5c9f-5da6-4cbf-9673-589b3fb2fa25
Content-Type: application/json

--- response: 204 in 33 ms ---
Date: Fri, 18 Dec 2026 08:28:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-04cf5c9f-5da6-4cbf-9673-589b3fb2fa25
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
correlation: qa-9b4a5864-c1eb-41ae-9dcd-1a7b0129bda4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9b4a5864-c1eb-41ae-9dcd-1a7b0129bda4
Content-Type: application/json

--- request body ---
{"handle":"qa-fb17c2f1c39b","password":"****"}

--- response: 401 in 21 ms ---
Date: Fri, 18 Dec 2026 08:28:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9b4a5864-c1eb-41ae-9dcd-1a7b0129bda4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 448
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9b4a5864-c1eb-41ae-9dcd-1a7b0129bda4"}
```
