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
| 1 | `POST /v1/accounts` | 201 | 38 | `qa-7279646e-44b0-489a-b33c-c9380ddd64c6` |
| 2 | `POST /v1/accounts` | 201 | 57 | `qa-dbf14b84-9d0e-49d8-8d52-4050dd843587` |
| 3 | `POST /v1/auth/token` | 200 | 65 | `qa-8abbb214-1f26-409f-81b3-1cdc3d9e675b` |
| 4 | `POST /v1/conversations` | 201 | 19 | `qa-fe5a6a35-499d-420f-a478-72424789d6ac` |
| 5 | `DELETE /v1/accounts/me` | 503 | 29 | `qa-4350d26d-ba11-46e2-ab68-f08277355010` |
| 6 | `POST /v1/auth/token` | 200 | 75 | `qa-2bccfbe3-c479-4f03-8af2-9d6f86efa312` |
| 7 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-46792a58-418b-42a1-8138-047b1dabf56e` |
| 8 | `POST /v1/auth/token` | 401 | 25 | `qa-30134c33-c9a4-49b1-a068-11fc3e9c8b89` |
| 9 | `DELETE /v1/accounts/me` | 204 | 33 | `qa-97c5f527-0c67-4aa2-a1b9-068f9563fcd0` |
| 10 | `POST /v1/auth/token` | 401 | 24 | `qa-fc30b59e-4e5d-4fcd-9f26-ff4a8356c8d7` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-7279646e-44b0-489a-b33c-c9380ddd64c6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7279646e-44b0-489a-b33c-c9380ddd64c6
Content-Type: application/json

--- request body ---
{"handle":"qa-4271751d8ab8","displayName":"QA 4271751d8ab8","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-7279646e-44b0-489a-b33c-c9380ddd64c6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 506
RateLimit-Reset: 8
Location: /v1/accounts/qa-4271751d8ab8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_df98b49f-bca4-4953-8d6a-9164579f463f","handle":"qa-4271751d8ab8","displayName":"QA 4271751d8ab8","region":"eu","role":"user","createdAt":"2026-12-31T09:35:25.789197689Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-dbf14b84-9d0e-49d8-8d52-4050dd843587

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-dbf14b84-9d0e-49d8-8d52-4050dd843587
Content-Type: application/json

--- request body ---
{"handle":"qa-d6e4451b98d8","displayName":"QA d6e4451b98d8","password":"****","region":"eu"}

--- response: 201 in 57 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-dbf14b84-9d0e-49d8-8d52-4050dd843587
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 491
RateLimit-Reset: 8
Location: /v1/accounts/qa-d6e4451b98d8
X-Served-Region: eu
Content-Length: 181

{"id":"acc_8891b632-7837-4d44-bc6e-3ac8c82e51e5","handle":"qa-d6e4451b98d8","displayName":"QA d6e4451b98d8","region":"eu","role":"user","createdAt":"2026-12-31T09:35:25.845551005Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-8abbb214-1f26-409f-81b3-1cdc3d9e675b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8abbb214-1f26-409f-81b3-1cdc3d9e675b
Content-Type: application/json

--- request body ---
{"handle":"qa-4271751d8ab8","password":"****"}

--- response: 200 in 65 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-8abbb214-1f26-409f-81b3-1cdc3d9e675b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 481
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_df98b49f-bca4-4953-8d6a-9164579f463f"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-fe5a6a35-499d-420f-a478-72424789d6ac

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe5a6a35-499d-420f-a478-72424789d6ac
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-d6e4451b98d8","subject":"Error contract","message":"Hi"}

--- response: 201 in 19 ms ---
Date: Thu, 31 Dec 2026 09:35:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe5a6a35-499d-420f-a478-72424789d6ac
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
Location: /v1/conversations/cnv_1f06ffba-20ca-411a-a352-ba1632483aec
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_1f06ffba-20ca-411a-a352-ba1632483aec","subject":"Error contract","status":"open","region":"eu","participants":["qa-4271751d8ab8","qa-d6e4451b98d8"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-31T09:35:25.990181102Z"}
```

## 5. DELETE /v1/accounts/me

```text
#5 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4350d26d-ba11-46e2-ab68-f08277355010

--- request headers ---
Accept: application/json
X-Fault-Key: ebc72984-b77e-478e-b5f6-8b0623f10d36
X-Fault: unavailable-once
X-Correlation-Id: qa-4350d26d-ba11-46e2-ab68-f08277355010
Content-Type: application/json

--- response: 503 in 29 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4350d26d-ba11-46e2-ab68-f08277355010
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-4350d26d-ba11-46e2-ab68-f08277355010"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-2bccfbe3-c479-4f03-8af2-9d6f86efa312

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2bccfbe3-c479-4f03-8af2-9d6f86efa312
Content-Type: application/json

--- request body ---
{"handle":"qa-d6e4451b98d8","password":"****"}

--- response: 200 in 75 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/json
X-Correlation-Id: qa-2bccfbe3-c479-4f03-8af2-9d6f86efa312
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 460
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_8891b632-7837-4d44-bc6e-3ac8c82e51e5"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-46792a58-418b-42a1-8138-047b1dabf56e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-46792a58-418b-42a1-8138-047b1dabf56e
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-46792a58-418b-42a1-8138-047b1dabf56e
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
correlation: qa-30134c33-c9a4-49b1-a068-11fc3e9c8b89

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-30134c33-c9a4-49b1-a068-11fc3e9c8b89
Content-Type: application/json

--- request body ---
{"handle":"qa-d6e4451b98d8","password":"****"}

--- response: 401 in 25 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-30134c33-c9a4-49b1-a068-11fc3e9c8b89
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 447
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-30134c33-c9a4-49b1-a068-11fc3e9c8b89"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-97c5f527-0c67-4aa2-a1b9-068f9563fcd0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-97c5f527-0c67-4aa2-a1b9-068f9563fcd0
Content-Type: application/json

--- response: 204 in 33 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: text/plain
X-Correlation-Id: qa-97c5f527-0c67-4aa2-a1b9-068f9563fcd0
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
correlation: qa-fc30b59e-4e5d-4fcd-9f26-ff4a8356c8d7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fc30b59e-4e5d-4fcd-9f26-ff4a8356c8d7
Content-Type: application/json

--- request body ---
{"handle":"qa-4271751d8ab8","password":"****"}

--- response: 401 in 24 ms ---
Date: Thu, 31 Dec 2026 09:35:26 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-fc30b59e-4e5d-4fcd-9f26-ff4a8356c8d7
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 436
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-fc30b59e-4e5d-4fcd-9f26-ff4a8356c8d7"}
```
