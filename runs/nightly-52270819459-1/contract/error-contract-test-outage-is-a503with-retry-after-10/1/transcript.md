# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[10]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 36 | `qa-c466b341-0332-4f8b-83cd-d85dee9ca72b` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-e919e89c-4de0-494b-88e5-86e5b6f7ee66` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-34e25e1f-a210-4cae-a79b-10187b35986d` |
| 4 | `POST /v1/conversations` | 201 | 25 | `qa-997930eb-becb-4084-90ba-53c645bc95bd` |
| 5 | `POST /v1/conversations/{id}/messages` | 503 | 20 | `qa-5e5e3de2-b48d-49db-8a5e-a71f77744719` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-0f80ac80-e563-4c9d-aa47-d5cc0034a26c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-0446a1c5-6218-44ed-bf88-e8c830032f88` |
| 8 | `POST /v1/auth/token` | 401 | 17 | `qa-a5c23854-c1ce-43ff-8bbc-aa574ad424fd` |
| 9 | `DELETE /v1/accounts/me` | 204 | 22 | `qa-87ca6501-775c-4bfa-97a9-d6414954720c` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-e787d4bd-2350-4f67-b45a-024099894a00` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c466b341-0332-4f8b-83cd-d85dee9ca72b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c466b341-0332-4f8b-83cd-d85dee9ca72b
Content-Type: application/json

--- request body ---
{"handle":"qa-00b1800bd4e9","displayName":"QA 00b1800bd4e9","password":"****","region":"eu"}

--- response: 201 in 36 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-c466b341-0332-4f8b-83cd-d85dee9ca72b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 429
RateLimit-Reset: 8
Location: /v1/accounts/qa-00b1800bd4e9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6f72479f-235c-45d7-aec5-45a72ec1f900","handle":"qa-00b1800bd4e9","displayName":"QA 00b1800bd4e9","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.262609115Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-e919e89c-4de0-494b-88e5-86e5b6f7ee66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e919e89c-4de0-494b-88e5-86e5b6f7ee66
Content-Type: application/json

--- request body ---
{"handle":"qa-e54c6ec727fb","displayName":"QA e54c6ec727fb","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-e919e89c-4de0-494b-88e5-86e5b6f7ee66
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 427
RateLimit-Reset: 8
Location: /v1/accounts/qa-e54c6ec727fb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f173612f-345a-461a-bc09-b843db79b6fe","handle":"qa-e54c6ec727fb","displayName":"QA e54c6ec727fb","region":"eu","role":"user","createdAt":"2026-12-28T09:57:25.280509083Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-34e25e1f-a210-4cae-a79b-10187b35986d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34e25e1f-a210-4cae-a79b-10187b35986d
Content-Type: application/json

--- request body ---
{"handle":"qa-00b1800bd4e9","password":"****"}

--- response: 200 in 39 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-34e25e1f-a210-4cae-a79b-10187b35986d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 421
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6f72479f-235c-45d7-aec5-45a72ec1f900"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-997930eb-becb-4084-90ba-53c645bc95bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-997930eb-becb-4084-90ba-53c645bc95bd
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e54c6ec727fb","subject":"Error contract","message":"Hi"}

--- response: 201 in 25 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-997930eb-becb-4084-90ba-53c645bc95bd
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
Location: /v1/conversations/cnv_7cdd9ecd-13c5-496a-a002-742203561d58
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7cdd9ecd-13c5-496a-a002-742203561d58","subject":"Error contract","status":"open","region":"eu","participants":["qa-00b1800bd4e9","qa-e54c6ec727fb"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:25.400991278Z"}
```

## 5. POST /v1/conversations/{id}/messages

```text
#5 POST http://localhost:7070/v1/conversations/cnv_7cdd9ecd-13c5-496a-a002-742203561d58/messages
correlation: qa-5e5e3de2-b48d-49db-8a5e-a71f77744719

--- request headers ---
Accept: application/json
X-Fault-Key: ca69694b-cdd4-4fc8-8406-3aa80f14e176
X-Fault: unavailable-once
X-Correlation-Id: qa-5e5e3de2-b48d-49db-8a5e-a71f77744719
Content-Type: application/json

--- request body ---
{"body":"Hi"}

--- response: 503 in 20 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5e5e3de2-b48d-49db-8a5e-a71f77744719
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_7cdd9ecd-13c5-496a-a002-742203561d58/messages","correlationId":"qa-5e5e3de2-b48d-49db-8a5e-a71f77744719"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-0f80ac80-e563-4c9d-aa47-d5cc0034a26c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0f80ac80-e563-4c9d-aa47-d5cc0034a26c
Content-Type: application/json

--- request body ---
{"handle":"qa-e54c6ec727fb","password":"****"}

--- response: 200 in 27 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-0f80ac80-e563-4c9d-aa47-d5cc0034a26c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 401
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f173612f-345a-461a-bc09-b843db79b6fe"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0446a1c5-6218-44ed-bf88-e8c830032f88

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0446a1c5-6218-44ed-bf88-e8c830032f88
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0446a1c5-6218-44ed-bf88-e8c830032f88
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
correlation: qa-a5c23854-c1ce-43ff-8bbc-aa574ad424fd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5c23854-c1ce-43ff-8bbc-aa574ad424fd
Content-Type: application/json

--- request body ---
{"handle":"qa-e54c6ec727fb","password":"****"}

--- response: 401 in 17 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a5c23854-c1ce-43ff-8bbc-aa574ad424fd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 394
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a5c23854-c1ce-43ff-8bbc-aa574ad424fd"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-87ca6501-775c-4bfa-97a9-d6414954720c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-87ca6501-775c-4bfa-97a9-d6414954720c
Content-Type: application/json

--- response: 204 in 22 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-87ca6501-775c-4bfa-97a9-d6414954720c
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
correlation: qa-e787d4bd-2350-4f67-b45a-024099894a00

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e787d4bd-2350-4f67-b45a-024099894a00
Content-Type: application/json

--- request body ---
{"handle":"qa-00b1800bd4e9","password":"****"}

--- response: 401 in 13 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e787d4bd-2350-4f67-b45a-024099894a00
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 386
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e787d4bd-2350-4f67-b45a-024099894a00"}
```
