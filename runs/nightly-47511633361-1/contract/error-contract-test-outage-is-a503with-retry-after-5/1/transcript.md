# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/{handle}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[5]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 47 | `qa-2d95b638-8bd8-4e78-9a8b-320863eb8e63` |
| 2 | `POST /v1/accounts` | 201 | 47 | `qa-40835653-3019-49dc-badb-d6d59633df0f` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-8cc723d1-e48a-410b-b23d-5971c778541d` |
| 4 | `POST /v1/conversations` | 201 | 31 | `qa-1b4f452a-2e02-404d-8e95-a283a7df42d5` |
| 5 | `GET /v1/accounts/{handle}` | 503 | 30 | `qa-edb9998c-bf29-4695-b68d-819b75ee011e` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-49513c65-293a-4200-8713-7db7e6163821` |
| 7 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-94c1d796-b1b9-41fd-b7ca-b9521b56d593` |
| 8 | `POST /v1/auth/token` | 401 | 16 | `qa-3b1993eb-643c-4960-b821-095898804e84` |
| 9 | `DELETE /v1/accounts/me` | 204 | 33 | `qa-be685dbc-9f87-445b-99e7-e6983871829c` |
| 10 | `POST /v1/auth/token` | 401 | 17 | `qa-ac8e7945-76f6-435c-b0f1-55a3ac80865d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2d95b638-8bd8-4e78-9a8b-320863eb8e63

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d95b638-8bd8-4e78-9a8b-320863eb8e63
Content-Type: application/json

--- request body ---
{"handle":"qa-5412d105a8cd","displayName":"QA 5412d105a8cd","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-2d95b638-8bd8-4e78-9a8b-320863eb8e63
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 487
RateLimit-Reset: 8
Location: /v1/accounts/qa-5412d105a8cd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_432ed606-97c0-4f40-a841-c49193c7d16c","handle":"qa-5412d105a8cd","displayName":"QA 5412d105a8cd","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.490506972Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-40835653-3019-49dc-badb-d6d59633df0f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-40835653-3019-49dc-badb-d6d59633df0f
Content-Type: application/json

--- request body ---
{"handle":"qa-8030f58e5909","displayName":"QA 8030f58e5909","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-40835653-3019-49dc-badb-d6d59633df0f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 470
RateLimit-Reset: 8
Location: /v1/accounts/qa-8030f58e5909
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c53c8844-04ec-457e-affc-a6b0a09cf874","handle":"qa-8030f58e5909","displayName":"QA 8030f58e5909","region":"eu","role":"user","createdAt":"2026-12-05T10:53:49.552014603Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8cc723d1-e48a-410b-b23d-5971c778541d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8cc723d1-e48a-410b-b23d-5971c778541d
Content-Type: application/json

--- request body ---
{"handle":"qa-5412d105a8cd","password":"****"}

--- response: 200 in 39 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-8cc723d1-e48a-410b-b23d-5971c778541d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 459
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_432ed606-97c0-4f40-a841-c49193c7d16c"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-1b4f452a-2e02-404d-8e95-a283a7df42d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1b4f452a-2e02-404d-8e95-a283a7df42d5
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8030f58e5909","subject":"Error contract","message":"Hi"}

--- response: 201 in 31 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-1b4f452a-2e02-404d-8e95-a283a7df42d5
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
Location: /v1/conversations/cnv_f38b4317-6415-4677-86fc-aaf34e742d2f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f38b4317-6415-4677-86fc-aaf34e742d2f","subject":"Error contract","status":"open","region":"eu","participants":["qa-5412d105a8cd","qa-8030f58e5909"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-05T10:53:49.646174321Z"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-5412d105a8cd
correlation: qa-edb9998c-bf29-4695-b68d-819b75ee011e

--- request headers ---
Accept: application/json
X-Fault-Key: 21f13dae-6e33-4ff9-8e2b-b05410f34d39
X-Fault: unavailable-once
X-Correlation-Id: qa-edb9998c-bf29-4695-b68d-819b75ee011e
Content-Type: application/json

--- response: 503 in 30 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-edb9998c-bf29-4695-b68d-819b75ee011e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 272

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/qa-5412d105a8cd","correlationId":"qa-edb9998c-bf29-4695-b68d-819b75ee011e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-49513c65-293a-4200-8713-7db7e6163821

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-49513c65-293a-4200-8713-7db7e6163821
Content-Type: application/json

--- request body ---
{"handle":"qa-8030f58e5909","password":"****"}

--- response: 200 in 31 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-49513c65-293a-4200-8713-7db7e6163821
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 438
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c53c8844-04ec-457e-affc-a6b0a09cf874"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-94c1d796-b1b9-41fd-b7ca-b9521b56d593

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-94c1d796-b1b9-41fd-b7ca-b9521b56d593
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-94c1d796-b1b9-41fd-b7ca-b9521b56d593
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
correlation: qa-3b1993eb-643c-4960-b821-095898804e84

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3b1993eb-643c-4960-b821-095898804e84
Content-Type: application/json

--- request body ---
{"handle":"qa-8030f58e5909","password":"****"}

--- response: 401 in 16 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3b1993eb-643c-4960-b821-095898804e84
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 426
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3b1993eb-643c-4960-b821-095898804e84"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-be685dbc-9f87-445b-99e7-e6983871829c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-be685dbc-9f87-445b-99e7-e6983871829c
Content-Type: application/json

--- response: 204 in 33 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: text/plain
X-Correlation-Id: qa-be685dbc-9f87-445b-99e7-e6983871829c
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
correlation: qa-ac8e7945-76f6-435c-b0f1-55a3ac80865d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ac8e7945-76f6-435c-b0f1-55a3ac80865d
Content-Type: application/json

--- request body ---
{"handle":"qa-5412d105a8cd","password":"****"}

--- response: 401 in 17 ms ---
Date: Sat, 05 Dec 2026 10:53:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ac8e7945-76f6-435c-b0f1-55a3ac80865d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 413
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ac8e7945-76f6-435c-b0f1-55a3ac80865d"}
```
