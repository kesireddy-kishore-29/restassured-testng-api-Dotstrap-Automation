# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/accounts]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[1]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-83aebf99-0ce8-4769-8542-6b53950d8b3c` |
| 2 | `POST /v1/accounts` | 201 | 45 | `qa-b6a08500-8993-4e54-8174-24d08acfe5ad` |
| 3 | `POST /v1/auth/token` | 200 | 52 | `qa-72bd417c-1f65-4cc6-ac81-908ff77ffe1e` |
| 4 | `POST /v1/conversations` | 201 | 28 | `qa-d21abd74-4eff-4527-a28c-0fb56dbe93b0` |
| 5 | `POST /v1/accounts` | 503 | 22 | `qa-046e24da-eb8b-4ae2-9dc5-ed52cd819ded` |
| 6 | `POST /v1/auth/token` | 200 | 57 | `qa-272a9575-c3ed-498f-ba2c-53686910450b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-6dda8fed-1f84-4c6b-b63c-a793db74fb1e` |
| 8 | `POST /v1/auth/token` | 401 | 40 | `qa-f245c515-9eab-4ff7-b58c-7e2d0606e33f` |
| 9 | `DELETE /v1/accounts/me` | 204 | 40 | `qa-16b3fb6e-d1b0-4baa-ae15-dacab2ce5857` |
| 10 | `POST /v1/auth/token` | 401 | 40 | `qa-56eebce6-4795-4c47-8f54-49ffabdb369d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-83aebf99-0ce8-4769-8542-6b53950d8b3c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-83aebf99-0ce8-4769-8542-6b53950d8b3c
Content-Type: application/json

--- request body ---
{"handle":"qa-7ebb3d1291f7","displayName":"QA 7ebb3d1291f7","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-83aebf99-0ce8-4769-8542-6b53950d8b3c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 9
Location: /v1/accounts/qa-7ebb3d1291f7
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5e62d45d-d09e-4f6a-b1cc-713656fe3c90","handle":"qa-7ebb3d1291f7","displayName":"QA 7ebb3d1291f7","region":"eu","role":"user","createdAt":"2026-12-13T16:11:38.318337409Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b6a08500-8993-4e54-8174-24d08acfe5ad

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b6a08500-8993-4e54-8174-24d08acfe5ad
Content-Type: application/json

--- request body ---
{"handle":"qa-c45ce2c7dd48","displayName":"QA c45ce2c7dd48","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-b6a08500-8993-4e54-8174-24d08acfe5ad
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 559
RateLimit-Reset: 9
Location: /v1/accounts/qa-c45ce2c7dd48
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d807f95a-743d-4aae-a4c7-371f9287dfed","handle":"qa-c45ce2c7dd48","displayName":"QA c45ce2c7dd48","region":"eu","role":"user","createdAt":"2026-12-13T16:11:38.385309986Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-72bd417c-1f65-4cc6-ac81-908ff77ffe1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-72bd417c-1f65-4cc6-ac81-908ff77ffe1e
Content-Type: application/json

--- request body ---
{"handle":"qa-7ebb3d1291f7","password":"****"}

--- response: 200 in 52 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-72bd417c-1f65-4cc6-ac81-908ff77ffe1e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 551
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5e62d45d-d09e-4f6a-b1cc-713656fe3c90"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-d21abd74-4eff-4527-a28c-0fb56dbe93b0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d21abd74-4eff-4527-a28c-0fb56dbe93b0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-c45ce2c7dd48","subject":"Error contract","message":"Hi"}

--- response: 201 in 28 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/json
X-Correlation-Id: qa-d21abd74-4eff-4527-a28c-0fb56dbe93b0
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
Location: /v1/conversations/cnv_a6d3d2d2-c1ae-405d-a491-4e8aaa0cf85b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a6d3d2d2-c1ae-405d-a491-4e8aaa0cf85b","subject":"Error contract","status":"open","region":"eu","participants":["qa-7ebb3d1291f7","qa-c45ce2c7dd48"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:38.506828096Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-046e24da-eb8b-4ae2-9dc5-ed52cd819ded

--- request headers ---
Accept: application/json
X-Fault-Key: cd821251-b5db-44ab-a7d9-48f5bfbc7c59
X-Fault: unavailable-once
X-Correlation-Id: qa-046e24da-eb8b-4ae2-9dc5-ed52cd819ded
Content-Type: application/json

--- request body ---
{"handle":"qa-c9ecd9617ede","displayName":"QA c9ecd9617ede","password":"****","region":"eu"}

--- response: 503 in 22 ms ---
Date: Sun, 13 Dec 2026 16:11:38 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-046e24da-eb8b-4ae2-9dc5-ed52cd819ded
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 256

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts","correlationId":"qa-046e24da-eb8b-4ae2-9dc5-ed52cd819ded"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-272a9575-c3ed-498f-ba2c-53686910450b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-272a9575-c3ed-498f-ba2c-53686910450b
Content-Type: application/json

--- request body ---
{"handle":"qa-c45ce2c7dd48","password":"****"}

--- response: 200 in 57 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-272a9575-c3ed-498f-ba2c-53686910450b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 515
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d807f95a-743d-4aae-a4c7-371f9287dfed"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6dda8fed-1f84-4c6b-b63c-a793db74fb1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6dda8fed-1f84-4c6b-b63c-a793db74fb1e
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6dda8fed-1f84-4c6b-b63c-a793db74fb1e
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
correlation: qa-f245c515-9eab-4ff7-b58c-7e2d0606e33f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f245c515-9eab-4ff7-b58c-7e2d0606e33f
Content-Type: application/json

--- request body ---
{"handle":"qa-c45ce2c7dd48","password":"****"}

--- response: 401 in 40 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f245c515-9eab-4ff7-b58c-7e2d0606e33f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 498
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-f245c515-9eab-4ff7-b58c-7e2d0606e33f"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-16b3fb6e-d1b0-4baa-ae15-dacab2ce5857

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16b3fb6e-d1b0-4baa-ae15-dacab2ce5857
Content-Type: application/json

--- response: 204 in 40 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: text/plain
X-Correlation-Id: qa-16b3fb6e-d1b0-4baa-ae15-dacab2ce5857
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
correlation: qa-56eebce6-4795-4c47-8f54-49ffabdb369d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-56eebce6-4795-4c47-8f54-49ffabdb369d
Content-Type: application/json

--- request body ---
{"handle":"qa-7ebb3d1291f7","password":"****"}

--- response: 401 in 40 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-56eebce6-4795-4c47-8f54-49ffabdb369d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 488
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-56eebce6-4795-4c47-8f54-49ffabdb369d"}
```
