# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[12]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 50 | `qa-c1998abc-618f-4466-9ea0-0cd14967f13e` |
| 2 | `POST /v1/accounts` | 201 | 65 | `qa-c6ba687e-ae02-4290-8f3c-9dd15baa0b32` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-fa6920f6-b277-4e15-a5a0-59b596cb9623` |
| 4 | `POST /v1/conversations` | 201 | 12 | `qa-3cc647fa-fafe-4de6-8b1e-cf48e9208116` |
| 5 | `POST /v1/conversations/{id}/close` | 503 | 25 | `qa-5bf8ca08-971c-4807-ae7c-85a7c5b20943` |
| 6 | `POST /v1/auth/token` | 200 | 19 | `qa-b5ed417f-fe97-4e39-bba0-8a87cc1e02ee` |
| 7 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-b4d975ed-a7c2-41ca-94ac-aae2774937cf` |
| 8 | `POST /v1/auth/token` | 401 | 24 | `qa-16b7280f-5ee5-479e-9e10-6c12419f904e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-bddf0c9d-809d-446e-a37f-9b0fb21e57ac` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-e874792d-2430-4205-a6f7-297a74064a1c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c1998abc-618f-4466-9ea0-0cd14967f13e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c1998abc-618f-4466-9ea0-0cd14967f13e
Content-Type: application/json

--- request body ---
{"handle":"qa-e34c8940f172","displayName":"QA e34c8940f172","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-c1998abc-618f-4466-9ea0-0cd14967f13e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 360
RateLimit-Reset: 6
Location: /v1/accounts/qa-e34c8940f172
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a628e8ee-d7fb-4d7f-8645-23f139bf87e6","handle":"qa-e34c8940f172","displayName":"QA e34c8940f172","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.668035211Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-c6ba687e-ae02-4290-8f3c-9dd15baa0b32

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c6ba687e-ae02-4290-8f3c-9dd15baa0b32
Content-Type: application/json

--- request body ---
{"handle":"qa-99bf4215ba1d","displayName":"QA 99bf4215ba1d","password":"****","region":"eu"}

--- response: 201 in 65 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-c6ba687e-ae02-4290-8f3c-9dd15baa0b32
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 350
RateLimit-Reset: 6
Location: /v1/accounts/qa-99bf4215ba1d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_400e36ff-4ba3-4172-966b-0c912c0a5942","handle":"qa-99bf4215ba1d","displayName":"QA 99bf4215ba1d","region":"eu","role":"user","createdAt":"2026-12-15T21:50:32.751219723Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-fa6920f6-b277-4e15-a5a0-59b596cb9623

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fa6920f6-b277-4e15-a5a0-59b596cb9623
Content-Type: application/json

--- request body ---
{"handle":"qa-e34c8940f172","password":"****"}

--- response: 200 in 22 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-fa6920f6-b277-4e15-a5a0-59b596cb9623
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 342
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a628e8ee-d7fb-4d7f-8645-23f139bf87e6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3cc647fa-fafe-4de6-8b1e-cf48e9208116

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3cc647fa-fafe-4de6-8b1e-cf48e9208116
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-99bf4215ba1d","subject":"Error contract","message":"Hi"}

--- response: 201 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-3cc647fa-fafe-4de6-8b1e-cf48e9208116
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
Location: /v1/conversations/cnv_1ede33d1-867f-4912-813e-d7768a096709
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1ede33d1-867f-4912-813e-d7768a096709","subject":"Error contract","status":"open","region":"eu","participants":["qa-e34c8940f172","qa-99bf4215ba1d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:32.823406431Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_1ede33d1-867f-4912-813e-d7768a096709/close
correlation: qa-5bf8ca08-971c-4807-ae7c-85a7c5b20943

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 9c8aebc4-a5a2-424d-869c-ed3dd50279f4
X-Correlation-Id: qa-5bf8ca08-971c-4807-ae7c-85a7c5b20943
Content-Type: application/json

--- response: 503 in 25 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5bf8ca08-971c-4807-ae7c-85a7c5b20943
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 308

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_1ede33d1-867f-4912-813e-d7768a096709/close","correlationId":"qa-5bf8ca08-971c-4807-ae7c-85a7c5b20943"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b5ed417f-fe97-4e39-bba0-8a87cc1e02ee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b5ed417f-fe97-4e39-bba0-8a87cc1e02ee
Content-Type: application/json

--- request body ---
{"handle":"qa-99bf4215ba1d","password":"****"}

--- response: 200 in 19 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: application/json
X-Correlation-Id: qa-b5ed417f-fe97-4e39-bba0-8a87cc1e02ee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 332
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_400e36ff-4ba3-4172-966b-0c912c0a5942"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-b4d975ed-a7c2-41ca-94ac-aae2774937cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b4d975ed-a7c2-41ca-94ac-aae2774937cf
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 15 Dec 2026 21:50:32 GMT
Content-Type: text/plain
X-Correlation-Id: qa-b4d975ed-a7c2-41ca-94ac-aae2774937cf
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
correlation: qa-16b7280f-5ee5-479e-9e10-6c12419f904e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-16b7280f-5ee5-479e-9e10-6c12419f904e
Content-Type: application/json

--- request body ---
{"handle":"qa-99bf4215ba1d","password":"****"}

--- response: 401 in 24 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-16b7280f-5ee5-479e-9e10-6c12419f904e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 326
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-16b7280f-5ee5-479e-9e10-6c12419f904e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bddf0c9d-809d-446e-a37f-9b0fb21e57ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bddf0c9d-809d-446e-a37f-9b0fb21e57ac
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: text/plain
X-Correlation-Id: qa-bddf0c9d-809d-446e-a37f-9b0fb21e57ac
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
correlation: qa-e874792d-2430-4205-a6f7-297a74064a1c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e874792d-2430-4205-a6f7-297a74064a1c
Content-Type: application/json

--- request body ---
{"handle":"qa-e34c8940f172","password":"****"}

--- response: 401 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:33 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e874792d-2430-4205-a6f7-297a74064a1c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 318
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e874792d-2430-4205-a6f7-297a74064a1c"}
```
