# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[7]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 60 | `qa-45343951-05ff-4ac8-b1d2-63f310855648` |
| 2 | `POST /v1/accounts` | 201 | 43 | `qa-78c4ea9a-4d41-42c2-b318-4895afd09c01` |
| 3 | `POST /v1/auth/token` | 200 | 46 | `qa-0192a0f9-161e-4636-aa67-b7fb47ec0cee` |
| 4 | `POST /v1/conversations` | 201 | 26 | `qa-8ffecb03-7c16-42f5-b76f-f922f80f230a` |
| 5 | `GET /v1/conversations` | 503 | 22 | `qa-c63dbae3-b66d-4e57-a104-5b08eb9169ae` |
| 6 | `POST /v1/auth/token` | 200 | 27 | `qa-d8c4b781-7e12-424e-a28f-c39238dfb68a` |
| 7 | `DELETE /v1/accounts/me` | 204 | 12 | `qa-d0e4a619-4bf2-41af-bcc1-8b514fd5e1f6` |
| 8 | `POST /v1/auth/token` | 401 | 23 | `qa-ff16c91f-c78b-49d0-ae1b-74a71056ed46` |
| 9 | `DELETE /v1/accounts/me` | 204 | 9 | `qa-f4236e8a-f787-4b93-ba22-0cf541be52a1` |
| 10 | `POST /v1/auth/token` | 401 | 21 | `qa-cc47ce5d-0fb2-45b4-b077-8c0f85715bda` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-45343951-05ff-4ac8-b1d2-63f310855648

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-45343951-05ff-4ac8-b1d2-63f310855648
Content-Type: application/json

--- request body ---
{"handle":"qa-ffbe3f470899","displayName":"QA ffbe3f470899","password":"****","region":"eu"}

--- response: 201 in 60 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-45343951-05ff-4ac8-b1d2-63f310855648
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 470
RateLimit-Reset: 8
Location: /v1/accounts/qa-ffbe3f470899
X-Served-Region: eu
Content-Length: 181

{"id":"acc_cb7fea0f-a51e-4a1d-bcb0-43a09344c9c0","handle":"qa-ffbe3f470899","displayName":"QA ffbe3f470899","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.460139984Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-78c4ea9a-4d41-42c2-b318-4895afd09c01

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-78c4ea9a-4d41-42c2-b318-4895afd09c01
Content-Type: application/json

--- request body ---
{"handle":"qa-5de264287a5c","displayName":"QA 5de264287a5c","password":"****","region":"eu"}

--- response: 201 in 43 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-78c4ea9a-4d41-42c2-b318-4895afd09c01
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 455
RateLimit-Reset: 8
Location: /v1/accounts/qa-5de264287a5c
X-Served-Region: eu
Content-Length: 181

{"id":"acc_483848ae-e057-4c3e-98e5-9a55a2a1fb75","handle":"qa-5de264287a5c","displayName":"QA 5de264287a5c","region":"eu","role":"user","createdAt":"2026-12-15T21:50:31.544982848Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-0192a0f9-161e-4636-aa67-b7fb47ec0cee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-0192a0f9-161e-4636-aa67-b7fb47ec0cee
Content-Type: application/json

--- request body ---
{"handle":"qa-ffbe3f470899","password":"****"}

--- response: 200 in 46 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-0192a0f9-161e-4636-aa67-b7fb47ec0cee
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
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_cb7fea0f-a51e-4a1d-bcb0-43a09344c9c0"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-8ffecb03-7c16-42f5-b76f-f922f80f230a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8ffecb03-7c16-42f5-b76f-f922f80f230a
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-5de264287a5c","subject":"Error contract","message":"Hi"}

--- response: 201 in 26 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-8ffecb03-7c16-42f5-b76f-f922f80f230a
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
Location: /v1/conversations/cnv_c73ce54f-b755-4eab-946e-e1efa1cf37c0
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_c73ce54f-b755-4eab-946e-e1efa1cf37c0","subject":"Error contract","status":"open","region":"eu","participants":["qa-ffbe3f470899","qa-5de264287a5c"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-15T21:50:31.665208083Z"}
```

## 5. GET /v1/conversations

```text
#5 GET http://localhost:7070/v1/conversations
correlation: qa-c63dbae3-b66d-4e57-a104-5b08eb9169ae

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 1c395455-a348-4839-929a-4fedd036f2ca
X-Correlation-Id: qa-c63dbae3-b66d-4e57-a104-5b08eb9169ae
Content-Type: application/json

--- response: 503 in 22 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-c63dbae3-b66d-4e57-a104-5b08eb9169ae
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 261

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations","correlationId":"qa-c63dbae3-b66d-4e57-a104-5b08eb9169ae"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-d8c4b781-7e12-424e-a28f-c39238dfb68a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d8c4b781-7e12-424e-a28f-c39238dfb68a
Content-Type: application/json

--- request body ---
{"handle":"qa-5de264287a5c","password":"****"}

--- response: 200 in 27 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/json
X-Correlation-Id: qa-d8c4b781-7e12-424e-a28f-c39238dfb68a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 434
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_483848ae-e057-4c3e-98e5-9a55a2a1fb75"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-d0e4a619-4bf2-41af-bcc1-8b514fd5e1f6

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-d0e4a619-4bf2-41af-bcc1-8b514fd5e1f6
Content-Type: application/json

--- response: 204 in 12 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-d0e4a619-4bf2-41af-bcc1-8b514fd5e1f6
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
correlation: qa-ff16c91f-c78b-49d0-ae1b-74a71056ed46

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-ff16c91f-c78b-49d0-ae1b-74a71056ed46
Content-Type: application/json

--- request body ---
{"handle":"qa-5de264287a5c","password":"****"}

--- response: 401 in 23 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-ff16c91f-c78b-49d0-ae1b-74a71056ed46
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 429
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-ff16c91f-c78b-49d0-ae1b-74a71056ed46"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-f4236e8a-f787-4b93-ba22-0cf541be52a1

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-f4236e8a-f787-4b93-ba22-0cf541be52a1
Content-Type: application/json

--- response: 204 in 9 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: text/plain
X-Correlation-Id: qa-f4236e8a-f787-4b93-ba22-0cf541be52a1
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
correlation: qa-cc47ce5d-0fb2-45b4-b077-8c0f85715bda

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-cc47ce5d-0fb2-45b4-b077-8c0f85715bda
Content-Type: application/json

--- request body ---
{"handle":"qa-ffbe3f470899","password":"****"}

--- response: 401 in 21 ms ---
Date: Tue, 15 Dec 2026 21:50:31 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-cc47ce5d-0fb2-45b4-b077-8c0f85715bda
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 422
RateLimit-Reset: 7
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-cc47ce5d-0fb2-45b4-b077-8c0f85715bda"}
```
