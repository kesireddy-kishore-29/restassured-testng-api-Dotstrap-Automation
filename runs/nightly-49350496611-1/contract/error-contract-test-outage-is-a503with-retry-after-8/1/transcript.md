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
| 1 | `POST /v1/accounts` | 201 | 26 | `qa-a489c4b6-80f2-49dd-8e17-88e69a243315` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-f001dc18-0e6b-4388-8c78-642121f16e72` |
| 3 | `POST /v1/auth/token` | 200 | 12 | `qa-8d6e6079-f685-4277-84e2-e01ba8186a2c` |
| 4 | `POST /v1/conversations` | 201 | 24 | `qa-a0bbdfe4-e013-461a-951d-3021415b4e0e` |
| 5 | `GET /v1/conversations/{id}` | 503 | 17 | `qa-b1bb547b-5f60-4d28-876d-38cc503f89a9` |
| 6 | `POST /v1/auth/token` | 200 | 17 | `qa-e0236b12-2738-4f01-990c-8a5fa0d08ff9` |
| 7 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-5382181c-fa86-4ab2-94e8-7b2608d59ae3` |
| 8 | `POST /v1/auth/token` | 401 | 4 | `qa-b25e9c1f-8574-442e-ba15-08b71d1171ad` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-f61200c1-84d8-4d89-8b8f-d802d01a6a9a` |
| 10 | `POST /v1/auth/token` | 401 | 10 | `qa-94227f51-18a8-4fa7-8573-73182c83dbc1` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-a489c4b6-80f2-49dd-8e17-88e69a243315

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a489c4b6-80f2-49dd-8e17-88e69a243315
Content-Type: application/json

--- request body ---
{"handle":"qa-bfed5f3ce96e","displayName":"QA bfed5f3ce96e","password":"****","region":"eu"}

--- response: 201 in 26 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-a489c4b6-80f2-49dd-8e17-88e69a243315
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
Location: /v1/accounts/qa-bfed5f3ce96e
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3a840afd-a047-4853-83bb-6a909e644cf7","handle":"qa-bfed5f3ce96e","displayName":"QA bfed5f3ce96e","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.352803913Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f001dc18-0e6b-4388-8c78-642121f16e72

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f001dc18-0e6b-4388-8c78-642121f16e72
Content-Type: application/json

--- request body ---
{"handle":"qa-c0aa2c22b025","displayName":"QA c0aa2c22b025","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-f001dc18-0e6b-4388-8c78-642121f16e72
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 409
RateLimit-Reset: 8
Location: /v1/accounts/qa-c0aa2c22b025
X-Served-Region: eu
Content-Length: 181

{"id":"acc_71a839fc-413f-452a-b801-4ac6e0d8eb8e","handle":"qa-c0aa2c22b025","displayName":"QA c0aa2c22b025","region":"eu","role":"user","createdAt":"2026-12-14T17:40:24.377448127Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8d6e6079-f685-4277-84e2-e01ba8186a2c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d6e6079-f685-4277-84e2-e01ba8186a2c
Content-Type: application/json

--- request body ---
{"handle":"qa-bfed5f3ce96e","password":"****"}

--- response: 200 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-8d6e6079-f685-4277-84e2-e01ba8186a2c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 402
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3a840afd-a047-4853-83bb-6a909e644cf7"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a0bbdfe4-e013-461a-951d-3021415b4e0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a0bbdfe4-e013-461a-951d-3021415b4e0e
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c0aa2c22b025","subject":"Error contract","message":"Hi"}

--- response: 201 in 24 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-a0bbdfe4-e013-461a-951d-3021415b4e0e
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
Location: /v1/conversations/cnv_4eb0933d-aed7-484d-a50c-4f2e5aa460f0
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4eb0933d-aed7-484d-a50c-4f2e5aa460f0","subject":"Error contract","status":"open","region":"eu","participants":["qa-bfed5f3ce96e","qa-c0aa2c22b025"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:24.438235304Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_4eb0933d-aed7-484d-a50c-4f2e5aa460f0
correlation: qa-b1bb547b-5f60-4d28-876d-38cc503f89a9

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: ea1b3159-bfbc-418e-bf09-40caa1bde5ef
X-Correlation-Id: qa-b1bb547b-5f60-4d28-876d-38cc503f89a9
Content-Type: application/json

--- response: 503 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b1bb547b-5f60-4d28-876d-38cc503f89a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 302

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_4eb0933d-aed7-484d-a50c-4f2e5aa460f0","correlationId":"qa-b1bb547b-5f60-4d28-876d-38cc503f89a9"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-e0236b12-2738-4f01-990c-8a5fa0d08ff9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e0236b12-2738-4f01-990c-8a5fa0d08ff9
Content-Type: application/json

--- request body ---
{"handle":"qa-c0aa2c22b025","password":"****"}

--- response: 200 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-e0236b12-2738-4f01-990c-8a5fa0d08ff9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 382
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_71a839fc-413f-452a-b801-4ac6e0d8eb8e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5382181c-fa86-4ab2-94e8-7b2608d59ae3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5382181c-fa86-4ab2-94e8-7b2608d59ae3
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5382181c-fa86-4ab2-94e8-7b2608d59ae3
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
correlation: qa-b25e9c1f-8574-442e-ba15-08b71d1171ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b25e9c1f-8574-442e-ba15-08b71d1171ad
Content-Type: application/json

--- request body ---
{"handle":"qa-c0aa2c22b025","password":"****"}

--- response: 401 in 4 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b25e9c1f-8574-442e-ba15-08b71d1171ad
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 378
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b25e9c1f-8574-442e-ba15-08b71d1171ad"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f61200c1-84d8-4d89-8b8f-d802d01a6a9a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f61200c1-84d8-4d89-8b8f-d802d01a6a9a
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f61200c1-84d8-4d89-8b8f-d802d01a6a9a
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
correlation: qa-94227f51-18a8-4fa7-8573-73182c83dbc1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94227f51-18a8-4fa7-8573-73182c83dbc1
Content-Type: application/json

--- request body ---
{"handle":"qa-bfed5f3ce96e","password":"****"}

--- response: 401 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-94227f51-18a8-4fa7-8573-73182c83dbc1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 370
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-94227f51-18a8-4fa7-8573-73182c83dbc1"}
```
