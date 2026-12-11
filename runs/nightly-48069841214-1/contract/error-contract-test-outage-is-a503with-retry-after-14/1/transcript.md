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
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-28efa58d-966a-4f52-9b5f-130e42a08e95` |
| 2 | `POST /v1/accounts` | 201 | 48 | `qa-a80094d2-c028-45c7-bff8-93c1fb35d5dd` |
| 3 | `POST /v1/auth/token` | 200 | 61 | `qa-cf377507-5d7e-4280-b3f0-f7b8c22845af` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-b9b7f0d3-0435-4fa4-8927-4c86f0778676` |
| 5 | `GET /v1/credits/ledger` | 503 | 20 | `qa-c71df4b0-b5f2-439a-85ad-322019aa873d` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-145b4296-2371-403f-9e3e-0cd1e7f81d1a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-27a173b4-5d68-4a84-a349-874cc829e5b3` |
| 8 | `POST /v1/auth/token` | 401 | 28 | `qa-20ee0114-5ed1-4903-a0fc-0d375cc1e235` |
| 9 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-50b19880-713f-410c-901c-28b5fa581433` |
| 10 | `POST /v1/auth/token` | 401 | 13 | `qa-224be45a-8043-43f5-b124-f5d116862fbd` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-28efa58d-966a-4f52-9b5f-130e42a08e95

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-28efa58d-966a-4f52-9b5f-130e42a08e95
Content-Type: application/json

--- request body ---
{"handle":"qa-b79a50c497eb","displayName":"QA b79a50c497eb","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-28efa58d-966a-4f52-9b5f-130e42a08e95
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
Location: /v1/accounts/qa-b79a50c497eb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_98727021-655d-4ea0-9836-9b071f4fbb80","handle":"qa-b79a50c497eb","displayName":"QA b79a50c497eb","region":"eu","role":"user","createdAt":"2026-12-08T13:25:20.395294077Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a80094d2-c028-45c7-bff8-93c1fb35d5dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a80094d2-c028-45c7-bff8-93c1fb35d5dd
Content-Type: application/json

--- request body ---
{"handle":"qa-6b6ad9b65f9a","displayName":"QA 6b6ad9b65f9a","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a80094d2-c028-45c7-bff8-93c1fb35d5dd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 342
RateLimit-Reset: 7
Location: /v1/accounts/qa-6b6ad9b65f9a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ad307f9a-f2af-4a23-9098-38e044c9fa4a","handle":"qa-6b6ad9b65f9a","displayName":"QA 6b6ad9b65f9a","region":"eu","role":"user","createdAt":"2026-12-08T13:25:20.459420512Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-cf377507-5d7e-4280-b3f0-f7b8c22845af

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf377507-5d7e-4280-b3f0-f7b8c22845af
Content-Type: application/json

--- request body ---
{"handle":"qa-b79a50c497eb","password":"****"}

--- response: 200 in 61 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf377507-5d7e-4280-b3f0-f7b8c22845af
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 340
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_98727021-655d-4ea0-9836-9b071f4fbb80"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b9b7f0d3-0435-4fa4-8927-4c86f0778676

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b9b7f0d3-0435-4fa4-8927-4c86f0778676
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6b6ad9b65f9a","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-b9b7f0d3-0435-4fa4-8927-4c86f0778676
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
Location: /v1/conversations/cnv_c9a7e7ac-3663-4ba8-ba75-def5a25193ac
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c9a7e7ac-3663-4ba8-ba75-def5a25193ac","subject":"Error contract","status":"open","region":"eu","participants":["qa-b79a50c497eb","qa-6b6ad9b65f9a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:20.581824225Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-c71df4b0-b5f2-439a-85ad-322019aa873d

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: dfc03c92-d191-4a89-ab3c-4ef1c78bb30d
X-Correlation-Id: qa-c71df4b0-b5f2-439a-85ad-322019aa873d
Content-Type: application/json

--- response: 503 in 20 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c71df4b0-b5f2-439a-85ad-322019aa873d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 262

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/ledger","correlationId":"qa-c71df4b0-b5f2-439a-85ad-322019aa873d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-145b4296-2371-403f-9e3e-0cd1e7f81d1a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-145b4296-2371-403f-9e3e-0cd1e7f81d1a
Content-Type: application/json

--- request body ---
{"handle":"qa-6b6ad9b65f9a","password":"****"}

--- response: 200 in 32 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-145b4296-2371-403f-9e3e-0cd1e7f81d1a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 327
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ad307f9a-f2af-4a23-9098-38e044c9fa4a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-27a173b4-5d68-4a84-a349-874cc829e5b3

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-27a173b4-5d68-4a84-a349-874cc829e5b3
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-27a173b4-5d68-4a84-a349-874cc829e5b3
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
correlation: qa-20ee0114-5ed1-4903-a0fc-0d375cc1e235

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20ee0114-5ed1-4903-a0fc-0d375cc1e235
Content-Type: application/json

--- request body ---
{"handle":"qa-6b6ad9b65f9a","password":"****"}

--- response: 401 in 28 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-20ee0114-5ed1-4903-a0fc-0d375cc1e235
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 317
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-20ee0114-5ed1-4903-a0fc-0d375cc1e235"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-50b19880-713f-410c-901c-28b5fa581433

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-50b19880-713f-410c-901c-28b5fa581433
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-50b19880-713f-410c-901c-28b5fa581433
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
correlation: qa-224be45a-8043-43f5-b124-f5d116862fbd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-224be45a-8043-43f5-b124-f5d116862fbd
Content-Type: application/json

--- request body ---
{"handle":"qa-b79a50c497eb","password":"****"}

--- response: 401 in 13 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-224be45a-8043-43f5-b124-f5d116862fbd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 309
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-224be45a-8043-43f5-b124-f5d116862fbd"}
```
