# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/accounts/{handle}]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[5]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 43 | `qa-ceecad9f-72f1-46ea-bcef-e72783f838e8` |
| 2 | `POST /v1/accounts` | 201 | 39 | `qa-3c406d93-1696-4d4f-b2fa-e5929e992790` |
| 3 | `POST /v1/auth/token` | 200 | 35 | `qa-c2d3c5d9-b6fb-4c00-a590-640306671095` |
| 4 | `POST /v1/conversations` | 201 | 11 | `qa-4fa448c3-8751-4a4d-bedb-510f18ae84ff` |
| 5 | `GET /v1/accounts/{handle}` | 503 | 33 | `qa-a562c870-b075-4c2e-817c-f9bf8087e193` |
| 6 | `POST /v1/auth/token` | 200 | 23 | `qa-520c35e4-08a3-47a8-8c28-5d350f16fa75` |
| 7 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-c4bba88c-76de-422b-973f-0f9c50497241` |
| 8 | `POST /v1/auth/token` | 401 | 14 | `qa-728d0660-3c9c-4452-974c-996133ca861a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-79c34b2a-7257-461f-93cc-08744392aba5` |
| 10 | `POST /v1/auth/token` | 401 | 18 | `qa-d879a7d7-57a7-45e3-b469-c07dee49c5cf` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ceecad9f-72f1-46ea-bcef-e72783f838e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ceecad9f-72f1-46ea-bcef-e72783f838e8
Content-Type: application/json

--- request body ---
{"handle":"qa-636e4c67a5ee","displayName":"QA 636e4c67a5ee","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-ceecad9f-72f1-46ea-bcef-e72783f838e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 504
RateLimit-Reset: 9
Location: /v1/accounts/qa-636e4c67a5ee
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e9607e41-1af6-4f9f-8fdb-8a3ea423d5d3","handle":"qa-636e4c67a5ee","displayName":"QA 636e4c67a5ee","region":"eu","role":"user","createdAt":"2026-12-28T09:57:24.718742496Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-3c406d93-1696-4d4f-b2fa-e5929e992790

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c406d93-1696-4d4f-b2fa-e5929e992790
Content-Type: application/json

--- request body ---
{"handle":"qa-39298d19b0b4","displayName":"QA 39298d19b0b4","password":"****","region":"eu"}

--- response: 201 in 39 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-3c406d93-1696-4d4f-b2fa-e5929e992790
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 493
RateLimit-Reset: 9
Location: /v1/accounts/qa-39298d19b0b4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e764a918-ec08-4a67-8676-590a9f482457","handle":"qa-39298d19b0b4","displayName":"QA 39298d19b0b4","region":"eu","role":"user","createdAt":"2026-12-28T09:57:24.769905320Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-c2d3c5d9-b6fb-4c00-a590-640306671095

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c2d3c5d9-b6fb-4c00-a590-640306671095
Content-Type: application/json

--- request body ---
{"handle":"qa-636e4c67a5ee","password":"****"}

--- response: 200 in 35 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-c2d3c5d9-b6fb-4c00-a590-640306671095
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 484
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e9607e41-1af6-4f9f-8fdb-8a3ea423d5d3"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4fa448c3-8751-4a4d-bedb-510f18ae84ff

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4fa448c3-8751-4a4d-bedb-510f18ae84ff
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-39298d19b0b4","subject":"Error contract","message":"Hi"}

--- response: 201 in 11 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/json
X-Correlation-Id: qa-4fa448c3-8751-4a4d-bedb-510f18ae84ff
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
Location: /v1/conversations/cnv_ed42fe4e-64d9-4f15-b37f-cb7a01e1f4b9
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ed42fe4e-64d9-4f15-b37f-cb7a01e1f4b9","subject":"Error contract","status":"open","region":"eu","participants":["qa-636e4c67a5ee","qa-39298d19b0b4"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-28T09:57:24.860920523Z"}
```

## 5. GET /v1/accounts/{handle}

```text
#5 GET http://localhost:7070/v1/accounts/qa-636e4c67a5ee
correlation: qa-a562c870-b075-4c2e-817c-f9bf8087e193

--- request headers ---
Accept: application/json
X-Fault-Key: 80c7d693-e61c-41de-9e20-2153967a5cc0
X-Fault: unavailable-once
X-Correlation-Id: qa-a562c870-b075-4c2e-817c-f9bf8087e193
Content-Type: application/json

--- response: 503 in 33 ms ---
Date: Mon, 28 Dec 2026 09:57:24 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a562c870-b075-4c2e-817c-f9bf8087e193
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 272

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/qa-636e4c67a5ee","correlationId":"qa-a562c870-b075-4c2e-817c-f9bf8087e193"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-520c35e4-08a3-47a8-8c28-5d350f16fa75

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-520c35e4-08a3-47a8-8c28-5d350f16fa75
Content-Type: application/json

--- request body ---
{"handle":"qa-39298d19b0b4","password":"****"}

--- response: 200 in 23 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/json
X-Correlation-Id: qa-520c35e4-08a3-47a8-8c28-5d350f16fa75
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 466
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e764a918-ec08-4a67-8676-590a9f482457"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-c4bba88c-76de-422b-973f-0f9c50497241

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c4bba88c-76de-422b-973f-0f9c50497241
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-c4bba88c-76de-422b-973f-0f9c50497241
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
correlation: qa-728d0660-3c9c-4452-974c-996133ca861a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-728d0660-3c9c-4452-974c-996133ca861a
Content-Type: application/json

--- request body ---
{"handle":"qa-39298d19b0b4","password":"****"}

--- response: 401 in 14 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-728d0660-3c9c-4452-974c-996133ca861a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 458
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-728d0660-3c9c-4452-974c-996133ca861a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-79c34b2a-7257-461f-93cc-08744392aba5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-79c34b2a-7257-461f-93cc-08744392aba5
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: text/plain
X-Correlation-Id: qa-79c34b2a-7257-461f-93cc-08744392aba5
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
correlation: qa-d879a7d7-57a7-45e3-b469-c07dee49c5cf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d879a7d7-57a7-45e3-b469-c07dee49c5cf
Content-Type: application/json

--- request body ---
{"handle":"qa-636e4c67a5ee","password":"****"}

--- response: 401 in 18 ms ---
Date: Mon, 28 Dec 2026 09:57:25 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-d879a7d7-57a7-45e3-b469-c07dee49c5cf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 446
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-d879a7d7-57a7-45e3-b469-c07dee49c5cf"}
```
