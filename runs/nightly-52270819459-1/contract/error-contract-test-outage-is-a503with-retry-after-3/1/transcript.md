# Transcript: Every operation answers an outage with a 503 problem and Retry-After [PATCH /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[3]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 470 | `qa-02b94af4-186f-4ecd-906e-7d5f798e6f2e` |
| 2 | `POST /v1/accounts` | 201 | 45 | `qa-8826fbf9-3200-421b-bb98-5940ef1cff11` |
| 3 | `POST /v1/auth/token` | 200 | 49 | `qa-79d1254c-726f-4d1b-9be3-5eaed72bd7dd` |
| 4 | `POST /v1/conversations` | 201 | 70 | `qa-f9e01f33-0386-4202-9801-9fda6b51cc7c` |
| 5 | `PATCH /v1/accounts/me` | 503 | 21 | `qa-dbfa6699-7d0e-4bd2-9f6d-696e62e0fbc8` |
| 6 | `POST /v1/auth/token` | 200 | 47 | `qa-4be272c8-f6e5-4984-aad8-48b1aa4536fa` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-ca4523f0-6bc4-43e3-b507-94fefce39ec8` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-c2dbb8c1-3b77-4a52-92be-ee67d3472189` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-5f08d1bf-09d1-4d22-8f12-6d47f530d04d` |
| 10 | `POST /v1/auth/token` | 401 | 26 | `qa-6064aa85-b866-472d-97c8-f7d22d49a460` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-02b94af4-186f-4ecd-906e-7d5f798e6f2e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02b94af4-186f-4ecd-906e-7d5f798e6f2e
Content-Type: application/json

--- request body ---
{"handle":"qa-64f2064c267d","displayName":"QA 64f2064c267d","password":"****","region":"eu"}

--- response: 201 in 470 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-02b94af4-186f-4ecd-906e-7d5f798e6f2e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 585
RateLimit-Reset: 10
Location: /v1/accounts/qa-64f2064c267d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e4508703-2efa-444f-9bc4-25953e741926","handle":"qa-64f2064c267d","displayName":"QA 64f2064c267d","region":"eu","role":"user","createdAt":"2026-12-28T09:57:22.970323984Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8826fbf9-3200-421b-bb98-5940ef1cff11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8826fbf9-3200-421b-bb98-5940ef1cff11
Content-Type: application/json

--- request body ---
{"handle":"qa-5dd1cb593714","displayName":"QA 5dd1cb593714","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-8826fbf9-3200-421b-bb98-5940ef1cff11
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 581
RateLimit-Reset: 10
Location: /v1/accounts/qa-5dd1cb593714
X-Served-Region: eu
Content-Length: 181

{"id":"acc_779fbab1-7627-4f02-98b8-cfb9f4afba38","handle":"qa-5dd1cb593714","displayName":"QA 5dd1cb593714","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.342308863Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-79d1254c-726f-4d1b-9be3-5eaed72bd7dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79d1254c-726f-4d1b-9be3-5eaed72bd7dd
Content-Type: application/json

--- request body ---
{"handle":"qa-64f2064c267d","password":"****"}

--- response: 200 in 49 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-79d1254c-726f-4d1b-9be3-5eaed72bd7dd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 570
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e4508703-2efa-444f-9bc4-25953e741926"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-f9e01f33-0386-4202-9801-9fda6b51cc7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9e01f33-0386-4202-9801-9fda6b51cc7c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5dd1cb593714","subject":"Error contract","message":"Hi"}

--- response: 201 in 70 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-f9e01f33-0386-4202-9801-9fda6b51cc7c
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
Location: /v1/conversations/cnv_a7665b5d-7d4c-4aeb-b7bd-0a39d678210e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a7665b5d-7d4c-4aeb-b7bd-0a39d678210e","subject":"Error contract","status":"open","region":"eu","participants":["qa-64f2064c267d","qa-5dd1cb593714"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:23.558343842Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-dbfa6699-7d0e-4bd2-9f6d-696e62e0fbc8

--- request headers ---
Accept: application/json
X-Fault-Key: 2fb24b2b-68a7-402b-9eff-f93879f96b33
X-Fault: unavailable-once
X-Correlation-Id: qa-dbfa6699-7d0e-4bd2-9f6d-696e62e0fbc8
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 503 in 21 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dbfa6699-7d0e-4bd2-9f6d-696e62e0fbc8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-dbfa6699-7d0e-4bd2-9f6d-696e62e0fbc8"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4be272c8-f6e5-4984-aad8-48b1aa4536fa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4be272c8-f6e5-4984-aad8-48b1aa4536fa
Content-Type: application/json

--- request body ---
{"handle":"qa-5dd1cb593714","password":"****"}

--- response: 200 in 47 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-4be272c8-f6e5-4984-aad8-48b1aa4536fa
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 544
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_779fbab1-7627-4f02-98b8-cfb9f4afba38"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ca4523f0-6bc4-43e3-b507-94fefce39ec8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca4523f0-6bc4-43e3-b507-94fefce39ec8
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ca4523f0-6bc4-43e3-b507-94fefce39ec8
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
correlation: qa-c2dbb8c1-3b77-4a52-92be-ee67d3472189

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2dbb8c1-3b77-4a52-92be-ee67d3472189
Content-Type: application/json

--- request body ---
{"handle":"qa-5dd1cb593714","password":"****"}

--- response: 401 in 19 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c2dbb8c1-3b77-4a52-92be-ee67d3472189
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 536
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c2dbb8c1-3b77-4a52-92be-ee67d3472189"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5f08d1bf-09d1-4d22-8f12-6d47f530d04d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f08d1bf-09d1-4d22-8f12-6d47f530d04d
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5f08d1bf-09d1-4d22-8f12-6d47f530d04d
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
correlation: qa-6064aa85-b866-472d-97c8-f7d22d49a460

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6064aa85-b866-472d-97c8-f7d22d49a460
Content-Type: application/json

--- request body ---
{"handle":"qa-64f2064c267d","password":"****"}

--- response: 401 in 26 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6064aa85-b866-472d-97c8-f7d22d49a460
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 523
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6064aa85-b866-472d-97c8-f7d22d49a460"}
```
