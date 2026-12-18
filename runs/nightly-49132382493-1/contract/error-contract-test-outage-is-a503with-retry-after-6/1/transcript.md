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
| 1 | `POST /v1/accounts` | 201 | 42 | `qa-34ff43c9-0aab-46c8-b7bb-e049ce58025d` |
| 2 | `POST /v1/accounts` | 201 | 52 | `qa-510c6599-e534-489c-9350-bd29586396fc` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-8e1c26f6-02e3-4b6b-9506-9b45a2deec28` |
| 4 | `POST /v1/conversations` | 201 | 30 | `qa-2ce68e01-693d-4d6b-b902-72a228ffa724` |
| 5 | `POST /v1/conversations` | 503 | 21 | `qa-17f3ce4f-0062-4276-982b-4000e8ef89b8` |
| 6 | `POST /v1/auth/token` | 200 | 40 | `qa-cb267b74-0d79-43c4-a46d-fa62357db5ce` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-ed92b701-3404-4a79-a65e-57463b2d93fe` |
| 8 | `POST /v1/auth/token` | 401 | 25 | `qa-fcbb6d1d-d9e6-4bd1-baa9-0a02d5f20276` |
| 9 | `DELETE /v1/accounts/me` | 204 | 23 | `qa-207f45c7-945e-469c-8cd2-79ecc45135a2` |
| 10 | `POST /v1/auth/token` | 401 | 24 | `qa-64ff13c0-9141-4772-b458-4ebc866fd047` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-34ff43c9-0aab-46c8-b7bb-e049ce58025d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34ff43c9-0aab-46c8-b7bb-e049ce58025d
Content-Type: application/json

--- request body ---
{"handle":"qa-6c25a7fe5461","displayName":"QA 6c25a7fe5461","password":"****","region":"eu"}

--- response: 201 in 42 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-34ff43c9-0aab-46c8-b7bb-e049ce58025d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 471
RateLimit-Reset: 7
Location: /v1/accounts/qa-6c25a7fe5461
X-Served-Region: eu
Content-Length: 181

{"id":"acc_da795089-dcd0-48fc-9ed9-5e8cc34ee1b0","handle":"qa-6c25a7fe5461","displayName":"QA 6c25a7fe5461","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.107085411Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-510c6599-e534-489c-9350-bd29586396fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-510c6599-e534-489c-9350-bd29586396fc
Content-Type: application/json

--- request body ---
{"handle":"qa-e44815c8b2dc","displayName":"QA e44815c8b2dc","password":"****","region":"eu"}

--- response: 201 in 52 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-510c6599-e534-489c-9350-bd29586396fc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 457
RateLimit-Reset: 7
Location: /v1/accounts/qa-e44815c8b2dc
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e7cb15f2-8338-46a8-99f4-e8b7c7ce0d83","handle":"qa-e44815c8b2dc","displayName":"QA e44815c8b2dc","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.222049107Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8e1c26f6-02e3-4b6b-9506-9b45a2deec28

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e1c26f6-02e3-4b6b-9506-9b45a2deec28
Content-Type: application/json

--- request body ---
{"handle":"qa-6c25a7fe5461","password":"****"}

--- response: 200 in 37 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-8e1c26f6-02e3-4b6b-9506-9b45a2deec28
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 449
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_da795089-dcd0-48fc-9ed9-5e8cc34ee1b0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-2ce68e01-693d-4d6b-b902-72a228ffa724

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2ce68e01-693d-4d6b-b902-72a228ffa724
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e44815c8b2dc","subject":"Error contract","message":"Hi"}

--- response: 201 in 30 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-2ce68e01-693d-4d6b-b902-72a228ffa724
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
Location: /v1/conversations/cnv_45766ad1-45b5-4739-8f80-21a707e06e59
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_45766ad1-45b5-4739-8f80-21a707e06e59","subject":"Error contract","status":"open","region":"eu","participants":["qa-6c25a7fe5461","qa-e44815c8b2dc"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:40.344266433Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-17f3ce4f-0062-4276-982b-4000e8ef89b8

--- request headers ---
Accept: application/json
X-Fault-Key: 25af13ee-75f0-4b3b-82b8-1adbdf3a9426
X-Fault: unavailable-once
X-Correlation-Id: qa-17f3ce4f-0062-4276-982b-4000e8ef89b8
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6c25a7fe5461","subject":"Probe","message":"Hi"}

--- response: 503 in 21 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-17f3ce4f-0062-4276-982b-4000e8ef89b8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-17f3ce4f-0062-4276-982b-4000e8ef89b8"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-cb267b74-0d79-43c4-a46d-fa62357db5ce

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cb267b74-0d79-43c4-a46d-fa62357db5ce
Content-Type: application/json

--- request body ---
{"handle":"qa-e44815c8b2dc","password":"****"}

--- response: 200 in 40 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-cb267b74-0d79-43c4-a46d-fa62357db5ce
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 434
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e7cb15f2-8338-46a8-99f4-e8b7c7ce0d83"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ed92b701-3404-4a79-a65e-57463b2d93fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ed92b701-3404-4a79-a65e-57463b2d93fe
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ed92b701-3404-4a79-a65e-57463b2d93fe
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
correlation: qa-fcbb6d1d-d9e6-4bd1-baa9-0a02d5f20276

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fcbb6d1d-d9e6-4bd1-baa9-0a02d5f20276
Content-Type: application/json

--- request body ---
{"handle":"qa-e44815c8b2dc","password":"****"}

--- response: 401 in 25 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fcbb6d1d-d9e6-4bd1-baa9-0a02d5f20276
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 423
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fcbb6d1d-d9e6-4bd1-baa9-0a02d5f20276"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-207f45c7-945e-469c-8cd2-79ecc45135a2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-207f45c7-945e-469c-8cd2-79ecc45135a2
Content-Type: application/json

--- response: 204 in 23 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-207f45c7-945e-469c-8cd2-79ecc45135a2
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
correlation: qa-64ff13c0-9141-4772-b458-4ebc866fd047

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-64ff13c0-9141-4772-b458-4ebc866fd047
Content-Type: application/json

--- request body ---
{"handle":"qa-6c25a7fe5461","password":"****"}

--- response: 401 in 24 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-64ff13c0-9141-4772-b458-4ebc866fd047
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 415
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-64ff13c0-9141-4772-b458-4ebc866fd047"}
```
