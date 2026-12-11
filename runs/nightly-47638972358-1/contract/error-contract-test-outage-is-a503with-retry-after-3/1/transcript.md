# Transcript: Every operation answers an outage with a 503 problem and Retry-After [PATCH /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[3]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 55 | `qa-1b167582-c00b-42c0-93cc-31da1d2bd67e` |
| 2 | `POST /v1/accounts` | 201 | 18 | `qa-b15ce91e-a0a3-48c0-9843-0d1ab2caf734` |
| 3 | `POST /v1/auth/token` | 200 | 19 | `qa-d0e47a7f-9f69-4274-a25f-374fce4ab5ea` |
| 4 | `POST /v1/conversations` | 201 | 22 | `qa-0e8dfac4-0779-4581-9711-aecb50c44a03` |
| 5 | `PATCH /v1/accounts/me` | 503 | 24 | `qa-182b6585-6abb-4e96-9ca4-fb92245dd4a5` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-d1b20ae5-4c74-4054-86b6-798c30f9851b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-0ee79da8-9267-4139-9c80-de83da3a8389` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-86d3d781-6955-42b6-a83f-d3226468d920` |
| 9 | `DELETE /v1/accounts/me` | 204 | 48 | `qa-9e993442-23f3-4465-b06a-717e090340f9` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-df47e848-0d32-4be5-96de-f0ec64729dd8` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1b167582-c00b-42c0-93cc-31da1d2bd67e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b167582-c00b-42c0-93cc-31da1d2bd67e
Content-Type: application/json

--- request body ---
{"handle":"qa-a6c66ea6d0db","displayName":"QA a6c66ea6d0db","password":"****","region":"eu"}

--- response: 201 in 55 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b167582-c00b-42c0-93cc-31da1d2bd67e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 574
RateLimit-Reset: 10
Location: /v1/accounts/qa-a6c66ea6d0db
X-Served-Region: eu
Content-Length: 181

{"id":"acc_9a45ef32-4c9e-421a-8804-7c01a45cd54f","handle":"qa-a6c66ea6d0db","displayName":"QA a6c66ea6d0db","region":"eu","role":"user","createdAt":"2026-12-06T10:33:00.977045518Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-b15ce91e-a0a3-48c0-9843-0d1ab2caf734

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b15ce91e-a0a3-48c0-9843-0d1ab2caf734
Content-Type: application/json

--- request body ---
{"handle":"qa-4592f882c6d6","displayName":"QA 4592f882c6d6","password":"****","region":"eu"}

--- response: 201 in 18 ms ---
Date: Sun, 06 Dec 2026 10:33:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-b15ce91e-a0a3-48c0-9843-0d1ab2caf734
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 10
Location: /v1/accounts/qa-4592f882c6d6
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1683722d-c4de-4877-ab79-8ddabb709c5b","handle":"qa-4592f882c6d6","displayName":"QA 4592f882c6d6","region":"eu","role":"user","createdAt":"2026-12-06T10:33:01.004532457Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d0e47a7f-9f69-4274-a25f-374fce4ab5ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0e47a7f-9f69-4274-a25f-374fce4ab5ea
Content-Type: application/json

--- request body ---
{"handle":"qa-a6c66ea6d0db","password":"****"}

--- response: 200 in 19 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0e47a7f-9f69-4274-a25f-374fce4ab5ea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 557
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_9a45ef32-4c9e-421a-8804-7c01a45cd54f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-0e8dfac4-0779-4581-9711-aecb50c44a03

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0e8dfac4-0779-4581-9711-aecb50c44a03
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4592f882c6d6","subject":"Error contract","message":"Hi"}

--- response: 201 in 22 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/json
X-Correlation-Id: qa-0e8dfac4-0779-4581-9711-aecb50c44a03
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
Location: /v1/conversations/cnv_358bb4f1-b1c7-4381-ad9d-0a77a4cdf8ca
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_358bb4f1-b1c7-4381-ad9d-0a77a4cdf8ca","subject":"Error contract","status":"open","region":"eu","participants":["qa-a6c66ea6d0db","qa-4592f882c6d6"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-06T10:33:01.085780081Z"}
```

## 5. PATCH /v1/accounts/me

```text
#5 PATCH http://localhost:7070/v1/accounts/me
correlation: qa-182b6585-6abb-4e96-9ca4-fb92245dd4a5

--- request headers ---
Accept: application/json
X-Fault-Key: 0ad03a8d-ac0d-4107-b394-80011f735aa0
X-Fault: unavailable-once
X-Correlation-Id: qa-182b6585-6abb-4e96-9ca4-fb92245dd4a5
Content-Type: application/json

--- request body ---
{"displayName":"Probe"}

--- response: 503 in 24 ms ---
Date: Sun, 06 Dec 2026 10:33:01 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-182b6585-6abb-4e96-9ca4-fb92245dd4a5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-182b6585-6abb-4e96-9ca4-fb92245dd4a5"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d1b20ae5-4c74-4054-86b6-798c30f9851b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1b20ae5-4c74-4054-86b6-798c30f9851b
Content-Type: application/json

--- request body ---
{"handle":"qa-4592f882c6d6","password":"****"}

--- response: 200 in 32 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/json
X-Correlation-Id: qa-d1b20ae5-4c74-4054-86b6-798c30f9851b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 518
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1683722d-c4de-4877-ab79-8ddabb709c5b"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-0ee79da8-9267-4139-9c80-de83da3a8389

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0ee79da8-9267-4139-9c80-de83da3a8389
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-0ee79da8-9267-4139-9c80-de83da3a8389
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
correlation: qa-86d3d781-6955-42b6-a83f-d3226468d920

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-86d3d781-6955-42b6-a83f-d3226468d920
Content-Type: application/json

--- request body ---
{"handle":"qa-4592f882c6d6","password":"****"}

--- response: 401 in 21 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-86d3d781-6955-42b6-a83f-d3226468d920
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 503
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-86d3d781-6955-42b6-a83f-d3226468d920"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9e993442-23f3-4465-b06a-717e090340f9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e993442-23f3-4465-b06a-717e090340f9
Content-Type: application/json

--- response: 204 in 48 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9e993442-23f3-4465-b06a-717e090340f9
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
correlation: qa-df47e848-0d32-4be5-96de-f0ec64729dd8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-df47e848-0d32-4be5-96de-f0ec64729dd8
Content-Type: application/json

--- request body ---
{"handle":"qa-a6c66ea6d0db","password":"****"}

--- response: 401 in 18 ms ---
Date: Sun, 06 Dec 2026 10:33:02 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-df47e848-0d32-4be5-96de-f0ec64729dd8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 477
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-df47e848-0d32-4be5-96de-f0ec64729dd8"}
```
