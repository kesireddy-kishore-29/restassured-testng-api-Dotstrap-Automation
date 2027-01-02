# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 422]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[2]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 480 | `qa-ef4157f8-e304-419a-a080-5cfbb0a690cc` |
| 2 | `POST /v1/accounts` | 201 | 29 | `qa-4c75a1bd-930c-4d90-a772-9266a3aeea20` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-12be3bc5-f4b1-4e32-8a6d-bebdaa33b550` |
| 4 | `POST /v1/conversations` | 201 | 75 | `qa-55c41d8d-fa90-42f8-8cb5-3fdc91b23960` |
| 5 | `POST /v1/auth/token` | 422 | 50 | `qa-cee560bd-e42d-48af-9c8c-a94b1dc03532` |
| 6 | `POST /v1/auth/token` | 200 | 45 | `qa-b45829b0-bb14-4115-8cb2-cdcc37eb4059` |
| 7 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-55318c7d-378a-40af-814b-30a8f33e00bc` |
| 8 | `POST /v1/auth/token` | 401 | 59 | `qa-3cb475f0-c305-48fa-abbd-36ea16599193` |
| 9 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-e153a976-ae45-4a54-8d72-438d898b73fc` |
| 10 | `POST /v1/auth/token` | 401 | 16 | `qa-99d75cd6-647d-4de2-9c15-d2594000e0fe` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ef4157f8-e304-419a-a080-5cfbb0a690cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef4157f8-e304-419a-a080-5cfbb0a690cc
Content-Type: application/json

--- request body ---
{"handle":"qa-bbc053041761","displayName":"QA bbc053041761","password":"****","region":"eu"}

--- response: 201 in 480 ms ---
Date: Mon, 28 Dec 2026 09:57:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef4157f8-e304-419a-a080-5cfbb0a690cc
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 597
RateLimit-Reset: 10
Location: /v1/accounts/qa-bbc053041761
X-Served-Region: eu
Content-Length: 181

{"id":"acc_a82d931c-fc51-4a7d-8f7d-a9b730e54ce8","handle":"qa-bbc053041761","displayName":"QA bbc053041761","region":"eu","role":"user","createdAt":"2026-12-28T09:57:22.965512403Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4c75a1bd-930c-4d90-a772-9266a3aeea20

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4c75a1bd-930c-4d90-a772-9266a3aeea20
Content-Type: application/json

--- request body ---
{"handle":"qa-6c3170ad905d","displayName":"QA 6c3170ad905d","password":"****","region":"eu"}

--- response: 201 in 29 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-4c75a1bd-930c-4d90-a772-9266a3aeea20
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 580
RateLimit-Reset: 10
Location: /v1/accounts/qa-6c3170ad905d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_20a3146d-e7b2-4873-9dc0-b87535365f97","handle":"qa-6c3170ad905d","displayName":"QA 6c3170ad905d","region":"eu","role":"user","createdAt":"2026-12-28T09:57:23.359815146Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-12be3bc5-f4b1-4e32-8a6d-bebdaa33b550

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-12be3bc5-f4b1-4e32-8a6d-bebdaa33b550
Content-Type: application/json

--- request body ---
{"handle":"qa-bbc053041761","password":"****"}

--- response: 200 in 39 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-12be3bc5-f4b1-4e32-8a6d-bebdaa33b550
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_a82d931c-fc51-4a7d-8f7d-a9b730e54ce8"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-55c41d8d-fa90-42f8-8cb5-3fdc91b23960

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55c41d8d-fa90-42f8-8cb5-3fdc91b23960
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-6c3170ad905d","subject":"Error contract","message":"Hi"}

--- response: 201 in 75 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/json
X-Correlation-Id: qa-55c41d8d-fa90-42f8-8cb5-3fdc91b23960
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
Location: /v1/conversations/cnv_6c73d608-b960-4992-a0c1-875ff5f3b3b7
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_6c73d608-b960-4992-a0c1-875ff5f3b3b7","subject":"Error contract","status":"open","region":"eu","participants":["qa-bbc053041761","qa-6c3170ad905d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:23.553058494Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-cee560bd-e42d-48af-9c8c-a94b1dc03532

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cee560bd-e42d-48af-9c8c-a94b1dc03532
Content-Type: application/json

--- request body ---
{"handle":"qa-bbc053041761","password":"****","ttlSeconds":0}

--- response: 422 in 50 ms ---
Date: Mon, 28 Dec 2026 09:57:23 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cee560bd-e42d-48af-9c8c-a94b1dc03532
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 551
RateLimit-Reset: 10
Content-Length: 294

{"type":"https://reference-service.example/problems/validation-failed","title":"Validation failed","status":422,"detail":"One or more fields are invalid.","instance":"/v1/auth/token","correlationId":"qa-cee560bd-e42d-48af-9c8c-a94b1dc03532","errors":[{"field":"ttlSeconds","message":"1-3600"}]}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-b45829b0-bb14-4115-8cb2-cdcc37eb4059

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b45829b0-bb14-4115-8cb2-cdcc37eb4059
Content-Type: application/json

--- request body ---
{"handle":"qa-6c3170ad905d","password":"****"}

--- response: 200 in 45 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-b45829b0-bb14-4115-8cb2-cdcc37eb4059
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 526
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_20a3146d-e7b2-4873-9dc0-b87535365f97"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-55318c7d-378a-40af-814b-30a8f33e00bc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-55318c7d-378a-40af-814b-30a8f33e00bc
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-55318c7d-378a-40af-814b-30a8f33e00bc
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
correlation: qa-3cb475f0-c305-48fa-abbd-36ea16599193

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3cb475f0-c305-48fa-abbd-36ea16599193
Content-Type: application/json

--- request body ---
{"handle":"qa-6c3170ad905d","password":"****"}

--- response: 401 in 59 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3cb475f0-c305-48fa-abbd-36ea16599193
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 514
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3cb475f0-c305-48fa-abbd-36ea16599193"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e153a976-ae45-4a54-8d72-438d898b73fc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e153a976-ae45-4a54-8d72-438d898b73fc
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e153a976-ae45-4a54-8d72-438d898b73fc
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
correlation: qa-99d75cd6-647d-4de2-9c15-d2594000e0fe

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99d75cd6-647d-4de2-9c15-d2594000e0fe
Content-Type: application/json

--- request body ---
{"handle":"qa-bbc053041761","password":"****"}

--- response: 401 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-99d75cd6-647d-4de2-9c15-d2594000e0fe
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 499
RateLimit-Reset: 9
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-99d75cd6-647d-4de2-9c15-d2594000e0fe"}
```
