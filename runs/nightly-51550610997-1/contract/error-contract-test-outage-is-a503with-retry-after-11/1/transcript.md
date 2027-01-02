# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/read]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[11]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 37 | `qa-57e2c890-370e-4466-8c87-b06e51c42d04` |
| 2 | `POST /v1/accounts` | 201 | 28 | `qa-13e5c636-1bf8-48f1-aa02-9aca469ca48b` |
| 3 | `POST /v1/auth/token` | 200 | 27 | `qa-1c7b1e14-7694-470e-9c6d-fa84a221d5ed` |
| 4 | `POST /v1/conversations` | 201 | 22 | `qa-266bbb28-e2ec-4da2-8f9c-092b7b5ab59c` |
| 5 | `POST /v1/conversations/{id}/read` | 503 | 32 | `qa-31b1a99e-4f89-49f6-9856-77c3a5149f42` |
| 6 | `POST /v1/auth/token` | 200 | 43 | `qa-dfdf8e09-d9bc-4188-bb33-a91cb2aa3038` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-e3265922-99b1-4901-84b2-e6c637d01fdf` |
| 8 | `POST /v1/auth/token` | 401 | 11 | `qa-34a379bf-fa39-4f9f-8858-f5a241e73445` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-e19545e9-57f1-4ba1-b370-9d2dc53fbc01` |
| 10 | `POST /v1/auth/token` | 401 | 7 | `qa-791f1f16-f9e1-4710-a16d-cf7e2c7d56ea` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-57e2c890-370e-4466-8c87-b06e51c42d04

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-57e2c890-370e-4466-8c87-b06e51c42d04
Content-Type: application/json

--- request body ---
{"handle":"qa-189f2c18f351","displayName":"QA 189f2c18f351","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-57e2c890-370e-4466-8c87-b06e51c42d04
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 433
RateLimit-Reset: 8
Location: /v1/accounts/qa-189f2c18f351
X-Served-Region: eu
Content-Length: 181

{"id":"acc_7d55b9b9-2904-431b-9f08-1dd57753fab8","handle":"qa-189f2c18f351","displayName":"QA 189f2c18f351","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.211224025Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-13e5c636-1bf8-48f1-aa02-9aca469ca48b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-13e5c636-1bf8-48f1-aa02-9aca469ca48b
Content-Type: application/json

--- request body ---
{"handle":"qa-add0dd5a1bff","displayName":"QA add0dd5a1bff","password":"****","region":"eu"}

--- response: 201 in 28 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-13e5c636-1bf8-48f1-aa02-9aca469ca48b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 421
RateLimit-Reset: 8
Location: /v1/accounts/qa-add0dd5a1bff
X-Served-Region: eu
Content-Length: 181

{"id":"acc_258b0af0-bd77-48e5-96eb-5e4cf8ef7f18","handle":"qa-add0dd5a1bff","displayName":"QA add0dd5a1bff","region":"eu","role":"user","createdAt":"2026-12-24T08:59:20.279710417Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1c7b1e14-7694-470e-9c6d-fa84a221d5ed

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1c7b1e14-7694-470e-9c6d-fa84a221d5ed
Content-Type: application/json

--- request body ---
{"handle":"qa-189f2c18f351","password":"****"}

--- response: 200 in 27 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-1c7b1e14-7694-470e-9c6d-fa84a221d5ed
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 416
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_7d55b9b9-2904-431b-9f08-1dd57753fab8"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-266bbb28-e2ec-4da2-8f9c-092b7b5ab59c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-266bbb28-e2ec-4da2-8f9c-092b7b5ab59c
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-add0dd5a1bff","subject":"Error contract","message":"Hi"}

--- response: 201 in 22 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-266bbb28-e2ec-4da2-8f9c-092b7b5ab59c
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
Location: /v1/conversations/cnv_241e1afa-fa2c-4a4d-9024-f51d54835ed5
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_241e1afa-fa2c-4a4d-9024-f51d54835ed5","subject":"Error contract","status":"open","region":"eu","participants":["qa-189f2c18f351","qa-add0dd5a1bff"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:20.371912926Z"}
```

## 5. POST /v1/conversations/{id}/read

```text
#5 POST http://localhost:7070/v1/conversations/cnv_241e1afa-fa2c-4a4d-9024-f51d54835ed5/read
correlation: qa-31b1a99e-4f89-49f6-9856-77c3a5149f42

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: fd0426ef-aa49-4bb9-ac56-fc2588464273
X-Correlation-Id: qa-31b1a99e-4f89-49f6-9856-77c3a5149f42
Content-Type: application/json

--- response: 503 in 32 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-31b1a99e-4f89-49f6-9856-77c3a5149f42
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 307

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_241e1afa-fa2c-4a4d-9024-f51d54835ed5/read","correlationId":"qa-31b1a99e-4f89-49f6-9856-77c3a5149f42"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-dfdf8e09-d9bc-4188-bb33-a91cb2aa3038

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dfdf8e09-d9bc-4188-bb33-a91cb2aa3038
Content-Type: application/json

--- request body ---
{"handle":"qa-add0dd5a1bff","password":"****"}

--- response: 200 in 43 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-dfdf8e09-d9bc-4188-bb33-a91cb2aa3038
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 401
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_258b0af0-bd77-48e5-96eb-5e4cf8ef7f18"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e3265922-99b1-4901-84b2-e6c637d01fdf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e3265922-99b1-4901-84b2-e6c637d01fdf
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e3265922-99b1-4901-84b2-e6c637d01fdf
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
correlation: qa-34a379bf-fa39-4f9f-8858-f5a241e73445

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-34a379bf-fa39-4f9f-8858-f5a241e73445
Content-Type: application/json

--- request body ---
{"handle":"qa-add0dd5a1bff","password":"****"}

--- response: 401 in 11 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-34a379bf-fa39-4f9f-8858-f5a241e73445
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-34a379bf-fa39-4f9f-8858-f5a241e73445"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-e19545e9-57f1-4ba1-b370-9d2dc53fbc01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-e19545e9-57f1-4ba1-b370-9d2dc53fbc01
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-e19545e9-57f1-4ba1-b370-9d2dc53fbc01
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
correlation: qa-791f1f16-f9e1-4710-a16d-cf7e2c7d56ea

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-791f1f16-f9e1-4710-a16d-cf7e2c7d56ea
Content-Type: application/json

--- request body ---
{"handle":"qa-189f2c18f351","password":"****"}

--- response: 401 in 7 ms ---
Date: Thu, 24 Dec 2026 08:59:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-791f1f16-f9e1-4710-a16d-cf7e2c7d56ea
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 388
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-791f1f16-f9e1-4710-a16d-cf7e2c7d56ea"}
```
