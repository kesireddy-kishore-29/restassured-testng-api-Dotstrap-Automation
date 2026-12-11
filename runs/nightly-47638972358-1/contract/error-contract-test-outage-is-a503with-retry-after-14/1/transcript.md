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
| 1 | `POST /v1/accounts` | 201 | 28 | `qa-fea434cf-98aa-4875-9ad3-5aba5675d0a6` |
| 2 | `POST /v1/accounts` | 201 | 23 | `qa-2e5943d0-61c2-486d-9500-ce148df01e66` |
| 3 | `POST /v1/auth/token` | 200 | 47 | `qa-5ef991a2-0df6-453e-a237-1933a0dd0475` |
| 4 | `POST /v1/conversations` | 201 | 7 | `qa-afb231a4-ff9c-4d46-be95-495a731c389f` |
| 5 | `GET /v1/credits/ledger` | 503 | 12 | `qa-661e35f4-ed37-4b08-8a24-87bc7667f300` |
| 6 | `POST /v1/auth/token` | 200 | 8 | `qa-88841097-cb59-4481-813f-fa4a2ff2a318` |
| 7 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-78a6b8ed-8589-470d-95c6-03f3dd076cfb` |
| 8 | `POST /v1/auth/token` | 401 | 9 | `qa-3179d89a-bfcc-4560-a93d-5f62c88f6f4c` |
| 9 | `DELETE /v1/accounts/me` | 204 | 11 | `qa-7268d1fc-d72e-4248-8cf4-e0287a53037b` |
| 10 | `POST /v1/auth/token` | 401 | 45 | `qa-435023e8-7e0b-4434-a814-4f866d15d7ed` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-fea434cf-98aa-4875-9ad3-5aba5675d0a6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fea434cf-98aa-4875-9ad3-5aba5675d0a6
Content-Type: application/json

--- request body ---
{"handle":"qa-4d592cc0091a","displayName":"QA 4d592cc0091a","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-fea434cf-98aa-4875-9ad3-5aba5675d0a6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 352
RateLimit-Reset: 7
Location: /v1/accounts/qa-4d592cc0091a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_506c1b6d-6d0b-4414-b356-0e76161ab962","handle":"qa-4d592cc0091a","displayName":"QA 4d592cc0091a","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.201806859Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-2e5943d0-61c2-486d-9500-ce148df01e66

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e5943d0-61c2-486d-9500-ce148df01e66
Content-Type: application/json

--- request body ---
{"handle":"qa-662b9febb3e8","displayName":"QA 662b9febb3e8","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-2e5943d0-61c2-486d-9500-ce148df01e66
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 349
RateLimit-Reset: 7
Location: /v1/accounts/qa-662b9febb3e8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_68eab171-7c0d-4e3c-9e43-a14321c4601b","handle":"qa-662b9febb3e8","displayName":"QA 662b9febb3e8","region":"eu","role":"user","createdAt":"2026-12-06T10:33:03.240373842Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-5ef991a2-0df6-453e-a237-1933a0dd0475

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ef991a2-0df6-453e-a237-1933a0dd0475
Content-Type: application/json

--- request body ---
{"handle":"qa-4d592cc0091a","password":"****"}

--- response: 200 in 47 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ef991a2-0df6-453e-a237-1933a0dd0475
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 343
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_506c1b6d-6d0b-4414-b356-0e76161ab962"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-afb231a4-ff9c-4d46-be95-495a731c389f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-afb231a4-ff9c-4d46-be95-495a731c389f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-662b9febb3e8","subject":"Error contract","message":"Hi"}

--- response: 201 in 7 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-afb231a4-ff9c-4d46-be95-495a731c389f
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
Location: /v1/conversations/cnv_4c9ad633-048c-45e2-a1f6-9c36e4618890
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_4c9ad633-048c-45e2-a1f6-9c36e4618890","subject":"Error contract","status":"open","region":"eu","participants":["qa-4d592cc0091a","qa-662b9febb3e8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:03.322021880Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-661e35f4-ed37-4b08-8a24-87bc7667f300

--- request headers ---
Accept: application/json
X-Fault-Key: f8c8f4ba-2a8e-4bb0-82ce-fb2b69cb6f97
X-Fault: unavailable-once
X-Correlation-Id: qa-661e35f4-ed37-4b08-8a24-87bc7667f300
Content-Type: application/json

--- response: 503 in 12 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-661e35f4-ed37-4b08-8a24-87bc7667f300
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 262

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/ledger","correlationId":"qa-661e35f4-ed37-4b08-8a24-87bc7667f300"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-88841097-cb59-4481-813f-fa4a2ff2a318

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-88841097-cb59-4481-813f-fa4a2ff2a318
Content-Type: application/json

--- request body ---
{"handle":"qa-662b9febb3e8","password":"****"}

--- response: 200 in 8 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/json
X-Correlation-Id: qa-88841097-cb59-4481-813f-fa4a2ff2a318
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 328
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_68eab171-7c0d-4e3c-9e43-a14321c4601b"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-78a6b8ed-8589-470d-95c6-03f3dd076cfb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78a6b8ed-8589-470d-95c6-03f3dd076cfb
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-78a6b8ed-8589-470d-95c6-03f3dd076cfb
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
correlation: qa-3179d89a-bfcc-4560-a93d-5f62c88f6f4c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3179d89a-bfcc-4560-a93d-5f62c88f6f4c
Content-Type: application/json

--- request body ---
{"handle":"qa-662b9febb3e8","password":"****"}

--- response: 401 in 9 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3179d89a-bfcc-4560-a93d-5f62c88f6f4c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 320
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3179d89a-bfcc-4560-a93d-5f62c88f6f4c"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7268d1fc-d72e-4248-8cf4-e0287a53037b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7268d1fc-d72e-4248-8cf4-e0287a53037b
Content-Type: application/json

--- response: 204 in 11 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7268d1fc-d72e-4248-8cf4-e0287a53037b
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
correlation: qa-435023e8-7e0b-4434-a814-4f866d15d7ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-435023e8-7e0b-4434-a814-4f866d15d7ed
Content-Type: application/json

--- request body ---
{"handle":"qa-4d592cc0091a","password":"****"}

--- response: 401 in 45 ms ---
Date: Sun, 06 Dec 2026 10:33:03 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-435023e8-7e0b-4434-a814-4f866d15d7ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 313
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-435023e8-7e0b-4434-a814-4f866d15d7ed"}
```
