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
| 1 | `POST /v1/accounts` | 201 | 46 | `qa-0d573ed9-fbcc-4344-96cf-987c084d4014` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-39ed28e9-6961-4c75-a9b8-465656e08e23` |
| 3 | `POST /v1/auth/token` | 200 | 21 | `qa-179b4051-099c-413a-baba-4b3ae53eac68` |
| 4 | `POST /v1/conversations` | 201 | 21 | `qa-aa705a8f-ffea-40ca-bfc1-d869b580cd62` |
| 5 | `GET /v1/credits/ledger` | 503 | 21 | `qa-8d8391af-d614-4235-94c5-fef68ea79c0a` |
| 6 | `POST /v1/auth/token` | 200 | 30 | `qa-4d753b37-be65-495c-a3dd-def54b6abe2d` |
| 7 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-78b20412-90de-41d2-b1f6-b7b9ca1bc8c0` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-3c0428af-6415-465c-a08d-aa634f08453e` |
| 9 | `DELETE /v1/accounts/me` | 204 | 29 | `qa-2bcb260d-5fb2-4b8f-903d-37b0385ddea2` |
| 10 | `POST /v1/auth/token` | 401 | 14 | `qa-7755fe7e-9c76-455e-9476-e49af9b35b3d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-0d573ed9-fbcc-4344-96cf-987c084d4014

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0d573ed9-fbcc-4344-96cf-987c084d4014
Content-Type: application/json

--- request body ---
{"handle":"qa-7f4085de0304","displayName":"QA 7f4085de0304","password":"****","region":"eu"}

--- response: 201 in 46 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-0d573ed9-fbcc-4344-96cf-987c084d4014
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 370
RateLimit-Reset: 7
Location: /v1/accounts/qa-7f4085de0304
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7c3780a0-1fb6-4fd8-b522-db843f8e76ec","handle":"qa-7f4085de0304","displayName":"QA 7f4085de0304","region":"eu","role":"user","createdAt":"2026-12-26T08:47:56.029833412Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-39ed28e9-6961-4c75-a9b8-465656e08e23

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-39ed28e9-6961-4c75-a9b8-465656e08e23
Content-Type: application/json

--- request body ---
{"handle":"qa-8e1292aaf694","displayName":"QA 8e1292aaf694","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-39ed28e9-6961-4c75-a9b8-465656e08e23
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 364
RateLimit-Reset: 7
Location: /v1/accounts/qa-8e1292aaf694
X-Served-Region: eu
Content-Length: 181

{"id":"acc_d810047d-755a-4ef0-bd11-bcfa6ea09cf2","handle":"qa-8e1292aaf694","displayName":"QA 8e1292aaf694","region":"eu","role":"user","createdAt":"2026-12-26T08:47:56.064878608Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-179b4051-099c-413a-baba-4b3ae53eac68

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-179b4051-099c-413a-baba-4b3ae53eac68
Content-Type: application/json

--- request body ---
{"handle":"qa-7f4085de0304","password":"****"}

--- response: 200 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-179b4051-099c-413a-baba-4b3ae53eac68
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 359
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7c3780a0-1fb6-4fd8-b522-db843f8e76ec"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-aa705a8f-ffea-40ca-bfc1-d869b580cd62

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-aa705a8f-ffea-40ca-bfc1-d869b580cd62
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-8e1292aaf694","subject":"Error contract","message":"Hi"}

--- response: 201 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-aa705a8f-ffea-40ca-bfc1-d869b580cd62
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
Location: /v1/conversations/cnv_ddff3985-3dc6-42e2-ac10-810778003e5e
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ddff3985-3dc6-42e2-ac10-810778003e5e","subject":"Error contract","status":"open","region":"eu","participants":["qa-7f4085de0304","qa-8e1292aaf694"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-26T08:47:56.153432385Z"}
```

## 5. GET /v1/credits/ledger

```text
#5 GET http://localhost:7070/v1/credits/ledger
correlation: qa-8d8391af-d614-4235-94c5-fef68ea79c0a

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: cef9eb32-0bdb-4e35-9048-9c490e4eefd9
X-Correlation-Id: qa-8d8391af-d614-4235-94c5-fef68ea79c0a
Content-Type: application/json

--- response: 503 in 21 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8d8391af-d614-4235-94c5-fef68ea79c0a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 262

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/credits/ledger","correlationId":"qa-8d8391af-d614-4235-94c5-fef68ea79c0a"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-4d753b37-be65-495c-a3dd-def54b6abe2d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d753b37-be65-495c-a3dd-def54b6abe2d
Content-Type: application/json

--- request body ---
{"handle":"qa-8e1292aaf694","password":"****"}

--- response: 200 in 30 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-4d753b37-be65-495c-a3dd-def54b6abe2d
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_d810047d-755a-4ef0-bd11-bcfa6ea09cf2"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-78b20412-90de-41d2-b1f6-b7b9ca1bc8c0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78b20412-90de-41d2-b1f6-b7b9ca1bc8c0
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-78b20412-90de-41d2-b1f6-b7b9ca1bc8c0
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
correlation: qa-3c0428af-6415-465c-a08d-aa634f08453e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c0428af-6415-465c-a08d-aa634f08453e
Content-Type: application/json

--- request body ---
{"handle":"qa-8e1292aaf694","password":"****"}

--- response: 401 in 11 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-3c0428af-6415-465c-a08d-aa634f08453e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 333
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-3c0428af-6415-465c-a08d-aa634f08453e"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-2bcb260d-5fb2-4b8f-903d-37b0385ddea2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2bcb260d-5fb2-4b8f-903d-37b0385ddea2
Content-Type: application/json

--- response: 204 in 29 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-2bcb260d-5fb2-4b8f-903d-37b0385ddea2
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
correlation: qa-7755fe7e-9c76-455e-9476-e49af9b35b3d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7755fe7e-9c76-455e-9476-e49af9b35b3d
Content-Type: application/json

--- request body ---
{"handle":"qa-7f4085de0304","password":"****"}

--- response: 401 in 14 ms ---
Date: Sat, 26 Dec 2026 08:47:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7755fe7e-9c76-455e-9476-e49af9b35b3d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 329
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7755fe7e-9c76-455e-9476-e49af9b35b3d"}
```
