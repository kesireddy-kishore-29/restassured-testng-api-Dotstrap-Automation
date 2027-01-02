# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[6]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 40 | `qa-cdac35fa-8d46-4bb7-80d3-8928a52b572b` |
| 2 | `POST /v1/accounts` | 201 | 43 | `qa-e3661b21-f3b5-485e-8123-699c56f22769` |
| 3 | `POST /v1/auth/token` | 200 | 46 | `qa-00ae1c1d-159f-41d5-8a17-7ab1e27bf318` |
| 4 | `POST /v1/conversations` | 201 | 29 | `qa-69aa8784-5135-461c-a12d-d40d3a6ee19c` |
| 5 | `POST /v1/conversations` | 503 | 19 | `qa-0fa3934c-695a-44c2-ba08-1eb164be6f0c` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-fae7330c-07f1-423a-9d52-ab49ec0fb3db` |
| 7 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-5a7f4bf5-39a9-43c6-8b00-e13b0f6c421e` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-534a6d5b-154e-4f44-a041-75534f9d4008` |
| 9 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-751bcd62-1ec2-421e-aa5b-01babce29b0e` |
| 10 | `POST /v1/auth/token` | 401 | 20 | `qa-8e1ccb5e-a85f-4098-8bdb-aac233b87947` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-cdac35fa-8d46-4bb7-80d3-8928a52b572b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cdac35fa-8d46-4bb7-80d3-8928a52b572b
Content-Type: application/json

--- request body ---
{"handle":"qa-9e434d95aa22","displayName":"QA 9e434d95aa22","password":"****","region":"eu"}

--- response: 201 in 40 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-cdac35fa-8d46-4bb7-80d3-8928a52b572b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 505
RateLimit-Reset: 8
Location: /v1/accounts/qa-9e434d95aa22
X-Served-Region: eu
Content-Length: 178

{"id":"acc_77506a78-2624-4649-a588-c089f583f021","handle":"qa-9e434d95aa22","displayName":"QA 9e434d95aa22","region":"eu","role":"user","createdAt":"2026-12-31T09:35:25.788783Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e3661b21-f3b5-485e-8123-699c56f22769

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3661b21-f3b5-485e-8123-699c56f22769
Content-Type: application/json

--- request body ---
{"handle":"qa-caffdb9e66d4","displayName":"QA caffdb9e66d4","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-e3661b21-f3b5-485e-8123-699c56f22769
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 493
RateLimit-Reset: 8
Location: /v1/accounts/qa-caffdb9e66d4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7db7efcc-a532-4995-b49b-3cce85e114c3","handle":"qa-caffdb9e66d4","displayName":"QA caffdb9e66d4","region":"eu","role":"user","createdAt":"2026-12-31T09:35:25.844181316Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-00ae1c1d-159f-41d5-8a17-7ab1e27bf318

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-00ae1c1d-159f-41d5-8a17-7ab1e27bf318
Content-Type: application/json

--- request body ---
{"handle":"qa-9e434d95aa22","password":"****"}

--- response: 200 in 46 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-00ae1c1d-159f-41d5-8a17-7ab1e27bf318
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 485
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_77506a78-2624-4649-a588-c089f583f021"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-69aa8784-5135-461c-a12d-d40d3a6ee19c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69aa8784-5135-461c-a12d-d40d3a6ee19c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-caffdb9e66d4","subject":"Error contract","message":"Hi"}

--- response: 201 in 29 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-69aa8784-5135-461c-a12d-d40d3a6ee19c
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
Location: /v1/conversations/cnv_707624ef-45d4-4e8d-9e74-c8e4d2214cba
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_707624ef-45d4-4e8d-9e74-c8e4d2214cba","subject":"Error contract","status":"open","region":"eu","participants":["qa-9e434d95aa22","qa-caffdb9e66d4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:25.987566964Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-0fa3934c-695a-44c2-ba08-1eb164be6f0c

--- request headers ---
Accept: application/json
X-Fault-Key: d1723940-84f2-4e7d-873a-991dc059ad82
X-Fault: unavailable-once
X-Correlation-Id: qa-0fa3934c-695a-44c2-ba08-1eb164be6f0c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-9e434d95aa22","subject":"Probe","message":"Hi"}

--- response: 503 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0fa3934c-695a-44c2-ba08-1eb164be6f0c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-0fa3934c-695a-44c2-ba08-1eb164be6f0c"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-fae7330c-07f1-423a-9d52-ab49ec0fb3db

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fae7330c-07f1-423a-9d52-ab49ec0fb3db
Content-Type: application/json

--- request body ---
{"handle":"qa-caffdb9e66d4","password":"****"}

--- response: 200 in 33 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-fae7330c-07f1-423a-9d52-ab49ec0fb3db
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 467
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7db7efcc-a532-4995-b49b-3cce85e114c3"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-5a7f4bf5-39a9-43c6-8b00-e13b0f6c421e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5a7f4bf5-39a9-43c6-8b00-e13b0f6c421e
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-5a7f4bf5-39a9-43c6-8b00-e13b0f6c421e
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
correlation: qa-534a6d5b-154e-4f44-a041-75534f9d4008

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-534a6d5b-154e-4f44-a041-75534f9d4008
Content-Type: application/json

--- request body ---
{"handle":"qa-caffdb9e66d4","password":"****"}

--- response: 401 in 15 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-534a6d5b-154e-4f44-a041-75534f9d4008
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-534a6d5b-154e-4f44-a041-75534f9d4008"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-751bcd62-1ec2-421e-aa5b-01babce29b0e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-751bcd62-1ec2-421e-aa5b-01babce29b0e
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-751bcd62-1ec2-421e-aa5b-01babce29b0e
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
correlation: qa-8e1ccb5e-a85f-4098-8bdb-aac233b87947

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e1ccb5e-a85f-4098-8bdb-aac233b87947
Content-Type: application/json

--- request body ---
{"handle":"qa-9e434d95aa22","password":"****"}

--- response: 401 in 20 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8e1ccb5e-a85f-4098-8bdb-aac233b87947
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 453
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8e1ccb5e-a85f-4098-8bdb-aac233b87947"}
```
