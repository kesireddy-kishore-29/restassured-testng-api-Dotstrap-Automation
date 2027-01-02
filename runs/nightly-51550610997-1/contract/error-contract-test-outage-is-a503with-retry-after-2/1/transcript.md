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
| 1 | `POST /v1/accounts` | 201 | 440 | `qa-1ac8ca82-b981-4fc7-908d-2531de1de4e8` |
| 2 | `POST /v1/accounts` | 201 | 77 | `qa-a68546ec-4718-46e4-b2cb-5f8ecde45518` |
| 3 | `POST /v1/auth/token` | 200 | 43 | `qa-f890c6c1-7bc5-4ccc-a2d0-abb2d11d96f2` |
| 4 | `POST /v1/conversations` | 201 | 76 | `qa-96fcc6f4-5552-4417-8d2c-6c89e51eb214` |
| 5 | `GET /v1/accounts/me` | 503 | 52 | `qa-5936f20b-0a18-49e7-9468-c349067c264a` |
| 6 | `POST /v1/auth/token` | 200 | 67 | `qa-cf38e01e-23b9-462f-a776-3a717055ea19` |
| 7 | `DELETE /v1/accounts/me` | 204 | 14 | `qa-ce72832d-033d-4a35-95b0-2fe42cf3b513` |
| 8 | `POST /v1/auth/token` | 401 | 63 | `qa-0a4bd0b3-1c79-413c-b777-32758423025f` |
| 9 | `DELETE /v1/accounts/me` | 204 | 49 | `qa-99b6e041-2fc3-49a2-800a-acb59a754a2b` |
| 10 | `POST /v1/auth/token` | 401 | 33 | `qa-868b3e82-6d7b-4c09-bc86-0e5cd369b38d` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1ac8ca82-b981-4fc7-908d-2531de1de4e8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1ac8ca82-b981-4fc7-908d-2531de1de4e8
Content-Type: application/json

--- request body ---
{"handle":"qa-18c73a949cee","displayName":"QA 18c73a949cee","password":"****","region":"eu"}

--- response: 201 in 440 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-1ac8ca82-b981-4fc7-908d-2531de1de4e8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 586
RateLimit-Reset: 10
Location: /v1/accounts/qa-18c73a949cee
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3ad97561-2e50-4c65-9a9f-71e7369b3a67","handle":"qa-18c73a949cee","displayName":"QA 18c73a949cee","region":"eu","role":"user","createdAt":"2026-12-24T08:59:17.403992761Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-a68546ec-4718-46e4-b2cb-5f8ecde45518

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a68546ec-4718-46e4-b2cb-5f8ecde45518
Content-Type: application/json

--- request body ---
{"handle":"qa-7a7768722f92","displayName":"QA 7a7768722f92","password":"****","region":"eu"}

--- response: 201 in 77 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-a68546ec-4718-46e4-b2cb-5f8ecde45518
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 573
RateLimit-Reset: 10
Location: /v1/accounts/qa-7a7768722f92
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0245e2a8-7386-4627-a66c-bdf2bc93e441","handle":"qa-7a7768722f92","displayName":"QA 7a7768722f92","region":"eu","role":"user","createdAt":"2026-12-24T08:59:17.891695224Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-f890c6c1-7bc5-4ccc-a2d0-abb2d11d96f2

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f890c6c1-7bc5-4ccc-a2d0-abb2d11d96f2
Content-Type: application/json

--- request body ---
{"handle":"qa-18c73a949cee","password":"****"}

--- response: 200 in 43 ms ---
Date: Thu, 24 Dec 2026 08:59:17 GMT
Content-Type: application/json
X-Correlation-Id: qa-f890c6c1-7bc5-4ccc-a2d0-abb2d11d96f2
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 565
RateLimit-Reset: 10
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3ad97561-2e50-4c65-9a9f-71e7369b3a67"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-96fcc6f4-5552-4417-8d2c-6c89e51eb214

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-96fcc6f4-5552-4417-8d2c-6c89e51eb214
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-7a7768722f92","subject":"Error contract","message":"Hi"}

--- response: 201 in 76 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-96fcc6f4-5552-4417-8d2c-6c89e51eb214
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
Location: /v1/conversations/cnv_9ce2d5d7-675b-4ed7-8a85-dce034740312
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9ce2d5d7-675b-4ed7-8a85-dce034740312","subject":"Error contract","status":"open","region":"eu","participants":["qa-18c73a949cee","qa-7a7768722f92"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-24T08:59:18.094531743Z"}
```

## 5. GET /v1/accounts/me

```text
#5 GET http://localhost:7070/v1/accounts/me
correlation: qa-5936f20b-0a18-49e7-9468-c349067c264a

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 4e276172-0d4b-4850-a359-90469eafbf1a
X-Correlation-Id: qa-5936f20b-0a18-49e7-9468-c349067c264a
Content-Type: application/json

--- response: 503 in 52 ms ---
Date: Thu, 24 Dec 2026 08:59:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-5936f20b-0a18-49e7-9468-c349067c264a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 259

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/accounts/me","correlationId":"qa-5936f20b-0a18-49e7-9468-c349067c264a"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-cf38e01e-23b9-462f-a776-3a717055ea19

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cf38e01e-23b9-462f-a776-3a717055ea19
Content-Type: application/json

--- request body ---
{"handle":"qa-7a7768722f92","password":"****"}

--- response: 200 in 67 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-cf38e01e-23b9-462f-a776-3a717055ea19
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 543
RateLimit-Reset: 9
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0245e2a8-7386-4627-a66c-bdf2bc93e441"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ce72832d-033d-4a35-95b0-2fe42cf3b513

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce72832d-033d-4a35-95b0-2fe42cf3b513
Content-Type: application/json

--- response: 204 in 14 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ce72832d-033d-4a35-95b0-2fe42cf3b513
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
correlation: qa-0a4bd0b3-1c79-413c-b777-32758423025f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0a4bd0b3-1c79-413c-b777-32758423025f
Content-Type: application/json

--- request body ---
{"handle":"qa-7a7768722f92","password":"****"}

--- response: 401 in 63 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-0a4bd0b3-1c79-413c-b777-32758423025f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 525
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-0a4bd0b3-1c79-413c-b777-32758423025f"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-99b6e041-2fc3-49a2-800a-acb59a754a2b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-99b6e041-2fc3-49a2-800a-acb59a754a2b
Content-Type: application/json

--- response: 204 in 49 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: text/plain
X-Correlation-Id: qa-99b6e041-2fc3-49a2-800a-acb59a754a2b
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
correlation: qa-868b3e82-6d7b-4c09-bc86-0e5cd369b38d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-868b3e82-6d7b-4c09-bc86-0e5cd369b38d
Content-Type: application/json

--- request body ---
{"handle":"qa-18c73a949cee","password":"****"}

--- response: 401 in 33 ms ---
Date: Thu, 24 Dec 2026 08:59:19 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-868b3e82-6d7b-4c09-bc86-0e5cd369b38d
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 513
RateLimit-Reset: 8
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-868b3e82-6d7b-4c09-bc86-0e5cd369b38d"}
```
