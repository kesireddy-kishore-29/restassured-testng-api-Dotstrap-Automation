# Transcript: Every operation answers an outage with a 503 problem and Retry-After [GET /v1/conversations/{id}/messages]

| | |
|---|---|
| Test | `com.qaautomation.tests.contract.ErrorContractTest#outageIsA503WithRetryAfter[9]` |
| Features | FEAT-RES-03, FEAT-ERR-01, FEAT-CONTRACT-02 |
| Attempt | 1 |
| Status | passed |
| Calls | 10 |

Secrets (tokens, passwords, credential headers) are masked as `****`.

| # | Call | Status | ms | Correlation ID |
|---|---|---|---|---|
| 1 | `POST /v1/accounts` | 201 | 34 | `qa-9e2f4b01-b0a1-4b47-8e00-8b9112607e6e` |
| 2 | `POST /v1/accounts` | 201 | 32 | `qa-7f17f870-da5d-46f0-b288-d1e325ae7eef` |
| 3 | `POST /v1/auth/token` | 200 | 42 | `qa-1545ae4a-f601-4d51-8802-78bfb0161979` |
| 4 | `POST /v1/conversations` | 201 | 9 | `qa-a3db34c2-5f01-4f96-b31a-56982cfb3ef0` |
| 5 | `GET /v1/conversations/{id}/messages` | 503 | 13 | `qa-27c7707a-ab78-4fe1-9a17-359da04f8126` |
| 6 | `POST /v1/auth/token` | 200 | 33 | `qa-442f7861-0eeb-4234-a565-da4543204eee` |
| 7 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-8d7bd740-1cf3-4aad-8e46-a3dfb137cbe8` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-7d87b221-c4d5-49b5-a087-f8e5edfe11f0` |
| 9 | `DELETE /v1/accounts/me` | 204 | 10 | `qa-9ad2ba5d-7d1a-4b79-a1ec-458cd07ffb13` |
| 10 | `POST /v1/auth/token` | 401 | 8 | `qa-8e20e4a9-11bd-44f2-835e-1981c73a463a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-9e2f4b01-b0a1-4b47-8e00-8b9112607e6e

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9e2f4b01-b0a1-4b47-8e00-8b9112607e6e
Content-Type: application/json

--- request body ---
{"handle":"qa-393979281641","displayName":"QA 393979281641","password":"****","region":"eu"}

--- response: 201 in 34 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-9e2f4b01-b0a1-4b47-8e00-8b9112607e6e
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 409
RateLimit-Reset: 7
Location: /v1/accounts/qa-393979281641
X-Served-Region: eu
Content-Length: 181

{"id":"acc_dd01e13d-8bf2-4f67-92e4-6bcf308dafab","handle":"qa-393979281641","displayName":"QA 393979281641","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.911239516Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-7f17f870-da5d-46f0-b288-d1e325ae7eef

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7f17f870-da5d-46f0-b288-d1e325ae7eef
Content-Type: application/json

--- request body ---
{"handle":"qa-311eeae22856","displayName":"QA 311eeae22856","password":"****","region":"eu"}

--- response: 201 in 32 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-7f17f870-da5d-46f0-b288-d1e325ae7eef
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 402
RateLimit-Reset: 7
Location: /v1/accounts/qa-311eeae22856
X-Served-Region: eu
Content-Length: 181

{"id":"acc_1872523d-e5aa-4958-9c03-cb7faf65361e","handle":"qa-311eeae22856","displayName":"QA 311eeae22856","region":"eu","role":"user","createdAt":"2026-12-08T13:25:19.952367937Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1545ae4a-f601-4d51-8802-78bfb0161979

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1545ae4a-f601-4d51-8802-78bfb0161979
Content-Type: application/json

--- request body ---
{"handle":"qa-393979281641","password":"****"}

--- response: 200 in 42 ms ---
Date: Tue, 08 Dec 2026 13:25:19 GMT
Content-Type: application/json
X-Correlation-Id: qa-1545ae4a-f601-4d51-8802-78bfb0161979
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 394
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_dd01e13d-8bf2-4f67-92e4-6bcf308dafab"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-a3db34c2-5f01-4f96-b31a-56982cfb3ef0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-a3db34c2-5f01-4f96-b31a-56982cfb3ef0
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-311eeae22856","subject":"Error contract","message":"Hi"}

--- response: 201 in 9 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-a3db34c2-5f01-4f96-b31a-56982cfb3ef0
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
Location: /v1/conversations/cnv_9badec35-f254-4dcd-b21b-162ef95bd24d
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_9badec35-f254-4dcd-b21b-162ef95bd24d","subject":"Error contract","status":"open","region":"eu","participants":["qa-393979281641","qa-311eeae22856"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-08T13:25:20.033815182Z"}
```

## 5. GET /v1/conversations/{id}/messages

```text
#5 GET http://localhost:7070/v1/conversations/cnv_9badec35-f254-4dcd-b21b-162ef95bd24d/messages
correlation: qa-27c7707a-ab78-4fe1-9a17-359da04f8126

--- request headers ---
Accept: application/json
X-Fault: unavailable-once
X-Fault-Key: 27c6db05-70e0-4a88-bd8d-50cf04a37325
X-Correlation-Id: qa-27c7707a-ab78-4fe1-9a17-359da04f8126
Content-Type: application/json

--- response: 503 in 13 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-27c7707a-ab78-4fe1-9a17-359da04f8126
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 311

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_9badec35-f254-4dcd-b21b-162ef95bd24d/messages","correlationId":"qa-27c7707a-ab78-4fe1-9a17-359da04f8126"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-442f7861-0eeb-4234-a565-da4543204eee

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-442f7861-0eeb-4234-a565-da4543204eee
Content-Type: application/json

--- request body ---
{"handle":"qa-311eeae22856","password":"****"}

--- response: 200 in 33 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/json
X-Correlation-Id: qa-442f7861-0eeb-4234-a565-da4543204eee
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 380
RateLimit-Reset: 7
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_1872523d-e5aa-4958-9c03-cb7faf65361e"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-8d7bd740-1cf3-4aad-8e46-a3dfb137cbe8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8d7bd740-1cf3-4aad-8e46-a3dfb137cbe8
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-8d7bd740-1cf3-4aad-8e46-a3dfb137cbe8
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
correlation: qa-7d87b221-c4d5-49b5-a087-f8e5edfe11f0

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-7d87b221-c4d5-49b5-a087-f8e5edfe11f0
Content-Type: application/json

--- request body ---
{"handle":"qa-311eeae22856","password":"****"}

--- response: 401 in 19 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-7d87b221-c4d5-49b5-a087-f8e5edfe11f0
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
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-7d87b221-c4d5-49b5-a087-f8e5edfe11f0"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-9ad2ba5d-7d1a-4b79-a1ec-458cd07ffb13

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-9ad2ba5d-7d1a-4b79-a1ec-458cd07ffb13
Content-Type: application/json

--- response: 204 in 10 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: text/plain
X-Correlation-Id: qa-9ad2ba5d-7d1a-4b79-a1ec-458cd07ffb13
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
correlation: qa-8e20e4a9-11bd-44f2-835e-1981c73a463a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-8e20e4a9-11bd-44f2-835e-1981c73a463a
Content-Type: application/json

--- request body ---
{"handle":"qa-393979281641","password":"****"}

--- response: 401 in 8 ms ---
Date: Tue, 08 Dec 2026 13:25:20 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-8e20e4a9-11bd-44f2-835e-1981c73a463a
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

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-8e20e4a9-11bd-44f2-835e-1981c73a463a"}
```
