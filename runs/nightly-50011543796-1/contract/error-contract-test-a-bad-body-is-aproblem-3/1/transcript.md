# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/accounts, 400]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[3]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 537 | `qa-86ad2949-89ef-4af0-9789-c045cd7e5fa5` |
| 2 | `POST /v1/accounts` | 201 | 75 | `qa-17db2ef0-4135-48bb-9ade-c6d78dbdc74f` |
| 3 | `POST /v1/auth/token` | 200 | 62 | `qa-0faebba5-1ca9-4ea1-9ffc-092c2264da99` |
| 4 | `POST /v1/conversations` | 201 | 79 | `qa-0efe8edb-0bd7-440c-966e-bb4c91b62e7c` |
| 5 | `POST /v1/accounts` | 400 | 28 | `qa-88cdd3ff-30c0-4b49-8d23-3673291620e0` |
| 6 | `POST /v1/auth/token` | 200 | 60 | `qa-14f82ef8-8c82-435e-abb1-b5a6ca33dcdf` |
| 7 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-a4cbd8aa-e81b-47ed-b264-7869fe378a50` |
| 8 | `POST /v1/auth/token` | 401 | 23 | `qa-190d392e-b584-4ee2-81eb-0e941c9bf61b` |
| 9 | `DELETE /v1/accounts/me` | 204 | 27 | `qa-b94c3ad7-c1ae-47d2-8cd9-6d4234faa939` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-6453bb9e-c6bf-494d-b17c-82fe69f29fa2` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-86ad2949-89ef-4af0-9789-c045cd7e5fa5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86ad2949-89ef-4af0-9789-c045cd7e5fa5
Content-Type: application/json

--- request body ---
{"handle":"qa-b16f88e99866","displayName":"QA b16f88e99866","password":"****","region":"eu"}

--- response: 201 in 537 ms ---
Date: Thu, 17 Dec 2026 08:35:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-86ad2949-89ef-4af0-9789-c045cd7e5fa5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 594
RateLimit-Reset: 10
Location: /v1/accounts/qa-b16f88e99866
X-Served-Region: eu
Content-Length: 181

{"id":"acc_13a87fe5-8593-4759-b0e2-1b9af366c52a","handle":"qa-b16f88e99866","displayName":"QA b16f88e99866","region":"eu","role":"user","createdAt":"2026-12-17T08:35:56.062045038Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-17db2ef0-4135-48bb-9ade-c6d78dbdc74f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-17db2ef0-4135-48bb-9ade-c6d78dbdc74f
Content-Type: application/json

--- request body ---
{"handle":"qa-4e5d0760d0ea","displayName":"QA 4e5d0760d0ea","password":"****","region":"eu"}

--- response: 201 in 75 ms ---
Date: Thu, 17 Dec 2026 08:35:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-17db2ef0-4135-48bb-9ade-c6d78dbdc74f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 576
RateLimit-Reset: 10
Location: /v1/accounts/qa-4e5d0760d0ea
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e5d17117-279a-421a-8ff7-d08821d1f069","handle":"qa-4e5d0760d0ea","displayName":"QA 4e5d0760d0ea","region":"eu","role":"user","createdAt":"2026-12-17T08:35:56.793889328Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0faebba5-1ca9-4ea1-9ffc-092c2264da99

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0faebba5-1ca9-4ea1-9ffc-092c2264da99
Content-Type: application/json

--- request body ---
{"handle":"qa-b16f88e99866","password":"****"}

--- response: 200 in 62 ms ---
Date: Thu, 17 Dec 2026 08:35:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-0faebba5-1ca9-4ea1-9ffc-092c2264da99
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_13a87fe5-8593-4759-b0e2-1b9af366c52a"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0efe8edb-0bd7-440c-966e-bb4c91b62e7c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0efe8edb-0bd7-440c-966e-bb4c91b62e7c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4e5d0760d0ea","subject":"Error contract","message":"Hi"}

--- response: 201 in 79 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/json
X-Correlation-Id: qa-0efe8edb-0bd7-440c-966e-bb4c91b62e7c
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
Location: /v1/conversations/cnv_513de57a-e68b-4848-a061-17164830580f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_513de57a-e68b-4848-a061-17164830580f","subject":"Error contract","status":"open","region":"eu","participants":["qa-b16f88e99866","qa-4e5d0760d0ea"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:35:57.048178013Z"}
```

## 5. POST /v1/accounts

```text
#5 POST http://localhost:7070/v1/accounts
correlation: qa-88cdd3ff-30c0-4b49-8d23-3673291620e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88cdd3ff-30c0-4b49-8d23-3673291620e0
Content-Type: application/json

--- request body ---
{"broken": 

--- response: 400 in 28 ms ---
Date: Thu, 17 Dec 2026 08:35:57 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-88cdd3ff-30c0-4b49-8d23-3673291620e0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 555
RateLimit-Reset: 9
Content-Length: 253

{"type":"https://reference-service.example/problems/malformed-json","title":"Malformed JSON body","status":400,"detail":"The body is not valid JSON for this operation.","instance":"/v1/accounts","correlationId":"qa-88cdd3ff-30c0-4b49-8d23-3673291620e0"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-14f82ef8-8c82-435e-abb1-b5a6ca33dcdf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-14f82ef8-8c82-435e-abb1-b5a6ca33dcdf
Content-Type: application/json

--- request body ---
{"handle":"qa-4e5d0760d0ea","password":"****"}

--- response: 200 in 60 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/json
X-Correlation-Id: qa-14f82ef8-8c82-435e-abb1-b5a6ca33dcdf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 541
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e5d17117-279a-421a-8ff7-d08821d1f069"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a4cbd8aa-e81b-47ed-b264-7869fe378a50

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a4cbd8aa-e81b-47ed-b264-7869fe378a50
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a4cbd8aa-e81b-47ed-b264-7869fe378a50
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
correlation: qa-190d392e-b584-4ee2-81eb-0e941c9bf61b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-190d392e-b584-4ee2-81eb-0e941c9bf61b
Content-Type: application/json

--- request body ---
{"handle":"qa-4e5d0760d0ea","password":"****"}

--- response: 401 in 23 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-190d392e-b584-4ee2-81eb-0e941c9bf61b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 528
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-190d392e-b584-4ee2-81eb-0e941c9bf61b"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b94c3ad7-c1ae-47d2-8cd9-6d4234faa939

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b94c3ad7-c1ae-47d2-8cd9-6d4234faa939
Content-Type: application/json

--- response: 204 in 27 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b94c3ad7-c1ae-47d2-8cd9-6d4234faa939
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
correlation: qa-6453bb9e-c6bf-494d-b17c-82fe69f29fa2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6453bb9e-c6bf-494d-b17c-82fe69f29fa2
Content-Type: application/json

--- request body ---
{"handle":"qa-b16f88e99866","password":"****"}

--- response: 401 in 23 ms ---
Date: Thu, 17 Dec 2026 08:35:58 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6453bb9e-c6bf-494d-b17c-82fe69f29fa2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 518
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-6453bb9e-c6bf-494d-b17c-82fe69f29fa2"}
```
