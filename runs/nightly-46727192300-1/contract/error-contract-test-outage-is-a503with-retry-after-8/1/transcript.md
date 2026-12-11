# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[8]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 35 | `qa-d53364e8-9b96-42ca-982c-96c581a17b3e` |
| 2 | `POST /v1/accounts` | 201 | 24 | `qa-6b6f7291-d2dd-40fe-b586-6ab9e641b17f` |
| 3 | `POST /v1/auth/token` | 200 | 42 | `qa-8578a30a-3909-454f-9660-d13b7603725e` |
| 4 | `POST /v1/conversations` | 201 | 32 | `qa-a8bc6f32-249b-4356-b36b-0dea407d1ffe` |
| 5 | `GET /v1/conversations/{id}` | 503 | 16 | `qa-4af77be1-5332-4f45-944e-a1755d1c0131` |
| 6 | `POST /v1/auth/token` | 200 | 48 | `qa-99aa677d-2804-4025-aa3d-c4306759aa8f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-575d099c-b463-43b9-8a95-8e9ecb1c6359` |
| 8 | `POST /v1/auth/token` | 401 | 34 | `qa-604621cb-1a9a-4392-bdec-73e7bbecb468` |
| 9 | `DELETE /v1/accounts/me` | 204 | 24 | `qa-af565625-c7b5-41e9-b7e2-1d402b76d498` |
| 10 | `POST /v1/auth/token` | 401 | 28 | `qa-5dfb312f-8183-4fa4-ba54-631e0d8180f3` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-d53364e8-9b96-42ca-982c-96c581a17b3e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d53364e8-9b96-42ca-982c-96c581a17b3e
Content-Type: application/json

--- request body ---
{"handle":"qa-a54368c2d48d","displayName":"QA a54368c2d48d","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-d53364e8-9b96-42ca-982c-96c581a17b3e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 436
RateLimit-Reset: 7
Location: /v1/accounts/qa-a54368c2d48d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f41a643c-2f52-4eb6-ac17-f9647963eae3","handle":"qa-a54368c2d48d","displayName":"QA a54368c2d48d","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.261830560Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-6b6f7291-d2dd-40fe-b586-6ab9e641b17f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6b6f7291-d2dd-40fe-b586-6ab9e641b17f
Content-Type: application/json

--- request body ---
{"handle":"qa-76d0c12a2820","displayName":"QA 76d0c12a2820","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-6b6f7291-d2dd-40fe-b586-6ab9e641b17f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 431
RateLimit-Reset: 7
Location: /v1/accounts/qa-76d0c12a2820
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5c5c22a0-0d64-4555-a729-1a897426768f","handle":"qa-76d0c12a2820","displayName":"QA 76d0c12a2820","region":"eu","role":"user","createdAt":"2026-12-01T19:31:42.301803816Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8578a30a-3909-454f-9660-d13b7603725e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8578a30a-3909-454f-9660-d13b7603725e
Content-Type: application/json

--- request body ---
{"handle":"qa-a54368c2d48d","password":"****"}

--- response: 200 in 42 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-8578a30a-3909-454f-9660-d13b7603725e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 427
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f41a643c-2f52-4eb6-ac17-f9647963eae3"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a8bc6f32-249b-4356-b36b-0dea407d1ffe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8bc6f32-249b-4356-b36b-0dea407d1ffe
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-76d0c12a2820","subject":"Error contract","message":"Hi"}

--- response: 201 in 32 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8bc6f32-249b-4356-b36b-0dea407d1ffe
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
Location: /v1/conversations/cnv_e8631f08-8e1d-4dc4-8076-29de84708b61
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_e8631f08-8e1d-4dc4-8076-29de84708b61","subject":"Error contract","status":"open","region":"eu","participants":["qa-a54368c2d48d","qa-76d0c12a2820"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-01T19:31:42.410178299Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_e8631f08-8e1d-4dc4-8076-29de84708b61
correlation: qa-4af77be1-5332-4f45-944e-a1755d1c0131

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: cc0552b8-6072-4311-a929-2e5d5d6b59ee
X-Correlation-Id: qa-4af77be1-5332-4f45-944e-a1755d1c0131
Content-Type: application/json

--- response: 503 in 16 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4af77be1-5332-4f45-944e-a1755d1c0131
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 302

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_e8631f08-8e1d-4dc4-8076-29de84708b61","correlationId":"qa-4af77be1-5332-4f45-944e-a1755d1c0131"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-99aa677d-2804-4025-aa3d-c4306759aa8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99aa677d-2804-4025-aa3d-c4306759aa8f
Content-Type: application/json

--- request body ---
{"handle":"qa-76d0c12a2820","password":"****"}

--- response: 200 in 48 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/json
X-Correlation-Id: qa-99aa677d-2804-4025-aa3d-c4306759aa8f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 396
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5c5c22a0-0d64-4555-a729-1a897426768f"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-575d099c-b463-43b9-8a95-8e9ecb1c6359

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-575d099c-b463-43b9-8a95-8e9ecb1c6359
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-575d099c-b463-43b9-8a95-8e9ecb1c6359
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
correlation: qa-604621cb-1a9a-4392-bdec-73e7bbecb468

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-604621cb-1a9a-4392-bdec-73e7bbecb468
Content-Type: application/json

--- request body ---
{"handle":"qa-76d0c12a2820","password":"****"}

--- response: 401 in 34 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-604621cb-1a9a-4392-bdec-73e7bbecb468
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 389
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-604621cb-1a9a-4392-bdec-73e7bbecb468"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-af565625-c7b5-41e9-b7e2-1d402b76d498

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-af565625-c7b5-41e9-b7e2-1d402b76d498
Content-Type: application/json

--- response: 204 in 24 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: text/plain
X-Correlation-Id: qa-af565625-c7b5-41e9-b7e2-1d402b76d498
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
correlation: qa-5dfb312f-8183-4fa4-ba54-631e0d8180f3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5dfb312f-8183-4fa4-ba54-631e0d8180f3
Content-Type: application/json

--- request body ---
{"handle":"qa-a54368c2d48d","password":"****"}

--- response: 401 in 28 ms ---
Date: Tue, 01 Dec 2026 19:31:42 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5dfb312f-8183-4fa4-ba54-631e0d8180f3
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 386
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5dfb312f-8183-4fa4-ba54-631e0d8180f3"}
```
