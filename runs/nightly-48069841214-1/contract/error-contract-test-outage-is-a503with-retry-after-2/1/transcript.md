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
| 1 | `POST /v1/accounts` | 201 | 27 | `qa-15b5441a-67c4-43b0-9bde-492c891360a9` |
| 2 | `POST /v1/accounts` | 201 | 50 | `qa-f45accb3-8307-4142-9102-0735e86fb1d2` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-1772286f-5f50-438c-b3e4-4a3ab1b0708f` |
| 4 | `POST /v1/conversations` | 201 | 36 | `qa-db3b2344-d919-41b8-baaa-542ebcb3ddfb` |
| 5 | `GET /v1/accounts/me` | 503 | 17 | `qa-f62431d7-dfae-4464-bd0f-390886c9f03e` |
| 6 | `POST /v1/auth/token` | 200 | 49 | `qa-02934edc-1bda-4db2-b034-ac90648dbb76` |
| 7 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-a41477c4-b5c8-457d-b724-5a90a6a12893` |
| 8 | `POST /v1/auth/token` | 401 | 30 | `qa-5efa7d84-00ee-44d5-b2b3-30d28efdb7e1` |
| 9 | `DELETE /v1/accounts/me` | 204 | 36 | `qa-1a870398-0c98-41e4-8ef6-41336f061df0` |
| 10 | `POST /v1/auth/token` | 401 | 39 | `qa-b3d0ae41-84e3-44c8-bbbf-75c49031360c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-15b5441a-67c4-43b0-9bde-492c891360a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15b5441a-67c4-43b0-9bde-492c891360a9
Content-Type: application/json

--- request body ---
{"handle":"qa-33e4e0fc8fe0","displayName":"QA 33e4e0fc8fe0","password":"****","region":"eu"}

--- response: 201 in 27 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-15b5441a-67c4-43b0-9bde-492c891360a9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 569
RateLimit-Reset: 9
Location: /v1/accounts/qa-33e4e0fc8fe0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e0b4ceb3-5a80-41f0-b8b1-f5dbac7cb7f5","handle":"qa-33e4e0fc8fe0","displayName":"QA 33e4e0fc8fe0","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.716528443Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f45accb3-8307-4142-9102-0735e86fb1d2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f45accb3-8307-4142-9102-0735e86fb1d2
Content-Type: application/json

--- request body ---
{"handle":"qa-65b808d54435","displayName":"QA 65b808d54435","password":"****","region":"eu"}

--- response: 201 in 50 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-f45accb3-8307-4142-9102-0735e86fb1d2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 9
Location: /v1/accounts/qa-65b808d54435
X-Served-Region: eu
Content-Length: 181

{"id":"acc_2891ac36-3a20-4819-95e9-362a29e3a6f0","handle":"qa-65b808d54435","displayName":"QA 65b808d54435","region":"eu","role":"user","createdAt":"2026-12-08T13:25:17.762341768Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1772286f-5f50-438c-b3e4-4a3ab1b0708f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1772286f-5f50-438c-b3e4-4a3ab1b0708f
Content-Type: application/json

--- request body ---
{"handle":"qa-33e4e0fc8fe0","password":"****"}

--- response: 200 in 22 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-1772286f-5f50-438c-b3e4-4a3ab1b0708f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 552
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e0b4ceb3-5a80-41f0-b8b1-f5dbac7cb7f5"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-db3b2344-d919-41b8-baaa-542ebcb3ddfb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-db3b2344-d919-41b8-baaa-542ebcb3ddfb
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-65b808d54435","subject":"Error contract","message":"Hi"}

--- response: 201 in 36 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-db3b2344-d919-41b8-baaa-542ebcb3ddfb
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
Location: /v1/conversations/cnv_a2dd8870-90de-427d-b0b0-ae223d2f1f20
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_a2dd8870-90de-427d-b0b0-ae223d2f1f20","subject":"Error contract","status":"open","region":"eu","participants":["qa-33e4e0fc8fe0","qa-65b808d54435"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:17.891843576Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-f62431d7-dfae-4464-bd0f-390886c9f03e

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: f5a30092-c5ea-48da-ac7e-9c0e9ab39bb5
X-Correlation-Id: qa-f62431d7-dfae-4464-bd0f-390886c9f03e
Content-Type: application/json

--- response: 503 in 17 ms ---
Date: Tue, 08 Dec 2026 13:25:17 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f62431d7-dfae-4464-bd0f-390886c9f03e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-f62431d7-dfae-4464-bd0f-390886c9f03e"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-02934edc-1bda-4db2-b034-ac90648dbb76

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02934edc-1bda-4db2-b034-ac90648dbb76
Content-Type: application/json

--- request body ---
{"handle":"qa-65b808d54435","password":"****"}

--- response: 200 in 49 ms ---
Date: Tue, 08 Dec 2026 13:25:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-02934edc-1bda-4db2-b034-ac90648dbb76
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 517
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2891ac36-3a20-4819-95e9-362a29e3a6f0"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a41477c4-b5c8-457d-b724-5a90a6a12893

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a41477c4-b5c8-457d-b724-5a90a6a12893
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a41477c4-b5c8-457d-b724-5a90a6a12893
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
correlation: qa-5efa7d84-00ee-44d5-b2b3-30d28efdb7e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5efa7d84-00ee-44d5-b2b3-30d28efdb7e1
Content-Type: application/json

--- request body ---
{"handle":"qa-65b808d54435","password":"****"}

--- response: 401 in 30 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5efa7d84-00ee-44d5-b2b3-30d28efdb7e1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 501
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-5efa7d84-00ee-44d5-b2b3-30d28efdb7e1"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-1a870398-0c98-41e4-8ef6-41336f061df0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1a870398-0c98-41e4-8ef6-41336f061df0
Content-Type: application/json

--- response: 204 in 36 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-1a870398-0c98-41e4-8ef6-41336f061df0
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
correlation: qa-b3d0ae41-84e3-44c8-bbbf-75c49031360c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b3d0ae41-84e3-44c8-bbbf-75c49031360c
Content-Type: application/json

--- request body ---
{"handle":"qa-33e4e0fc8fe0","password":"****"}

--- response: 401 in 39 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b3d0ae41-84e3-44c8-bbbf-75c49031360c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 483
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-b3d0ae41-84e3-44c8-bbbf-75c49031360c"}
```
