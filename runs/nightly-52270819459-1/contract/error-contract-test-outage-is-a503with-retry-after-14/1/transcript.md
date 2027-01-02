# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/credits/ledger]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[14]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 24 | `qa-e14cc18b-923b-4915-8df3-bdf28e74fd3b` |
| 2 | `POST /v1/accounts` | 201 | 35 | `qa-3e833aff-67fe-4502-a892-6503d782ca76` |
| 3 | `POST /v1/auth/token` | 200 | 52 | `qa-d0df2466-fee2-4726-ab0d-ebdb853a3808` |
| 4 | `POST /v1/conversations` | 201 | 30 | `qa-993cbccd-ff4a-4759-8640-72b6b26e0291` |
| 5 | `GET /v1/credits/ledger` | 503 | 32 | `qa-9e9690ab-8d53-4522-b508-f28bad80f6dc` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-a8af1050-403b-43f7-97a9-1a215b26850b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-6f1f398e-f77e-4581-be7d-1d56dfde755f` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-b44ce4bd-d651-437f-9c2d-0b539cbce70e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 17 | `qa-35b84015-4aa8-4a97-82d0-4f35c87c7055` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-b5c9dd32-cf98-41d2-8792-3a5b662dfb91` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e14cc18b-923b-4915-8df3-bdf28e74fd3b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e14cc18b-923b-4915-8df3-bdf28e74fd3b
Content-Type: application/json

--- request body ---
{"handle":"qa-4aef57af7c58","displayName":"QA 4aef57af7c58","password":"****","region":"eu"}

--- response: 201 in 24 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-e14cc18b-923b-4915-8df3-bdf28e74fd3b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 377
RateLimit-Reset: 8
Location: /v1/accounts/qa-4aef57af7c58
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5a106a41-505a-49c9-9bec-3607a02142c2","handle":"qa-4aef57af7c58","displayName":"QA 4aef57af7c58","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.782037772Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3e833aff-67fe-4502-a892-6503d782ca76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3e833aff-67fe-4502-a892-6503d782ca76
Content-Type: application/json

--- request body ---
{"handle":"qa-7e066cc94c37","displayName":"QA 7e066cc94c37","password":"****","region":"eu"}

--- response: 201 in 35 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-3e833aff-67fe-4502-a892-6503d782ca76
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 372
RateLimit-Reset: 8
Location: /v1/accounts/qa-7e066cc94c37
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1b0efac0-a723-47df-bc17-f42362d3a9f9","handle":"qa-7e066cc94c37","displayName":"QA 7e066cc94c37","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.826694070Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d0df2466-fee2-4726-ab0d-ebdb853a3808

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0df2466-fee2-4726-ab0d-ebdb853a3808
Content-Type: application/json

--- request body ---
{"handle":"qa-4aef57af7c58","password":"****"}

--- response: 200 in 52 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0df2466-fee2-4726-ab0d-ebdb853a3808
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 367
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5a106a41-505a-49c9-9bec-3607a02142c2"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-993cbccd-ff4a-4759-8640-72b6b26e0291

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-993cbccd-ff4a-4759-8640-72b6b26e0291
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7e066cc94c37","subject":"Error contract","message":"Hi"}

--- response: 201 in 30 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-993cbccd-ff4a-4759-8640-72b6b26e0291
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
Location: /v1/conversations/cnv_9d77a604-d7aa-409f-8a1c-24bbcc95ecd5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9d77a604-d7aa-409f-8a1c-24bbcc95ecd5","subject":"Error contract","status":"open","region":"eu","participants":["qa-4aef57af7c58","qa-7e066cc94c37"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:25.965654242Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-9e9690ab-8d53-4522-b508-f28bad80f6dc

--- request headers ---
Accept: application/json
X-Fault-Key: d80b8883-1a14-459a-894d-fda76d236466
X-Fault: unavailable-once
X-Correlation-Id: qa-9e9690ab-8d53-4522-b508-f28bad80f6dc
Content-Type: application/json

--- response: 503 in 32 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9e9690ab-8d53-4522-b508-f28bad80f6dc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 262

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/ledger","correlationId":"qa-9e9690ab-8d53-4522-b508-f28bad80f6dc"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-a8af1050-403b-43f7-97a9-1a215b26850b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a8af1050-403b-43f7-97a9-1a215b26850b
Content-Type: application/json

--- request body ---
{"handle":"qa-7e066cc94c37","password":"****"}

--- response: 200 in 31 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-a8af1050-403b-43f7-97a9-1a215b26850b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 346
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1b0efac0-a723-47df-bc17-f42362d3a9f9"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6f1f398e-f77e-4581-be7d-1d56dfde755f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6f1f398e-f77e-4581-be7d-1d56dfde755f
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6f1f398e-f77e-4581-be7d-1d56dfde755f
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
correlation: qa-b44ce4bd-d651-437f-9c2d-0b539cbce70e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b44ce4bd-d651-437f-9c2d-0b539cbce70e
Content-Type: application/json

--- request body ---
{"handle":"qa-7e066cc94c37","password":"****"}

--- response: 401 in 17 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b44ce4bd-d651-437f-9c2d-0b539cbce70e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 341
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b44ce4bd-d651-437f-9c2d-0b539cbce70e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-35b84015-4aa8-4a97-82d0-4f35c87c7055

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-35b84015-4aa8-4a97-82d0-4f35c87c7055
Content-Type: application/json

--- response: 204 in 17 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-35b84015-4aa8-4a97-82d0-4f35c87c7055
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
correlation: qa-b5c9dd32-cf98-41d2-8792-3a5b662dfb91

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5c9dd32-cf98-41d2-8792-3a5b662dfb91
Content-Type: application/json

--- request body ---
{"handle":"qa-4aef57af7c58","password":"****"}

--- response: 401 in 23 ms ---
Date: Mon, 28 Dec 2026 09:57:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b5c9dd32-cf98-41d2-8792-3a5b662dfb91
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 334
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b5c9dd32-cf98-41d2-8792-3a5b662dfb91"}
```
