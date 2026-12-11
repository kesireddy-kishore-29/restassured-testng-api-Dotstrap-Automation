# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/auth/token]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[0]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 41 | `qa-b66023a9-2982-4508-8a86-97cf04dad98c` |
| 2 | `POST /v1/accounts` | 201 | 27 | `qa-f9b00503-c870-487b-85b5-959267bff952` |
| 3 | `POST /v1/auth/token` | 200 | 20 | `qa-d565dc6e-d09e-44bd-9f36-30635aad7714` |
| 4 | `POST /v1/conversations` | 201 | 10 | `qa-131f59de-f67d-4250-9b6c-1f8d16278de8` |
| 5 | `POST /v1/auth/token` | 503 | 8 | `qa-254ee7f5-c8c8-46fb-90cd-5a1056602ad2` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-b7ff8334-78a9-4231-9f1d-33cebfdf3663` |
| 7 | `DELETE /v1/accounts/me` | 204 | 48 | `qa-c1847a39-084b-438f-a7bd-f2ea75f2f312` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-0108f4e1-1663-4872-8d99-1ed57a23bc78` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-616a403d-1d62-44c5-9bc1-86f011db9548` |
| 10 | `POST /v1/auth/token` | 401 | 19 | `qa-64de387a-531c-4bbd-8cc2-cc26e569b82a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-b66023a9-2982-4508-8a86-97cf04dad98c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b66023a9-2982-4508-8a86-97cf04dad98c
Content-Type: application/json

--- request body ---
{"handle":"qa-01361c43533a","displayName":"QA 01361c43533a","password":"****","region":"eu"}

--- response: 201 in 41 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-b66023a9-2982-4508-8a86-97cf04dad98c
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
Location: /v1/accounts/qa-01361c43533a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3d32a1b1-8b0e-451a-829c-058ac60af6e3","handle":"qa-01361c43533a","displayName":"QA 01361c43533a","region":"eu","role":"user","createdAt":"2026-12-05T10:53:48.239794844Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f9b00503-c870-487b-85b5-959267bff952

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9b00503-c870-487b-85b5-959267bff952
Content-Type: application/json

--- request body ---
{"handle":"qa-1ce9db49486a","displayName":"QA 1ce9db49486a","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9b00503-c870-487b-85b5-959267bff952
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
Location: /v1/accounts/qa-1ce9db49486a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e4200122-6768-4f8e-af8c-c069ef82e924","handle":"qa-1ce9db49486a","displayName":"QA 1ce9db49486a","region":"eu","role":"user","createdAt":"2026-12-05T10:53:48.282353926Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d565dc6e-d09e-44bd-9f36-30635aad7714

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d565dc6e-d09e-44bd-9f36-30635aad7714
Content-Type: application/json

--- request body ---
{"handle":"qa-01361c43533a","password":"****"}

--- response: 200 in 20 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-d565dc6e-d09e-44bd-9f36-30635aad7714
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

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3d32a1b1-8b0e-451a-829c-058ac60af6e3"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-131f59de-f67d-4250-9b6c-1f8d16278de8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-131f59de-f67d-4250-9b6c-1f8d16278de8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-1ce9db49486a","subject":"Error contract","message":"Hi"}

--- response: 201 in 10 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/json
X-Correlation-Id: qa-131f59de-f67d-4250-9b6c-1f8d16278de8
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
Location: /v1/conversations/cnv_8f599fd9-f954-4ccf-bcc3-86a7c734910d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_8f599fd9-f954-4ccf-bcc3-86a7c734910d","subject":"Error contract","status":"open","region":"eu","participants":["qa-01361c43533a","qa-1ce9db49486a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:48.347842457Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-254ee7f5-c8c8-46fb-90cd-5a1056602ad2

--- request headers ---
Accept: application/json
X-Fault-Key: 71cec2f5-49b0-491e-82fe-927128fa623d
X-Fault: unavailable-once
X-Correlation-Id: qa-254ee7f5-c8c8-46fb-90cd-5a1056602ad2
Content-Type: application/json

--- request body ---
{"handle":"qa-01361c43533a","password":"****"}

--- response: 503 in 8 ms ---
Date: Sat, 05 Dec 2026 10:53:48 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-254ee7f5-c8c8-46fb-90cd-5a1056602ad2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 258

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/auth/token","correlationId":"qa-254ee7f5-c8c8-46fb-90cd-5a1056602ad2"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b7ff8334-78a9-4231-9f1d-33cebfdf3663

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b7ff8334-78a9-4231-9f1d-33cebfdf3663
Content-Type: application/json

--- request body ---
{"handle":"qa-1ce9db49486a","password":"****"}

--- response: 200 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-b7ff8334-78a9-4231-9f1d-33cebfdf3663
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 522
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e4200122-6768-4f8e-af8c-c069ef82e924"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c1847a39-084b-438f-a7bd-f2ea75f2f312

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1847a39-084b-438f-a7bd-f2ea75f2f312
Content-Type: application/json

--- response: 204 in 48 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c1847a39-084b-438f-a7bd-f2ea75f2f312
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
correlation: qa-0108f4e1-1663-4872-8d99-1ed57a23bc78

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0108f4e1-1663-4872-8d99-1ed57a23bc78
Content-Type: application/json

--- request body ---
{"handle":"qa-1ce9db49486a","password":"****"}

--- response: 401 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0108f4e1-1663-4872-8d99-1ed57a23bc78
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0108f4e1-1663-4872-8d99-1ed57a23bc78"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-616a403d-1d62-44c5-9bc1-86f011db9548

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-616a403d-1d62-44c5-9bc1-86f011db9548
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-616a403d-1d62-44c5-9bc1-86f011db9548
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
correlation: qa-64de387a-531c-4bbd-8cc2-cc26e569b82a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64de387a-531c-4bbd-8cc2-cc26e569b82a
Content-Type: application/json

--- request body ---
{"handle":"qa-01361c43533a","password":"****"}

--- response: 401 in 19 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-64de387a-531c-4bbd-8cc2-cc26e569b82a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 494
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-64de387a-531c-4bbd-8cc2-cc26e569b82a"}
```
