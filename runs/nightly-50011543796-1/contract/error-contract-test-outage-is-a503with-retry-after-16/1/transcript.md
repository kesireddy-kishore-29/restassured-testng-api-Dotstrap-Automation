# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/admin/stats]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[16]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 30 | `qa-2cf1b6fa-6f43-4b0f-87ad-57001da45a2f` |
| 2 | `POST /v1/accounts` | 201 | 33 | `qa-5bbc5a94-b368-4d09-b71c-d71244ebd197` |
| 3 | `POST /v1/auth/token` | 200 | 22 | `qa-f74ad821-2df6-429c-bcdb-ab7b8ad41c5c` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-cad7f1f8-7191-448d-9a7e-9dca1d825cd9` |
| 5 | `GET /v1/admin/stats` | 503 | 5 | `qa-6d885275-edd1-4878-b7e1-9268b07fe5bb` |
| 6 | `POST /v1/auth/token` | 200 | 12 | `qa-7601e409-2222-4ec0-914d-84ec44c79261` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-9fdeca2c-6d28-458d-8226-2f09675ac2bd` |
| 8 | `POST /v1/auth/token` | 401 | 7 | `qa-8c1978a8-3463-4e7c-a7b3-08f97ed1ce5a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 8 | `qa-15e0e292-c096-4010-a111-eb52846be743` |
| 10 | `POST /v1/auth/token` | 401 | 12 | `qa-ef8204bc-91e0-45c2-aa53-76a412b0be6c` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-2cf1b6fa-6f43-4b0f-87ad-57001da45a2f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2cf1b6fa-6f43-4b0f-87ad-57001da45a2f
Content-Type: application/json

--- request body ---
{"handle":"qa-57428c1d1d93","displayName":"QA 57428c1d1d93","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-2cf1b6fa-6f43-4b0f-87ad-57001da45a2f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 344
RateLimit-Reset: 6
Location: /v1/accounts/qa-57428c1d1d93
X-Served-Region: eu
Content-Length: 181

{"id":"acc_be030d43-a883-4b38-9abe-dc426ac38288","handle":"qa-57428c1d1d93","displayName":"QA 57428c1d1d93","region":"eu","role":"user","createdAt":"2026-12-17T08:36:00.425093718Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5bbc5a94-b368-4d09-b71c-d71244ebd197

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5bbc5a94-b368-4d09-b71c-d71244ebd197
Content-Type: application/json

--- request body ---
{"handle":"qa-da93d278d440","displayName":"QA da93d278d440","password":"****","region":"eu"}

--- response: 201 in 33 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-5bbc5a94-b368-4d09-b71c-d71244ebd197
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 338
RateLimit-Reset: 6
Location: /v1/accounts/qa-da93d278d440
X-Served-Region: eu
Content-Length: 181

{"id":"acc_6275c5c5-aa8b-4ce4-8c1c-d962937bfe4b","handle":"qa-da93d278d440","displayName":"QA da93d278d440","region":"eu","role":"user","createdAt":"2026-12-17T08:36:00.511202170Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f74ad821-2df6-429c-bcdb-ab7b8ad41c5c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f74ad821-2df6-429c-bcdb-ab7b8ad41c5c
Content-Type: application/json

--- request body ---
{"handle":"qa-57428c1d1d93","password":"****"}

--- response: 200 in 22 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-f74ad821-2df6-429c-bcdb-ab7b8ad41c5c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 333
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_be030d43-a883-4b38-9abe-dc426ac38288"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-cad7f1f8-7191-448d-9a7e-9dca1d825cd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cad7f1f8-7191-448d-9a7e-9dca1d825cd9
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-da93d278d440","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-cad7f1f8-7191-448d-9a7e-9dca1d825cd9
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
Location: /v1/conversations/cnv_f02a6bf5-6883-49eb-8cae-d5bdc18c71d3
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_f02a6bf5-6883-49eb-8cae-d5bdc18c71d3","subject":"Error contract","status":"open","region":"eu","participants":["qa-57428c1d1d93","qa-da93d278d440"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-17T08:36:00.577490969Z"}
```

## 5. GET /v1/admin/stats

```text
#5 GET http://localhost:7070/v1/admin/stats
correlation: qa-6d885275-edd1-4878-b7e1-9268b07fe5bb

--- request headers ---
Accept: application/json
X-Fault-Key: b035c3c5-1f10-4720-b5a9-ee0ae12832e8
X-Fault: unavailable-once
X-Correlation-Id: qa-6d885275-edd1-4878-b7e1-9268b07fe5bb
Content-Type: application/json

--- response: 503 in 5 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-6d885275-edd1-4878-b7e1-9268b07fe5bb
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/admin/stats","correlationId":"qa-6d885275-edd1-4878-b7e1-9268b07fe5bb"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7601e409-2222-4ec0-914d-84ec44c79261

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7601e409-2222-4ec0-914d-84ec44c79261
Content-Type: application/json

--- request body ---
{"handle":"qa-da93d278d440","password":"****"}

--- response: 200 in 12 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/json
X-Correlation-Id: qa-7601e409-2222-4ec0-914d-84ec44c79261
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 323
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_6275c5c5-aa8b-4ce4-8c1c-d962937bfe4b"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9fdeca2c-6d28-458d-8226-2f09675ac2bd

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9fdeca2c-6d28-458d-8226-2f09675ac2bd
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9fdeca2c-6d28-458d-8226-2f09675ac2bd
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
correlation: qa-8c1978a8-3463-4e7c-a7b3-08f97ed1ce5a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8c1978a8-3463-4e7c-a7b3-08f97ed1ce5a
Content-Type: application/json

--- request body ---
{"handle":"qa-da93d278d440","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8c1978a8-3463-4e7c-a7b3-08f97ed1ce5a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 321
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8c1978a8-3463-4e7c-a7b3-08f97ed1ce5a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-15e0e292-c096-4010-a111-eb52846be743

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-15e0e292-c096-4010-a111-eb52846be743
Content-Type: application/json

--- response: 204 in 8 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: text/plain
X-Correlation-Id: qa-15e0e292-c096-4010-a111-eb52846be743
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
correlation: qa-ef8204bc-91e0-45c2-aa53-76a412b0be6c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef8204bc-91e0-45c2-aa53-76a412b0be6c
Content-Type: application/json

--- request body ---
{"handle":"qa-57428c1d1d93","password":"****"}

--- response: 401 in 12 ms ---
Date: Thu, 17 Dec 2026 08:36:00 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ef8204bc-91e0-45c2-aa53-76a412b0be6c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 319
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ef8204bc-91e0-45c2-aa53-76a412b0be6c"}
```
