# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[2]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 74 | `qa-721fc965-14c8-46c0-b685-b65099832e07` |
| 2 | `POST /v1/accounts` | 201 | 51 | `qa-8bf6debf-366f-4060-9c6c-5aab6b1f6661` |
| 3 | `POST /v1/auth/token` | 200 | 37 | `qa-cbcf9e74-7a2f-4bdb-954f-72beb601b15b` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-e43f93d0-1f8d-4fa5-8606-4b60e6163ea7` |
| 5 | `GET /v1/accounts/me` | 503 | 11 | `qa-dbfbfbf2-4942-473d-9242-c0a6acd06557` |
| 6 | `POST /v1/auth/token` | 200 | 45 | `qa-25bd0fe0-50bf-494c-96d6-3ea195584783` |
| 7 | `DELETE /v1/accounts/me` | 204 | 20 | `qa-a5d6a3fe-bd59-4431-aa14-3d4c350f1256` |
| 8 | `POST /v1/auth/token` | 401 | 33 | `qa-e1dfa48a-ad1e-4bdb-9041-9f2318dfd8de` |
| 9 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-8a9fbcd2-6c6b-4c05-a217-fab276772314` |
| 10 | `POST /v1/auth/token` | 401 | 71 | `qa-752847c3-288f-4a4b-bb36-3e2881508b18` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-721fc965-14c8-46c0-b685-b65099832e07

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-721fc965-14c8-46c0-b685-b65099832e07
Content-Type: application/json

--- request body ---
{"handle":"qa-07ec1edbbe08","displayName":"QA 07ec1edbbe08","password":"****","region":"eu"}

--- response: 201 in 74 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-721fc965-14c8-46c0-b685-b65099832e07
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 566
RateLimit-Reset: 9
Location: /v1/accounts/qa-07ec1edbbe08
X-Served-Region: eu
Content-Length: 181

{"id":"acc_30ea9a0b-01b0-43a6-ad63-f0dbe13fadbf","handle":"qa-07ec1edbbe08","displayName":"QA 07ec1edbbe08","region":"eu","role":"user","createdAt":"2026-12-04T03:19:52.910886479Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8bf6debf-366f-4060-9c6c-5aab6b1f6661

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bf6debf-366f-4060-9c6c-5aab6b1f6661
Content-Type: application/json

--- request body ---
{"handle":"qa-058fb283285d","displayName":"QA 058fb283285d","password":"****","region":"eu"}

--- response: 201 in 51 ms ---
Date: Fri, 04 Dec 2026 03:19:52 GMT
Content-Type: application/json
X-Correlation-Id: qa-8bf6debf-366f-4060-9c6c-5aab6b1f6661
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 554
RateLimit-Reset: 9
Location: /v1/accounts/qa-058fb283285d
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e7fa7f33-d4a2-41c7-877e-9fb158824e23","handle":"qa-058fb283285d","displayName":"QA 058fb283285d","region":"eu","role":"user","createdAt":"2026-12-04T03:19:52.990859615Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-cbcf9e74-7a2f-4bdb-954f-72beb601b15b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cbcf9e74-7a2f-4bdb-954f-72beb601b15b
Content-Type: application/json

--- request body ---
{"handle":"qa-07ec1edbbe08","password":"****"}

--- response: 200 in 37 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-cbcf9e74-7a2f-4bdb-954f-72beb601b15b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 546
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_30ea9a0b-01b0-43a6-ad63-f0dbe13fadbf"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-e43f93d0-1f8d-4fa5-8606-4b60e6163ea7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e43f93d0-1f8d-4fa5-8606-4b60e6163ea7
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-058fb283285d","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/json
X-Correlation-Id: qa-e43f93d0-1f8d-4fa5-8606-4b60e6163ea7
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
Location: /v1/conversations/cnv_3415f9a6-2bec-4868-bbbe-8f8b909bde8e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_3415f9a6-2bec-4868-bbbe-8f8b909bde8e","subject":"Error contract","status":"open","region":"eu","participants":["qa-07ec1edbbe08","qa-058fb283285d"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:53.123914910Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-dbfbfbf2-4942-473d-9242-c0a6acd06557

--- request headers ---
Accept: application/json
X-Fault-Key: 53371549-969b-463a-b4f9-93c4601b02db
X-Fault: unavailable-once
X-Correlation-Id: qa-dbfbfbf2-4942-473d-9242-c0a6acd06557
Content-Type: application/json

--- response: 503 in 11 ms ---
Date: Fri, 04 Dec 2026 03:19:53 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-dbfbfbf2-4942-473d-9242-c0a6acd06557
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-dbfbfbf2-4942-473d-9242-c0a6acd06557"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-25bd0fe0-50bf-494c-96d6-3ea195584783

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-25bd0fe0-50bf-494c-96d6-3ea195584783
Content-Type: application/json

--- request body ---
{"handle":"qa-058fb283285d","password":"****"}

--- response: 200 in 45 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/json
X-Correlation-Id: qa-25bd0fe0-50bf-494c-96d6-3ea195584783
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 524
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e7fa7f33-d4a2-41c7-877e-9fb158824e23"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a5d6a3fe-bd59-4431-aa14-3d4c350f1256

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a5d6a3fe-bd59-4431-aa14-3d4c350f1256
Content-Type: application/json

--- response: 204 in 20 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a5d6a3fe-bd59-4431-aa14-3d4c350f1256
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
correlation: qa-e1dfa48a-ad1e-4bdb-9041-9f2318dfd8de

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1dfa48a-ad1e-4bdb-9041-9f2318dfd8de
Content-Type: application/json

--- request body ---
{"handle":"qa-058fb283285d","password":"****"}

--- response: 401 in 33 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e1dfa48a-ad1e-4bdb-9041-9f2318dfd8de
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 509
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e1dfa48a-ad1e-4bdb-9041-9f2318dfd8de"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8a9fbcd2-6c6b-4c05-a217-fab276772314

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8a9fbcd2-6c6b-4c05-a217-fab276772314
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8a9fbcd2-6c6b-4c05-a217-fab276772314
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
correlation: qa-752847c3-288f-4a4b-bb36-3e2881508b18

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-752847c3-288f-4a4b-bb36-3e2881508b18
Content-Type: application/json

--- request body ---
{"handle":"qa-07ec1edbbe08","password":"****"}

--- response: 401 in 71 ms ---
Date: Fri, 04 Dec 2026 03:19:54 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-752847c3-288f-4a4b-bb36-3e2881508b18
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 489
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-752847c3-288f-4a4b-bb36-3e2881508b18"}
```
