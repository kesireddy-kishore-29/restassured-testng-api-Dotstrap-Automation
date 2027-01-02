# Transcript: The administrator gets the service statistics

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#theAdministratorGetsTheStatistics` |
| Features | FEAT-AUTHZ-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 11 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 47 | `qa-095677f2-2c3c-49d3-8e38-9516ab1be06a` |
| 2 | `POST /v1/accounts` | 201 | 13 | `qa-4036d055-da21-4708-8a05-3c668c9cbb48` |
| 3 | `POST /v1/auth/token` | 200 | 14 | `qa-6410fef2-5b04-4c18-acb5-0d2de742756d` |
| 4 | `POST /v1/conversations` | 201 | 6 | `qa-3219f4af-2891-4982-9bed-051f61b01c60` |
| 5 | `POST /v1/auth/token` | 200 | 23 | `qa-a9a7e569-a0ab-4af8-9550-c498da04ec73` |
| 6 | `GET /v1/admin/stats` | 200 | 23 | `qa-cd7e774c-854a-4556-9baf-ed8216675dba` |
| 7 | `POST /v1/auth/token` | 200 | 24 | `qa-cdbc4513-c09b-4a8a-8fc3-e4c1eb747c93` |
| 8 | `DELETE /v1/accounts/me` | 204 | 7 | `qa-a9f1a28d-f5e6-4114-92b1-02624ba3404e` |
| 9 | `POST /v1/auth/token` | 401 | 10 | `qa-cfc9d69a-ce5f-4ddc-96d5-a6c839f58a7b` |
| 10 | `DELETE /v1/accounts/me` | 204 | 5 | `qa-20efb3a2-ede8-4a7e-a18e-bacff0e8aa83` |
| 11 | `POST /v1/auth/token` | 401 | 8 | `qa-3150e3cd-ee91-4190-baa1-a80d8b6192e5` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-095677f2-2c3c-49d3-8e38-9516ab1be06a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-095677f2-2c3c-49d3-8e38-9516ab1be06a
Content-Type: application/json

--- request body ---
{"handle":"qa-456591d5e638","displayName":"QA 456591d5e638","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-095677f2-2c3c-49d3-8e38-9516ab1be06a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 318
RateLimit-Reset: 7
Location: /v1/accounts/qa-456591d5e638
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0f8e0806-dc02-4ab9-92ef-f8f446aea3fd","handle":"qa-456591d5e638","displayName":"QA 456591d5e638","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.019599636Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-4036d055-da21-4708-8a05-3c668c9cbb48

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4036d055-da21-4708-8a05-3c668c9cbb48
Content-Type: application/json

--- request body ---
{"handle":"qa-a10ed580f9de","displayName":"QA a10ed580f9de","password":"****","region":"eu"}

--- response: 201 in 13 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-4036d055-da21-4708-8a05-3c668c9cbb48
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 316
RateLimit-Reset: 7
Location: /v1/accounts/qa-a10ed580f9de
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c6e70600-1f68-455e-a12c-d46bd43c0dfc","handle":"qa-a10ed580f9de","displayName":"QA a10ed580f9de","region":"eu","role":"user","createdAt":"2026-12-29T09:44:24.039479249Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-6410fef2-5b04-4c18-acb5-0d2de742756d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6410fef2-5b04-4c18-acb5-0d2de742756d
Content-Type: application/json

--- request body ---
{"handle":"qa-456591d5e638","password":"****"}

--- response: 200 in 14 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-6410fef2-5b04-4c18-acb5-0d2de742756d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 314
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0f8e0806-dc02-4ab9-92ef-f8f446aea3fd"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-3219f4af-2891-4982-9bed-051f61b01c60

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3219f4af-2891-4982-9bed-051f61b01c60
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-a10ed580f9de","subject":"Error contract","message":"Hi"}

--- response: 201 in 6 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-3219f4af-2891-4982-9bed-051f61b01c60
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
Location: /v1/conversations/cnv_d6ac8787-2a45-4a42-881a-49b2db18c044
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_d6ac8787-2a45-4a42-881a-49b2db18c044","subject":"Error contract","status":"open","region":"eu","participants":["qa-456591d5e638","qa-a10ed580f9de"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-29T09:44:24.076515828Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-a9a7e569-a0ab-4af8-9550-c498da04ec73

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9a7e569-a0ab-4af8-9550-c498da04ec73
Content-Type: application/json

--- request body ---
{"handle":"admin","password":"****"}

--- response: 200 in 23 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-a9a7e569-a0ab-4af8-9550-c498da04ec73
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 312
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_2d2fcef8-2cce-4c1d-830c-407fe6765bbc"}
```

## 6. GET /v1/admin/stats

```text
#6 GET http://localhost:7070/v1/admin/stats
correlation: qa-cd7e774c-854a-4556-9baf-ed8216675dba

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cd7e774c-854a-4556-9baf-ed8216675dba
Content-Type: application/json

--- response: 200 in 23 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-cd7e774c-854a-4556-9baf-ed8216675dba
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
Content-Length: 46

{"accounts":5,"conversations":2,"purchases":0}
```

## 7. POST /v1/auth/token

```text
#7 POST http://localhost:7070/v1/auth/token
correlation: qa-cdbc4513-c09b-4a8a-8fc3-e4c1eb747c93

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cdbc4513-c09b-4a8a-8fc3-e4c1eb747c93
Content-Type: application/json

--- request body ---
{"handle":"qa-a10ed580f9de","password":"****"}

--- response: 200 in 24 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-cdbc4513-c09b-4a8a-8fc3-e4c1eb747c93
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 300
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c6e70600-1f68-455e-a12c-d46bd43c0dfc"}
```

## 8. DELETE /v1/accounts/me

```text
#8 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-a9f1a28d-f5e6-4114-92b1-02624ba3404e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a9f1a28d-f5e6-4114-92b1-02624ba3404e
Content-Type: application/json

--- response: 204 in 7 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-a9f1a28d-f5e6-4114-92b1-02624ba3404e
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

## 9. POST /v1/auth/token

```text
#9 POST http://localhost:7070/v1/auth/token
correlation: qa-cfc9d69a-ce5f-4ddc-96d5-a6c839f58a7b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cfc9d69a-ce5f-4ddc-96d5-a6c839f58a7b
Content-Type: application/json

--- request body ---
{"handle":"qa-a10ed580f9de","password":"****"}

--- response: 401 in 10 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cfc9d69a-ce5f-4ddc-96d5-a6c839f58a7b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 293
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cfc9d69a-ce5f-4ddc-96d5-a6c839f58a7b"}
```

## 10. DELETE /v1/accounts/me

```text
#10 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-20efb3a2-ede8-4a7e-a18e-bacff0e8aa83

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20efb3a2-ede8-4a7e-a18e-bacff0e8aa83
Content-Type: application/json

--- response: 204 in 5 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: text/plain
X-Correlation-Id: qa-20efb3a2-ede8-4a7e-a18e-bacff0e8aa83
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

## 11. POST /v1/auth/token

```text
#11 POST http://localhost:7070/v1/auth/token
correlation: qa-3150e3cd-ee91-4190-baa1-a80d8b6192e5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3150e3cd-ee91-4190-baa1-a80d8b6192e5
Content-Type: application/json

--- request body ---
{"handle":"qa-456591d5e638","password":"****"}

--- response: 401 in 8 ms ---
Date: Tue, 29 Dec 2026 09:44:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3150e3cd-ee91-4190-baa1-a80d8b6192e5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 290
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3150e3cd-ee91-4190-baa1-a80d8b6192e5"}
```
