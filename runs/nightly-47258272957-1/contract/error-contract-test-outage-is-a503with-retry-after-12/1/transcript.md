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
| 1 | `POST /v1/accounts` | 201 | 47 | `qa-10bb7629-288c-41f0-b96b-360aa54c44c5` |
| 2 | `POST /v1/accounts` | 201 | 38 | `qa-de7d42fc-d81e-4e48-beba-36dbe8d40942` |
| 3 | `POST /v1/auth/token` | 200 | 30 | `qa-1f12e270-82d3-4f69-aa3c-04d92e0a3194` |
| 4 | `POST /v1/conversations` | 201 | 16 | `qa-fe82f1da-6f9a-4980-8a39-198dadfa786d` |
| 5 | `POST /v1/conversations/{id}/close` | 503 | 38 | `qa-f45e17c4-7346-471d-a112-5f0a3c480e15` |
| 6 | `POST /v1/auth/token` | 200 | 34 | `qa-5f0cba5f-0484-4224-bd73-20e80eef3a4f` |
| 7 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-4892dbe2-5a10-431d-8f86-a9f87c02d341` |
| 8 | `POST /v1/auth/token` | 401 | 19 | `qa-2e79fd2b-67bc-4315-847c-fe05cd12ada8` |
| 9 | `DELETE /v1/accounts/me` | 204 | 16 | `qa-93c71c07-6023-47b9-ac1b-27ec0e3de863` |
| 10 | `POST /v1/auth/token` | 401 | 24 | `qa-4d147677-b4cf-460c-8409-a9458e8eac7a` |

## 1. POST /v1/accounts

```text
#1 POST http://localhost:7070/v1/accounts
correlation: qa-10bb7629-288c-41f0-b96b-360aa54c44c5

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-10bb7629-288c-41f0-b96b-360aa54c44c5
Content-Type: application/json

--- request body ---
{"handle":"qa-9919e6019bf4","displayName":"QA 9919e6019bf4","password":"****","region":"eu"}

--- response: 201 in 47 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-10bb7629-288c-41f0-b96b-360aa54c44c5
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 361
RateLimit-Reset: 6
Location: /v1/accounts/qa-9919e6019bf4
X-Served-Region: eu
Content-Length: 181

{"id":"acc_5abed45e-bc41-4900-9d96-a8de7f15fe03","handle":"qa-9919e6019bf4","displayName":"QA 9919e6019bf4","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.904294280Z"}
```

## 2. POST /v1/accounts

```text
#2 POST http://localhost:7070/v1/accounts
correlation: qa-de7d42fc-d81e-4e48-beba-36dbe8d40942

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-de7d42fc-d81e-4e48-beba-36dbe8d40942
Content-Type: application/json

--- request body ---
{"handle":"qa-980411aa4f4a","displayName":"QA 980411aa4f4a","password":"****","region":"eu"}

--- response: 201 in 38 ms ---
Date: Fri, 04 Dec 2026 03:19:55 GMT
Content-Type: application/json
X-Correlation-Id: qa-de7d42fc-d81e-4e48-beba-36dbe8d40942
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 350
RateLimit-Reset: 6
Location: /v1/accounts/qa-980411aa4f4a
X-Served-Region: eu
Content-Length: 181

{"id":"acc_3ea40794-3472-4870-9317-132f63768f8a","handle":"qa-980411aa4f4a","displayName":"QA 980411aa4f4a","region":"eu","role":"user","createdAt":"2026-12-04T03:19:55.967048902Z"}
```

## 3. POST /v1/auth/token

```text
#3 POST http://localhost:7070/v1/auth/token
correlation: qa-1f12e270-82d3-4f69-aa3c-04d92e0a3194

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-1f12e270-82d3-4f69-aa3c-04d92e0a3194
Content-Type: application/json

--- request body ---
{"handle":"qa-9919e6019bf4","password":"****"}

--- response: 200 in 30 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-1f12e270-82d3-4f69-aa3c-04d92e0a3194
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 343
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_5abed45e-bc41-4900-9d96-a8de7f15fe03"}
```

## 4. POST /v1/conversations

```text
#4 POST http://localhost:7070/v1/conversations
correlation: qa-fe82f1da-6f9a-4980-8a39-198dadfa786d

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-fe82f1da-6f9a-4980-8a39-198dadfa786d
Content-Type: application/json

--- request body ---
{"recipientHandle":"qa-980411aa4f4a","subject":"Error contract","message":"Hi"}

--- response: 201 in 16 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-fe82f1da-6f9a-4980-8a39-198dadfa786d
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
Location: /v1/conversations/cnv_21f5d429-dc4c-442b-ba43-e0db898b9836
X-Data-Region: eu
Content-Length: 237

{"id":"cnv_21f5d429-dc4c-442b-ba43-e0db898b9836","subject":"Error contract","status":"open","region":"eu","participants":["qa-9919e6019bf4","qa-980411aa4f4a"],"messageCount":1,"unreadCount":0,"createdAt":"2026-12-04T03:19:56.049010164Z"}
```

## 5. POST /v1/conversations/{id}/close

```text
#5 POST http://localhost:7070/v1/conversations/cnv_21f5d429-dc4c-442b-ba43-e0db898b9836/close
correlation: qa-f45e17c4-7346-471d-a112-5f0a3c480e15

--- request headers ---
Accept: application/json
X-Fault-Key: c1d77bed-1a96-43eb-a921-209dce89b779
X-Fault: unavailable-once
X-Correlation-Id: qa-f45e17c4-7346-471d-a112-5f0a3c480e15
Content-Type: application/json

--- response: 503 in 38 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-f45e17c4-7346-471d-a112-5f0a3c480e15
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
Retry-After: 1
Content-Length: 308

{"type":"https://reference-service.example/problems/fault-injected","title":"Service unavailable (injected)","status":503,"detail":"Injected outage; retry after 1 second.","instance":"/v1/conversations/cnv_21f5d429-dc4c-442b-ba43-e0db898b9836/close","correlationId":"qa-f45e17c4-7346-471d-a112-5f0a3c480e15"}
```

## 6. POST /v1/auth/token

```text
#6 POST http://localhost:7070/v1/auth/token
correlation: qa-5f0cba5f-0484-4224-bd73-20e80eef3a4f

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-5f0cba5f-0484-4224-bd73-20e80eef3a4f
Content-Type: application/json

--- request body ---
{"handle":"qa-980411aa4f4a","password":"****"}

--- response: 200 in 34 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/json
X-Correlation-Id: qa-5f0cba5f-0484-4224-bd73-20e80eef3a4f
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 331
RateLimit-Reset: 6
Content-Length: 153

{"accessToken":"****","tokenType":"Bearer","expiresIn":900,"accountId":"acc_3ea40794-3472-4870-9317-132f63768f8a"}
```

## 7. DELETE /v1/accounts/me

```text
#7 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-4892dbe2-5a10-431d-8f86-a9f87c02d341

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4892dbe2-5a10-431d-8f86-a9f87c02d341
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-4892dbe2-5a10-431d-8f86-a9f87c02d341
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
correlation: qa-2e79fd2b-67bc-4315-847c-fe05cd12ada8

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-2e79fd2b-67bc-4315-847c-fe05cd12ada8
Content-Type: application/json

--- request body ---
{"handle":"qa-980411aa4f4a","password":"****"}

--- response: 401 in 19 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-2e79fd2b-67bc-4315-847c-fe05cd12ada8
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 319
RateLimit-Reset: 6
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-2e79fd2b-67bc-4315-847c-fe05cd12ada8"}
```

## 9. DELETE /v1/accounts/me

```text
#9 DELETE http://localhost:7070/v1/accounts/me
correlation: qa-93c71c07-6023-47b9-ac1b-27ec0e3de863

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-93c71c07-6023-47b9-ac1b-27ec0e3de863
Content-Type: application/json

--- response: 204 in 16 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: text/plain
X-Correlation-Id: qa-93c71c07-6023-47b9-ac1b-27ec0e3de863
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
correlation: qa-4d147677-b4cf-460c-8409-a9458e8eac7a

--- request headers ---
Accept: application/json
X-Correlation-Id: qa-4d147677-b4cf-460c-8409-a9458e8eac7a
Content-Type: application/json

--- request body ---
{"handle":"qa-9919e6019bf4","password":"****"}

--- response: 401 in 24 ms ---
Date: Fri, 04 Dec 2026 03:19:56 GMT
Content-Type: application/problem+json
X-Correlation-Id: qa-4d147677-b4cf-460c-8409-a9458e8eac7a
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
Content-Security-Policy: default-src 'none'; frame-ancestors 'none'
Referrer-Policy: no-referrer
Strict-Transport-Security: max-age=31536000; includeSubDomains
Cache-Control: no-store
Vary: Origin
RateLimit-Limit: 600
RateLimit-Remaining: 312
RateLimit-Reset: 5
Content-Length: 242

{"type":"https://reference-service.example/problems/invalid-credentials","title":"Invalid credentials","status":401,"detail":"Handle or password is wrong.","instance":"/v1/auth/token","correlationId":"qa-4d147677-b4cf-460c-8409-a9458e8eac7a"}
```
