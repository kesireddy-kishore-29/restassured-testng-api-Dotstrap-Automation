# Transcript: Every operation answers an outage with a 503 problem and Retry-After [POST /v1/conversations/{id}/close]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[12]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 20 | `qa-5ae62e6d-4667-4f85-b8f4-a5f3f38c9792` |
| 2 | `POST /v1/accounts` | 201 | 43 | `qa-f6033e56-ee10-4259-a7e5-27e4bdd6d531` |
| 3 | `POST /v1/auth/token` | 200 | 9 | `qa-4456600e-e7fb-4eec-8f01-824faa923d40` |
| 4 | `POST /v1/conversations` | 201 | 17 | `qa-ec772a52-9061-40b2-a37e-5f1f7c9d1208` |
| 5 | `POST /v1/conversations/{id}/close` | 503 | 5 | `qa-48fc918f-5b3b-4999-a66c-84151f4f2fbd` |
| 6 | `POST /v1/auth/token` | 200 | 32 | `qa-5f8a9d8d-977d-48f3-be8b-f373f151d45c` |
| 7 | `DELETE /v1/accounts/me` | 204 | 18 | `qa-7111e012-9d55-4b78-a16f-5fd96c7cb9cc` |
| 8 | `POST /v1/auth/token` | 401 | 15 | `qa-c0740fd5-5653-4d42-9729-5a3763d57238` |
| 9 | `DELETE /v1/accounts/me` | 204 | 21 | `qa-ce969110-f2cb-493c-aa69-72d84abdeb1d` |
| 10 | `POST /v1/auth/token` | 401 | 9 | `qa-a965f9a1-4d74-4789-996c-e2ba37e01863` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-5ae62e6d-4667-4f85-b8f4-a5f3f38c9792

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5ae62e6d-4667-4f85-b8f4-a5f3f38c9792
Content-Type: application/json

--- request body ---
{"handle":"qa-0a17c9dcbfbb","displayName":"QA 0a17c9dcbfbb","password":"****","region":"eu"}

--- response: 201 in 20 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-5ae62e6d-4667-4f85-b8f4-a5f3f38c9792
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 369
RateLimit-Reset: 7
Location: /v1/accounts/qa-0a17c9dcbfbb
X-Served-Region: eu
Content-Length: 181

{"id":"acc_048c3637-9f9d-4736-b037-a602c6572158","handle":"qa-0a17c9dcbfbb","displayName":"QA 0a17c9dcbfbb","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.049054674Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-f6033e56-ee10-4259-a7e5-27e4bdd6d531

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f6033e56-ee10-4259-a7e5-27e4bdd6d531
Content-Type: application/json

--- request body ---
{"handle":"qa-cc2485483758","displayName":"QA cc2485483758","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-f6033e56-ee10-4259-a7e5-27e4bdd6d531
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
Location: /v1/accounts/qa-cc2485483758
X-Served-Region: eu
Content-Length: 181

{"id":"acc_c901be4d-e9e2-4ec1-9367-827ba6e84bfe","handle":"qa-cc2485483758","displayName":"QA cc2485483758","region":"eu","role":"user","createdAt":"2026-12-09T15:03:21.097445309Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-4456600e-e7fb-4eec-8f01-824faa923d40

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4456600e-e7fb-4eec-8f01-824faa923d40
Content-Type: application/json

--- request body ---
{"handle":"qa-0a17c9dcbfbb","password":"****"}

--- response: 200 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-4456600e-e7fb-4eec-8f01-824faa923d40
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 356
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_048c3637-9f9d-4736-b037-a602c6572158"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-ec772a52-9061-40b2-a37e-5f1f7c9d1208

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ec772a52-9061-40b2-a37e-5f1f7c9d1208
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-cc2485483758","subject":"Error contract","message":"Hi"}

--- response: 201 in 17 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-ec772a52-9061-40b2-a37e-5f1f7c9d1208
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
Location: /v1/conversations/cnv_c5e40e3f-fbae-424a-bdb9-744a290add4a
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c5e40e3f-fbae-424a-bdb9-744a290add4a","subject":"Error contract","status":"open","region":"eu","participants":["qa-0a17c9dcbfbb","qa-cc2485483758"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-09T15:03:21.128950316Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_c5e40e3f-fbae-424a-bdb9-744a290add4a/close
correlation: qa-48fc918f-5b3b-4999-a66c-84151f4f2fbd

--- request headers ---
Accept: application/json
X-Fault-Key: 301b5c36-7512-4c61-9b22-3adbba334789
X-Fault: unavailable-once
X-Correlation-Id: qa-48fc918f-5b3b-4999-a66c-84151f4f2fbd
Content-Type: application/json

--- response: 503 in 5 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-48fc918f-5b3b-4999-a66c-84151f4f2fbd
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 308

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_c5e40e3f-fbae-424a-bdb9-744a290add4a/close","correlationId":"qa-48fc918f-5b3b-4999-a66c-84151f4f2fbd"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5f8a9d8d-977d-48f3-be8b-f373f151d45c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f8a9d8d-977d-48f3-be8b-f373f151d45c
Content-Type: application/json

--- request body ---
{"handle":"qa-cc2485483758","password":"****"}

--- response: 200 in 32 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f8a9d8d-977d-48f3-be8b-f373f151d45c
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 338
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_c901be4d-e9e2-4ec1-9367-827ba6e84bfe"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-7111e012-9d55-4b78-a16f-5fd96c7cb9cc

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7111e012-9d55-4b78-a16f-5fd96c7cb9cc
Content-Type: application/json

--- response: 204 in 18 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-7111e012-9d55-4b78-a16f-5fd96c7cb9cc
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
correlation: qa-c0740fd5-5653-4d42-9729-5a3763d57238

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-c0740fd5-5653-4d42-9729-5a3763d57238
Content-Type: application/json

--- request body ---
{"handle":"qa-cc2485483758","password":"****"}

--- response: 401 in 15 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c0740fd5-5653-4d42-9729-5a3763d57238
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-c0740fd5-5653-4d42-9729-5a3763d57238"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-ce969110-f2cb-493c-aa69-72d84abdeb1d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ce969110-f2cb-493c-aa69-72d84abdeb1d
Content-Type: application/json

--- response: 204 in 21 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: text/plain
X-Correlation-Id: qa-ce969110-f2cb-493c-aa69-72d84abdeb1d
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
correlation: qa-a965f9a1-4d74-4789-996c-e2ba37e01863

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a965f9a1-4d74-4789-996c-e2ba37e01863
Content-Type: application/json

--- request body ---
{"handle":"qa-0a17c9dcbfbb","password":"****"}

--- response: 401 in 9 ms ---
Date: Wed, 09 Dec 2026 15:03:21 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-a965f9a1-4d74-4789-996c-e2ba37e01863
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 326
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-a965f9a1-4d74-4789-996c-e2ba37e01863"}
```
