# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[8]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 49 | `qa-2cd418fc-650d-4075-a029-b07eafcc76dd` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-ca4c591d-dd6f-47e1-8ba8-cb136cc13146` |
| 3 | `POST /v1/auth/token` | 200 | 41 | `qa-d0f8f756-e359-4e64-a35a-5a995d526058` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-cf4c1e9d-94f6-47b2-8831-5fe703061f1f` |
| 5 | `GET /v1/conversations/{id}` | 503 | 70 | `qa-712c9ae9-4dba-46de-ae47-a7ff8ba41b53` |
| 6 | `POST /v1/auth/token` | 200 | 28 | `qa-6cb03179-d49e-421b-b4c2-a1b24349c980` |
| 7 | `DELETE /v1/accounts/me` | 204 | 26 | `qa-f9b9c88d-3584-4dd2-8bc8-bd8f1439f7de` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-2d05d411-7e31-4dd2-95d5-06e37db8b6d5` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-eab25383-e1a3-4499-8fed-d18c24d780fb` |
| 10 | `POST /v1/auth/token` | 401 | 27 | `qa-9549c1c1-70f4-48f7-a0f0-0f49fd787801` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2cd418fc-650d-4075-a029-b07eafcc76dd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cd418fc-650d-4075-a029-b07eafcc76dd
Content-Type: application/json

--- request body ---
{"handle":"qa-83513801efee","displayName":"QA 83513801efee","password":"****","region":"eu"}

--- response: 201 in 49 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-2cd418fc-650d-4075-a029-b07eafcc76dd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 433
RateLimit-Reset: 7
Location: /v1/accounts/qa-83513801efee
X-Served-Region: eu
Content-Length: 181

{"id":"acc_70102650-9460-4e2d-b7b3-175150e7588d","handle":"qa-83513801efee","displayName":"QA 83513801efee","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.500616911Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-ca4c591d-dd6f-47e1-8ba8-cb136cc13146

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ca4c591d-dd6f-47e1-8ba8-cb136cc13146
Content-Type: application/json

--- request body ---
{"handle":"qa-7c5a59b3ed3c","displayName":"QA 7c5a59b3ed3c","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-ca4c591d-dd6f-47e1-8ba8-cb136cc13146
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 428
RateLimit-Reset: 7
Location: /v1/accounts/qa-7c5a59b3ed3c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_ea4780de-14bf-4c0c-a264-e698868b7d94","handle":"qa-7c5a59b3ed3c","displayName":"QA 7c5a59b3ed3c","region":"eu","role":"user","createdAt":"2026-12-07T11:44:51.553717285Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-d0f8f756-e359-4e64-a35a-5a995d526058

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0f8f756-e359-4e64-a35a-5a995d526058
Content-Type: application/json

--- request body ---
{"handle":"qa-83513801efee","password":"****"}

--- response: 200 in 41 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-d0f8f756-e359-4e64-a35a-5a995d526058
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 421
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_70102650-9460-4e2d-b7b3-175150e7588d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-cf4c1e9d-94f6-47b2-8831-5fe703061f1f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf4c1e9d-94f6-47b2-8831-5fe703061f1f
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7c5a59b3ed3c","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf4c1e9d-94f6-47b2-8831-5fe703061f1f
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
Location: /v1/conversations/cnv_f1bdd272-5b9c-4811-9137-c8bbcc91919c
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f1bdd272-5b9c-4811-9137-c8bbcc91919c","subject":"Error contract","status":"open","region":"eu","participants":["qa-83513801efee","qa-7c5a59b3ed3c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:51.651221520Z"}
```

## 5. GET /v1/conversations/{id}

```text
#5 GET http://localhost:7070/v1/conversations/cnv_f1bdd272-5b9c-4811-9137-c8bbcc91919c
correlation: qa-712c9ae9-4dba-46de-ae47-a7ff8ba41b53

--- request headers ---
Accept: application/json
X-Fault-Key: 39c57a02-cb03-48fb-904f-dbefe1bcf509
X-Fault: unavailable-once
X-Correlation-Id: qa-712c9ae9-4dba-46de-ae47-a7ff8ba41b53
Content-Type: application/json

--- response: 503 in 70 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-712c9ae9-4dba-46de-ae47-a7ff8ba41b53
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 302

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_f1bdd272-5b9c-4811-9137-c8bbcc91919c","correlationId":"qa-712c9ae9-4dba-46de-ae47-a7ff8ba41b53"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-6cb03179-d49e-421b-b4c2-a1b24349c980

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6cb03179-d49e-421b-b4c2-a1b24349c980
Content-Type: application/json

--- request body ---
{"handle":"qa-7c5a59b3ed3c","password":"****"}

--- response: 200 in 28 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: application/json
X-Correlation-Id: qa-6cb03179-d49e-421b-b4c2-a1b24349c980
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 393
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_ea4780de-14bf-4c0c-a264-e698868b7d94"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f9b9c88d-3584-4dd2-8bc8-bd8f1439f7de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f9b9c88d-3584-4dd2-8bc8-bd8f1439f7de
Content-Type: application/json

--- response: 204 in 26 ms ---
Date: Mon, 07 Dec 2026 11:44:51 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f9b9c88d-3584-4dd2-8bc8-bd8f1439f7de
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
correlation: qa-2d05d411-7e31-4dd2-95d5-06e37db8b6d5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2d05d411-7e31-4dd2-95d5-06e37db8b6d5
Content-Type: application/json

--- request body ---
{"handle":"qa-7c5a59b3ed3c","password":"****"}

--- response: 401 in 15 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2d05d411-7e31-4dd2-95d5-06e37db8b6d5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 386
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2d05d411-7e31-4dd2-95d5-06e37db8b6d5"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-eab25383-e1a3-4499-8fed-d18c24d780fb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-eab25383-e1a3-4499-8fed-d18c24d780fb
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: text/plain
X-Correlation-Id: qa-eab25383-e1a3-4499-8fed-d18c24d780fb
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
correlation: qa-9549c1c1-70f4-48f7-a0f0-0f49fd787801

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9549c1c1-70f4-48f7-a0f0-0f49fd787801
Content-Type: application/json

--- request body ---
{"handle":"qa-83513801efee","password":"****"}

--- response: 401 in 27 ms ---
Date: Mon, 07 Dec 2026 11:44:52 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9549c1c1-70f4-48f7-a0f0-0f49fd787801
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 381
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9549c1c1-70f4-48f7-a0f0-0f49fd787801"}
```
