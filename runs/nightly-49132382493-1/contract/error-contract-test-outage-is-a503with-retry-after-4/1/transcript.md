# Transcript: Every operation answers an outage with a 503 problem and Retry-After [DELETE /v1/accounts/me]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[4]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 65 | `qa-e60fc428-32bc-4bce-beec-00179c336f77` |
| 2 | `POST /v1/accounts` | 201 | 48 | `qa-762de15f-8a44-45ca-8b78-848e0e1805e0` |
| 3 | `POST /v1/auth/token` | 200 | 39 | `qa-a3a679f8-86eb-4c74-b9ca-73c2e353cfe1` |
| 4 | `POST /v1/conversations` | 201 | 45 | `qa-69edaf33-28b3-410b-b7e7-5537578803e0` |
| 5 | `DELETE /v1/accounts/me` | 503 | 28 | `qa-bedd4e1d-cb74-41c8-91bb-45eb25829b4a` |
| 6 | `POST /v1/auth/token` | 200 | 31 | `qa-4b9995aa-19f8-4106-97b4-72475950b64b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 42 | `qa-78669ad6-0a4f-4d01-8c21-911c4d4bc5a9` |
| 8 | `POST /v1/auth/token` | 401 | 29 | `qa-e1300d7a-13a9-44bb-8465-cfa673805649` |
| 9 | `DELETE /v1/accounts/me` | 204 | 48 | `qa-8bb8a103-4a15-4594-a53d-3cda3d97a135` |
| 10 | `POST /v1/auth/token` | 401 | 23 | `qa-7217aa31-39c2-4c96-b418-98fcf177be8b` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-e60fc428-32bc-4bce-beec-00179c336f77

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e60fc428-32bc-4bce-beec-00179c336f77
Content-Type: application/json

--- request body ---
{"handle":"qa-a1aebc9f8148","displayName":"QA a1aebc9f8148","password":"****","region":"eu"}

--- response: 201 in 65 ms ---
Date: Sun, 13 Dec 2026 16:11:39 GMT
Content-Type: application/json
X-Correlation-Id: qa-e60fc428-32bc-4bce-beec-00179c336f77
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 485
RateLimit-Reset: 8
Location: /v1/accounts/qa-a1aebc9f8148
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0f20da4f-57ff-41a6-a2ad-8f87499eb75d","handle":"qa-a1aebc9f8148","displayName":"QA a1aebc9f8148","region":"eu","role":"user","createdAt":"2026-12-13T16:11:39.992039415Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-762de15f-8a44-45ca-8b78-848e0e1805e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-762de15f-8a44-45ca-8b78-848e0e1805e0
Content-Type: application/json

--- request body ---
{"handle":"qa-e4cb516d9a3b","displayName":"QA e4cb516d9a3b","password":"****","region":"eu"}

--- response: 201 in 48 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-762de15f-8a44-45ca-8b78-848e0e1805e0
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 472
RateLimit-Reset: 7
Location: /v1/accounts/qa-e4cb516d9a3b
X-Served-Region: eu
Content-Length: 181

{"id":"acc_aa3b7886-c490-44c2-92b1-fcd072becce4","handle":"qa-e4cb516d9a3b","displayName":"QA e4cb516d9a3b","region":"eu","role":"user","createdAt":"2026-12-13T16:11:40.095959686Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-a3a679f8-86eb-4c74-b9ca-73c2e353cfe1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3a679f8-86eb-4c74-b9ca-73c2e353cfe1
Content-Type: application/json

--- request body ---
{"handle":"qa-a1aebc9f8148","password":"****"}

--- response: 200 in 39 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3a679f8-86eb-4c74-b9ca-73c2e353cfe1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 463
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0f20da4f-57ff-41a6-a2ad-8f87499eb75d"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-69edaf33-28b3-410b-b7e7-5537578803e0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-69edaf33-28b3-410b-b7e7-5537578803e0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-e4cb516d9a3b","subject":"Error contract","message":"Hi"}

--- response: 201 in 45 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-69edaf33-28b3-410b-b7e7-5537578803e0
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
Location: /v1/conversations/cnv_36944562-d3c8-4c2d-900d-1509df45ec8b
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_36944562-d3c8-4c2d-900d-1509df45ec8b","subject":"Error contract","status":"open","region":"eu","participants":["qa-a1aebc9f8148","qa-e4cb516d9a3b"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-13T16:11:40.245713414Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-bedd4e1d-cb74-41c8-91bb-45eb25829b4a

--- request headers ---
Accept: application/json
X-Fault-Key: b633f17a-5d92-4a79-80e1-6c19bddcbd34
X-Fault: unavailable-once
X-Correlation-Id: qa-bedd4e1d-cb74-41c8-91bb-45eb25829b4a
Content-Type: application/json

--- response: 503 in 28 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-bedd4e1d-cb74-41c8-91bb-45eb25829b4a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-bedd4e1d-cb74-41c8-91bb-45eb25829b4a"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4b9995aa-19f8-4106-97b4-72475950b64b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4b9995aa-19f8-4106-97b4-72475950b64b
Content-Type: application/json

--- request body ---
{"handle":"qa-e4cb516d9a3b","password":"****"}

--- response: 200 in 31 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/json
X-Correlation-Id: qa-4b9995aa-19f8-4106-97b4-72475950b64b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 440
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_aa3b7886-c490-44c2-92b1-fcd072becce4"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-78669ad6-0a4f-4d01-8c21-911c4d4bc5a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78669ad6-0a4f-4d01-8c21-911c4d4bc5a9
Content-Type: application/json

--- response: 204 in 42 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-78669ad6-0a4f-4d01-8c21-911c4d4bc5a9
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
correlation: qa-e1300d7a-13a9-44bb-8465-cfa673805649

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e1300d7a-13a9-44bb-8465-cfa673805649
Content-Type: application/json

--- request body ---
{"handle":"qa-e4cb516d9a3b","password":"****"}

--- response: 401 in 29 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-e1300d7a-13a9-44bb-8465-cfa673805649
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 432
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-e1300d7a-13a9-44bb-8465-cfa673805649"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8bb8a103-4a15-4594-a53d-3cda3d97a135

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8bb8a103-4a15-4594-a53d-3cda3d97a135
Content-Type: application/json

--- response: 204 in 48 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8bb8a103-4a15-4594-a53d-3cda3d97a135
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
correlation: qa-7217aa31-39c2-4c96-b418-98fcf177be8b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7217aa31-39c2-4c96-b418-98fcf177be8b
Content-Type: application/json

--- request body ---
{"handle":"qa-a1aebc9f8148","password":"****"}

--- response: 401 in 23 ms ---
Date: Sun, 13 Dec 2026 16:11:40 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7217aa31-39c2-4c96-b418-98fcf177be8b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 422
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7217aa31-39c2-4c96-b418-98fcf177be8b"}
```
