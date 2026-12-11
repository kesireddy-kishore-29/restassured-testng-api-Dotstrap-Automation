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
| 1 | `POST /v1/accounts` | 201 | 23 | `qa-ef3eb8b1-880b-42f6-a31a-72242c91093f` |
| 2 | `POST /v1/accounts` | 201 | 22 | `qa-d1fbcbe4-3875-400d-b04f-f000be648561` |
| 3 | `POST /v1/auth/token` | 200 | 32 | `qa-540c0121-7d6d-4d87-9e94-fd50009a2af1` |
| 4 | `POST /v1/conversations` | 201 | 42 | `qa-20d5d01e-7b20-422b-9266-f93f80f8a881` |
| 5 | `POST /v1/conversations/{id}/close` | 503 | 25 | `qa-f603d56c-f63f-4834-bdf6-7675b6eb8460` |
| 6 | `POST /v1/auth/token` | 200 | 58 | `qa-975379e4-0314-4a2d-9c5c-d868769ce254` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-121480db-c607-4733-9ce9-d446e322635c` |
| 8 | `POST /v1/auth/token` | 401 | 13 | `qa-02e33daf-c3ab-4a29-a5ac-fe411572b86a` |
| 9 | `DELETE /v1/accounts/me` | 204 | 13 | `qa-d99777ee-18a7-4505-82b0-8c384717e506` |
| 10 | `POST /v1/auth/token` | 401 | 20 | `qa-9c2cbda0-e58e-47ea-b946-8cd798b356c4` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-ef3eb8b1-880b-42f6-a31a-72242c91093f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ef3eb8b1-880b-42f6-a31a-72242c91093f
Content-Type: application/json

--- request body ---
{"handle":"qa-f0510d105b75","displayName":"QA f0510d105b75","password":"****","region":"eu"}

--- response: 201 in 23 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-ef3eb8b1-880b-42f6-a31a-72242c91093f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 369
RateLimit-Reset: 6
Location: /v1/accounts/qa-f0510d105b75
X-Served-Region: eu
Content-Length: 181

{"id":"acc_bfcb2f07-7b68-4485-b750-fe278eeae107","handle":"qa-f0510d105b75","displayName":"QA f0510d105b75","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.540193674Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-d1fbcbe4-3875-400d-b04f-f000be648561

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d1fbcbe4-3875-400d-b04f-f000be648561
Content-Type: application/json

--- request body ---
{"handle":"qa-4be9c47e54c9","displayName":"QA 4be9c47e54c9","password":"****","region":"eu"}

--- response: 201 in 22 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-d1fbcbe4-3875-400d-b04f-f000be648561
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 359
RateLimit-Reset: 6
Location: /v1/accounts/qa-4be9c47e54c9
X-Served-Region: eu
Content-Length: 181

{"id":"acc_0b60b387-7767-4132-a71e-0a3436f7c087","handle":"qa-4be9c47e54c9","displayName":"QA 4be9c47e54c9","region":"eu","role":"user","createdAt":"2026-12-10T16:58:22.596939919Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-540c0121-7d6d-4d87-9e94-fd50009a2af1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-540c0121-7d6d-4d87-9e94-fd50009a2af1
Content-Type: application/json

--- request body ---
{"handle":"qa-f0510d105b75","password":"****"}

--- response: 200 in 32 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-540c0121-7d6d-4d87-9e94-fd50009a2af1
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 354
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_bfcb2f07-7b68-4485-b750-fe278eeae107"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-20d5d01e-7b20-422b-9266-f93f80f8a881

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-20d5d01e-7b20-422b-9266-f93f80f8a881
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-4be9c47e54c9","subject":"Error contract","message":"Hi"}

--- response: 201 in 42 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-20d5d01e-7b20-422b-9266-f93f80f8a881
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
Location: /v1/conversations/cnv_bf4016bd-c4b1-42d1-8e59-c5315927040f
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_bf4016bd-c4b1-42d1-8e59-c5315927040f","subject":"Error contract","status":"open","region":"eu","participants":["qa-f0510d105b75","qa-4be9c47e54c9"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-10T16:58:22.685590658Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_bf4016bd-c4b1-42d1-8e59-c5315927040f/close
correlation: qa-f603d56c-f63f-4834-bdf6-7675b6eb8460

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 805a991a-7a6c-455e-bc5a-65340bf521a3
X-Correlation-Id: qa-f603d56c-f63f-4834-bdf6-7675b6eb8460
Content-Type: application/json

--- response: 503 in 25 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f603d56c-f63f-4834-bdf6-7675b6eb8460
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 308

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_bf4016bd-c4b1-42d1-8e59-c5315927040f/close","correlationId":"qa-f603d56c-f63f-4834-bdf6-7675b6eb8460"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-975379e4-0314-4a2d-9c5c-d868769ce254

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-975379e4-0314-4a2d-9c5c-d868769ce254
Content-Type: application/json

--- request body ---
{"handle":"qa-4be9c47e54c9","password":"****"}

--- response: 200 in 58 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/json
X-Correlation-Id: qa-975379e4-0314-4a2d-9c5c-d868769ce254
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 341
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_0b60b387-7767-4132-a71e-0a3436f7c087"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-121480db-c607-4733-9ce9-d446e322635c

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-121480db-c607-4733-9ce9-d446e322635c
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-121480db-c607-4733-9ce9-d446e322635c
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
correlation: qa-02e33daf-c3ab-4a29-a5ac-fe411572b86a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-02e33daf-c3ab-4a29-a5ac-fe411572b86a
Content-Type: application/json

--- request body ---
{"handle":"qa-4be9c47e54c9","password":"****"}

--- response: 401 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-02e33daf-c3ab-4a29-a5ac-fe411572b86a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 330
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-02e33daf-c3ab-4a29-a5ac-fe411572b86a"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d99777ee-18a7-4505-82b0-8c384717e506

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d99777ee-18a7-4505-82b0-8c384717e506
Content-Type: application/json

--- response: 204 in 13 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d99777ee-18a7-4505-82b0-8c384717e506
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
correlation: qa-9c2cbda0-e58e-47ea-b946-8cd798b356c4

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9c2cbda0-e58e-47ea-b946-8cd798b356c4
Content-Type: application/json

--- request body ---
{"handle":"qa-f0510d105b75","password":"****"}

--- response: 401 in 20 ms ---
Date: Thu, 10 Dec 2026 16:58:22 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-9c2cbda0-e58e-47ea-b946-8cd798b356c4
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 325
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-9c2cbda0-e58e-47ea-b946-8cd798b356c4"}
```
