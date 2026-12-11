# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/auth/token, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[1]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 63 | `qa-c395a1b8-f8de-4590-9665-d2dcca2947b6` |
| 2 | `POST /v1/accounts` | 201 | 30 | `qa-8ab97ee8-1e8f-4e88-8b10-e81990c937d1` |
| 3 | `POST /v1/auth/token` | 200 | 34 | `qa-ccf7f1df-25c0-4a5d-901d-6921b5a7da1e` |
| 4 | `POST /v1/conversations` | 201 | 27 | `qa-4a1baa33-06f7-4159-8a67-00b3a1287062` |
| 5 | `POST /v1/auth/token` | 415 | 68 | `qa-23db2a01-9711-40cb-9321-3961a6cc476d` |
| 6 | `POST /v1/auth/token` | 200 | 65 | `qa-bedf046f-583f-4151-9673-c8c8a0027626` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-26d8035a-74d0-48f9-87a4-2a02a9d0bffa` |
| 8 | `POST /v1/auth/token` | 401 | 43 | `qa-ea4627ae-8381-4ede-8271-1c6a81b31d11` |
| 9 | `DELETE /v1/accounts/me` | 204 | 47 | `qa-6d007ff0-49ef-4063-bdee-2bc1fd33f6a9` |
| 10 | `POST /v1/auth/token` | 401 | 48 | `qa-44c1eced-cd58-4ddb-a12c-7fd3d7179cd9` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-c395a1b8-f8de-4590-9665-d2dcca2947b6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c395a1b8-f8de-4590-9665-d2dcca2947b6
Content-Type: application/json

--- request body ---
{"handle":"qa-c4fd894e61e0","displayName":"QA c4fd894e61e0","password":"****","region":"eu"}

--- response: 201 in 63 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-c395a1b8-f8de-4590-9665-d2dcca2947b6
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 568
RateLimit-Reset: 9
Location: /v1/accounts/qa-c4fd894e61e0
X-Served-Region: eu
Content-Length: 181

{"id":"acc_e2d9cc7e-e7aa-4750-8a8b-a3511f418eb6","handle":"qa-c4fd894e61e0","displayName":"QA c4fd894e61e0","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.374953705Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-8ab97ee8-1e8f-4e88-8b10-e81990c937d1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ab97ee8-1e8f-4e88-8b10-e81990c937d1
Content-Type: application/json

--- request body ---
{"handle":"qa-2c8d34fb2cab","displayName":"QA 2c8d34fb2cab","password":"****","region":"eu"}

--- response: 201 in 30 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ab97ee8-1e8f-4e88-8b10-e81990c937d1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 560
RateLimit-Reset: 9
Location: /v1/accounts/qa-2c8d34fb2cab
X-Served-Region: eu
Content-Length: 181

{"id":"acc_57f9e042-9d6c-4234-abe8-75eace021588","handle":"qa-2c8d34fb2cab","displayName":"QA 2c8d34fb2cab","region":"eu","role":"user","createdAt":"2026-12-07T11:44:49.422993046Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-ccf7f1df-25c0-4a5d-901d-6921b5a7da1e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ccf7f1df-25c0-4a5d-901d-6921b5a7da1e
Content-Type: application/json

--- request body ---
{"handle":"qa-c4fd894e61e0","password":"****"}

--- response: 200 in 34 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-ccf7f1df-25c0-4a5d-901d-6921b5a7da1e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 547
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_e2d9cc7e-e7aa-4750-8a8b-a3511f418eb6"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-4a1baa33-06f7-4159-8a67-00b3a1287062

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4a1baa33-06f7-4159-8a67-00b3a1287062
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-2c8d34fb2cab","subject":"Error contract","message":"Hi"}

--- response: 201 in 27 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/json
X-Correlation-Id: qa-4a1baa33-06f7-4159-8a67-00b3a1287062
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
Location: /v1/conversations/cnv_ae40d579-785a-442b-926e-20720d909e00
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_ae40d579-785a-442b-926e-20720d909e00","subject":"Error contract","status":"open","region":"eu","participants":["qa-c4fd894e61e0","qa-2c8d34fb2cab"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-07T11:44:49.547527199Z"}
```

## 5. POST /v1/auth/token

```text
#5 POST http://localhost:7070/v1/auth/token
correlation: qa-23db2a01-9711-40cb-9321-3961a6cc476d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-23db2a01-9711-40cb-9321-3961a6cc476d
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 68 ms ---
Date: Mon, 07 Dec 2026 11:44:49 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-23db2a01-9711-40cb-9321-3961a6cc476d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 536
RateLimit-Reset: 9
Content-Length: 254

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/auth/token","correlationId":"qa-23db2a01-9711-40cb-9321-3961a6cc476d"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-bedf046f-583f-4151-9673-c8c8a0027626

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-bedf046f-583f-4151-9673-c8c8a0027626
Content-Type: application/json

--- request body ---
{"handle":"qa-2c8d34fb2cab","password":"****"}

--- response: 200 in 65 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/json
X-Correlation-Id: qa-bedf046f-583f-4151-9673-c8c8a0027626
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 523
RateLimit-Reset: 8
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_57f9e042-9d6c-4234-abe8-75eace021588"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-26d8035a-74d0-48f9-87a4-2a02a9d0bffa

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-26d8035a-74d0-48f9-87a4-2a02a9d0bffa
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-26d8035a-74d0-48f9-87a4-2a02a9d0bffa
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
correlation: qa-ea4627ae-8381-4ede-8271-1c6a81b31d11

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ea4627ae-8381-4ede-8271-1c6a81b31d11
Content-Type: application/json

--- request body ---
{"handle":"qa-2c8d34fb2cab","password":"****"}

--- response: 401 in 43 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ea4627ae-8381-4ede-8271-1c6a81b31d11
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 508
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ea4627ae-8381-4ede-8271-1c6a81b31d11"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-6d007ff0-49ef-4063-bdee-2bc1fd33f6a9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-6d007ff0-49ef-4063-bdee-2bc1fd33f6a9
Content-Type: application/json

--- response: 204 in 47 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: text/plain
X-Correlation-Id: qa-6d007ff0-49ef-4063-bdee-2bc1fd33f6a9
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
correlation: qa-44c1eced-cd58-4ddb-a12c-7fd3d7179cd9

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-44c1eced-cd58-4ddb-a12c-7fd3d7179cd9
Content-Type: application/json

--- request body ---
{"handle":"qa-c4fd894e61e0","password":"****"}

--- response: 401 in 48 ms ---
Date: Mon, 07 Dec 2026 11:44:50 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-44c1eced-cd58-4ddb-a12c-7fd3d7179cd9
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 494
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-44c1eced-cd58-4ddb-a12c-7fd3d7179cd9"}
```
