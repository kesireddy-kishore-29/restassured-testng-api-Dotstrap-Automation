# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/admin/stats]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[16]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 33 | `qa-ab425575-99c4-4c7d-8a55-e81d1cc9e8e5` |
| 2 | `POST /v1/accounts` | 201 | 10 | `qa-59fca5bc-41cf-4a72-92ec-662bde500673` |
| 3 | `POST /v1/auth/token` | 200 | 19 | `qa-ecc9bfda-31e2-4c2e-9135-1835b2cad129` |
| 4 | `POST /v1/conversations` | 201 | 5 | `qa-10512723-a1c1-4800-9ebb-f4ccede06c95` |
| 5 | `GET /v1/admin/stats` | 503 | 13 | `qa-17ceae95-5ba9-4b4d-8872-7e47709b3d8a` |
| 6 | `POST /v1/auth/token` | 200 | 12 | `qa-ad70f015-f8e8-47d3-a045-c9bc11507e56` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-63023a3a-256e-4390-840a-5b8790d2ea6e` |
| 8 | `POST /v1/auth/token` | 401 | 5 | `qa-5071e478-5c38-43f6-8082-0d2982d2e6ed` |
| 9 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-b590d3ee-247c-4190-9515-3afc4ebfc44d` |
| 10 | `POST /v1/auth/token` | 401 | 8 | `qa-ff8f05a9-73cb-428c-880e-fff64495a898` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ab425575-99c4-4c7d-8a55-e81d1cc9e8e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ab425575-99c4-4c7d-8a55-e81d1cc9e8e5
Content-Type: application/json

--- request body ---
{"handle":"qa-46eeb32d87b5","displayName":"QA 46eeb32d87b5","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-ab425575-99c4-4c7d-8a55-e81d1cc9e8e5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 320
RateLimit-Reset: 8
Location: /v1/accounts/qa-46eeb32d87b5
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d0a50049-79fc-4e01-9714-7ef7d154aadc","handle":"qa-46eeb32d87b5","displayName":"QA 46eeb32d87b5","region":"eu","role":"user","createdAt":"2026-12-14T17:40:25.038506183Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-59fca5bc-41cf-4a72-92ec-662bde500673

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-59fca5bc-41cf-4a72-92ec-662bde500673
Content-Type: application/json

--- request body ---
{"handle":"qa-06666ab07288","displayName":"QA 06666ab07288","password":"****","region":"eu"}

--- response: 201 in 10 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-59fca5bc-41cf-4a72-92ec-662bde500673
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 314
RateLimit-Reset: 8
Location: /v1/accounts/qa-06666ab07288
X-Served-Region: eu
Content-Length: 181

{"id":"acc_f9cee5d8-4644-4e66-b880-8d3b81b0ea20","handle":"qa-06666ab07288","displayName":"QA 06666ab07288","region":"eu","role":"user","createdAt":"2026-12-14T17:40:25.070148327Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ecc9bfda-31e2-4c2e-9135-1835b2cad129

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ecc9bfda-31e2-4c2e-9135-1835b2cad129
Content-Type: application/json

--- request body ---
{"handle":"qa-46eeb32d87b5","password":"****"}

--- response: 200 in 19 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-ecc9bfda-31e2-4c2e-9135-1835b2cad129
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 309
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d0a50049-79fc-4e01-9714-7ef7d154aadc"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-10512723-a1c1-4800-9ebb-f4ccede06c95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10512723-a1c1-4800-9ebb-f4ccede06c95
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-06666ab07288","subject":"Error contract","message":"Hi"}

--- response: 201 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-10512723-a1c1-4800-9ebb-f4ccede06c95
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
Location: /v1/conversations/cnv_7b7c191e-6e53-4f8c-b741-605c5cb0c8e2
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_7b7c191e-6e53-4f8c-b741-605c5cb0c8e2","subject":"Error contract","status":"open","region":"eu","participants":["qa-46eeb32d87b5","qa-06666ab07288"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-14T17:40:25.101449945Z"}
```

## 5. GET /v1/admin/stats

```text
#5 GET http://localhost:7070/v1/admin/stats
correlation: qa-17ceae95-5ba9-4b4d-8872-7e47709b3d8a

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 2e85b3ee-bdf1-4d21-9b39-23332b030c81
X-Correlation-Id: qa-17ceae95-5ba9-4b4d-8872-7e47709b3d8a
Content-Type: application/json

--- response: 503 in 13 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-17ceae95-5ba9-4b4d-8872-7e47709b3d8a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/admin/stats","correlationId":"qa-17ceae95-5ba9-4b4d-8872-7e47709b3d8a"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-ad70f015-f8e8-47d3-a045-c9bc11507e56

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ad70f015-f8e8-47d3-a045-c9bc11507e56
Content-Type: application/json

--- request body ---
{"handle":"qa-06666ab07288","password":"****"}

--- response: 200 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-ad70f015-f8e8-47d3-a045-c9bc11507e56
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 303
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_f9cee5d8-4644-4e66-b880-8d3b81b0ea20"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-63023a3a-256e-4390-840a-5b8790d2ea6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-63023a3a-256e-4390-840a-5b8790d2ea6e
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-63023a3a-256e-4390-840a-5b8790d2ea6e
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
correlation: qa-5071e478-5c38-43f6-8082-0d2982d2e6ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5071e478-5c38-43f6-8082-0d2982d2e6ed
Content-Type: application/json

--- request body ---
{"handle":"qa-06666ab07288","password":"****"}

--- response: 401 in 5 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5071e478-5c38-43f6-8082-0d2982d2e6ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 299
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5071e478-5c38-43f6-8082-0d2982d2e6ed"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b590d3ee-247c-4190-9515-3afc4ebfc44d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b590d3ee-247c-4190-9515-3afc4ebfc44d
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b590d3ee-247c-4190-9515-3afc4ebfc44d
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
correlation: qa-ff8f05a9-73cb-428c-880e-fff64495a898

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff8f05a9-73cb-428c-880e-fff64495a898
Content-Type: application/json

--- request body ---
{"handle":"qa-46eeb32d87b5","password":"****"}

--- response: 401 in 8 ms ---
Date: Mon, 14 Dec 2026 17:40:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ff8f05a9-73cb-428c-880e-fff64495a898
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 296
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ff8f05a9-73cb-428c-880e-fff64495a898"}
```
