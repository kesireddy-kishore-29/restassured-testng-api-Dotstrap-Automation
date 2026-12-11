# Transcript: Every operation with a body answers bad JSON 400, not JSON 415, invalid 422 [POST /v1/conversations, 415]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#aBadBodyIsAProblem[10]` |
| Features | FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 37 | `qa-1eb740ac-0e51-43b5-aad2-b2dd25c0ddcf` |
| 2 | `POST /v1/accounts` | 201 | 45 | `qa-5cdcbe49-f594-4d03-9f40-94efd5cc9273` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-335cab10-c7af-4c7e-9f0d-ab6dcbb16f42` |
| 4 | `POST /v1/conversations` | 201 | 18 | `qa-b8e1f41f-6252-4058-ab81-ac800fb405bb` |
| 5 | `POST /v1/conversations` | 415 | 15 | `qa-b00e9d0d-17c5-489e-9ab0-5d637aca6ed7` |
| 6 | `POST /v1/auth/token` | 200 | 34 | `qa-7ae29048-7b36-4143-a95f-ec7ea6dd037b` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-3c11f212-7a67-4317-8317-db535fc177e1` |
| 8 | `POST /v1/auth/token` | 401 | 21 | `qa-a3f6380b-9eba-4148-a207-319a0fa3bde1` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-553f1c52-36e3-47a5-9883-445768b1eb8f` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-237d9282-93c1-4887-b635-40fe7365ce55` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-1eb740ac-0e51-43b5-aad2-b2dd25c0ddcf

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1eb740ac-0e51-43b5-aad2-b2dd25c0ddcf
Content-Type: application/json

--- request body ---
{"handle":"qa-b4982ad1e0cd","displayName":"QA b4982ad1e0cd","password":"****","region":"eu"}

--- response: 201 in 37 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-1eb740ac-0e51-43b5-aad2-b2dd25c0ddcf
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 404
RateLimit-Reset: 7
Location: /v1/accounts/qa-b4982ad1e0cd
X-Served-Region: eu
Content-Length: 181

{"id":"acc_05de63b2-28a8-44d6-8829-4377c91190a0","handle":"qa-b4982ad1e0cd","displayName":"QA b4982ad1e0cd","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.053165766Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-5cdcbe49-f594-4d03-9f40-94efd5cc9273

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5cdcbe49-f594-4d03-9f40-94efd5cc9273
Content-Type: application/json

--- request body ---
{"handle":"qa-51edd3a9cdd3","displayName":"QA 51edd3a9cdd3","password":"****","region":"eu"}

--- response: 201 in 45 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-5cdcbe49-f594-4d03-9f40-94efd5cc9273
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 397
RateLimit-Reset: 7
Location: /v1/accounts/qa-51edd3a9cdd3
X-Served-Region: eu
Content-Length: 181

{"id":"acc_972df95b-281a-416c-a3bb-03b37c0b1132","handle":"qa-51edd3a9cdd3","displayName":"QA 51edd3a9cdd3","region":"eu","role":"user","createdAt":"2026-12-11T18:22:18.121359117Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-335cab10-c7af-4c7e-9f0d-ab6dcbb16f42

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-335cab10-c7af-4c7e-9f0d-ab6dcbb16f42
Content-Type: application/json

--- request body ---
{"handle":"qa-b4982ad1e0cd","password":"****"}

--- response: 200 in 32 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-335cab10-c7af-4c7e-9f0d-ab6dcbb16f42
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_05de63b2-28a8-44d6-8829-4377c91190a0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-b8e1f41f-6252-4058-ab81-ac800fb405bb

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b8e1f41f-6252-4058-ab81-ac800fb405bb
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-51edd3a9cdd3","subject":"Error contract","message":"Hi"}

--- response: 201 in 18 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-b8e1f41f-6252-4058-ab81-ac800fb405bb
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
Location: /v1/conversations/cnv_5d0c9b39-66ca-4922-9528-0e4d7773c9ed
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_5d0c9b39-66ca-4922-9528-0e4d7773c9ed","subject":"Error contract","status":"open","region":"eu","participants":["qa-b4982ad1e0cd","qa-51edd3a9cdd3"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-11T18:22:18.207332115Z"}
```

## 5. POST /v1/conversations

```text
#5 POST http://localhost:7070/v1/conversations
correlation: qa-b00e9d0d-17c5-489e-9ab0-5d637aca6ed7

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-b00e9d0d-17c5-489e-9ab0-5d637aca6ed7
Content-Type: text/plain; charset=ISO-8859-1

--- request body ---
plain=text

--- response: 415 in 15 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-b00e9d0d-17c5-489e-9ab0-5d637aca6ed7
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
Content-Length: 257

{"type":"https://reference-service.example/problems/unsupported-media-type","title":"Unsupported media type","status":415,"detail":"Send the body as application/json.","instance":"/v1/conversations","correlationId":"qa-b00e9d0d-17c5-489e-9ab0-5d637aca6ed7"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-7ae29048-7b36-4143-a95f-ec7ea6dd037b

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7ae29048-7b36-4143-a95f-ec7ea6dd037b
Content-Type: application/json

--- request body ---
{"handle":"qa-51edd3a9cdd3","password":"****"}

--- response: 200 in 34 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/json
X-Correlation-Id: qa-7ae29048-7b36-4143-a95f-ec7ea6dd037b
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 374
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_972df95b-281a-416c-a3bb-03b37c0b1132"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-3c11f212-7a67-4317-8317-db535fc177e1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-3c11f212-7a67-4317-8317-db535fc177e1
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-3c11f212-7a67-4317-8317-db535fc177e1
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
correlation: qa-a3f6380b-9eba-4148-a207-319a0fa3bde1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3f6380b-9eba-4148-a207-319a0fa3bde1
Content-Type: application/json

--- request body ---
{"handle":"qa-51edd3a9cdd3","password":"****"}

--- response: 401 in 21 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a3f6380b-9eba-4148-a207-319a0fa3bde1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 368
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a3f6380b-9eba-4148-a207-319a0fa3bde1"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-553f1c52-36e3-47a5-9883-445768b1eb8f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-553f1c52-36e3-47a5-9883-445768b1eb8f
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: text/plain
X-Correlation-Id: qa-553f1c52-36e3-47a5-9883-445768b1eb8f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 60
RateLimit-Remaining: 57
RateLimit-Reset: 10
X-Served-Region: eu
```

## 10. POST /v1/auth/token

```text
#10 POST http://localhost:7070/v1/auth/token
correlation: qa-237d9282-93c1-4887-b635-40fe7365ce55

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-237d9282-93c1-4887-b635-40fe7365ce55
Content-Type: application/json

--- request body ---
{"handle":"qa-b4982ad1e0cd","password":"****"}

--- response: 401 in 9 ms ---
Date: Fri, 11 Dec 2026 18:22:18 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-237d9282-93c1-4887-b635-40fe7365ce55
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 360
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-237d9282-93c1-4887-b635-40fe7365ce55"}
```
